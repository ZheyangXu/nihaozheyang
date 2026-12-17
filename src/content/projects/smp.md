# SMP

## 视频演示

## 真机

<video width="1080" controls src="../public/projects/smp/shanshenbu_real.mp4"></video>

### Sim2sim

<video width="100%" controls src="../public/projects/smp/smp-sim2sim.mp4"></video>

### Play 演示视频

<div class="video-grid">
<figure>
<video width="100%" controls src="../public/projects/smp/smp-duochanbu.mp4"></video>
<figcaption>跺颤步</figcaption>
</figure>
<figure>
<video width="100%" controls src="../public/projects/smp/smp-gouxiongduosuomao.mp4"></video>
<figcaption>狗熊哆嗦毛</figcaption>
</figure>
<figure>
<video width="100%" controls src="../public/projects/smp/smp-langzitiqiu.mp4"></video>
<figcaption>浪子踢球</figcaption>
</figure>
<figure>
<video width="100%" controls src="../public/projects/smp/smp-shanshenbu.mp4"></video>
<figcaption>闪身步</figcaption>
</figure>
<figure>
<video width="100%" controls src="../public/projects/smp/smp-tibeigu.mp4"></video>
<figcaption>提背鼓</figcaption>
</figure>
<figure>
<video width="100%" controls src="../public/projects/smp/smp-yaotouhuangnao.mp4"></video>
<figcaption>摇头晃脑</figcaption>
</figure>
</div>

## 一、基本原理

Score-Matching Motion Priors（SMP）是一种可重用、模块化的运动先验构造方法，其核心思想是利用预训练的运动扩散模型，通过分数蒸馏采样（Score Distillation Sampling, SDS）将其转化为强化学习中的风格奖励函数。给定一个非结构化的参考运动数据集，首先训练一个与任务和策略无关的运动扩散模型，该模型学习参考运动数据的分布 $p(\mathbf{x})$。扩散模型通过前向扩散过程逐步加噪，并训练去噪网络 $f$ 预测所加噪声，其训练目标为
$$
\mathcal{L}_{\mathrm{simple}} = \mathbb{E}_{i, \mathbf{x}^0, \epsilon}\left[\left\| \epsilon - f(\mathbf{x}^i) \right\|_2^2\right], 
$$
其中 $\mathbf{x}^i = \sqrt{\alpha_i}\mathbf{x}^0 + \sqrt{1 - \alpha_i}\epsilon$，$\epsilon \sim \mathcal{N}(0, \mathbf{I})$，$\alpha_i$ 由噪声调度决定。训练完成后，扩散模型参数被冻结，不再更新。在策略训练阶段，对于仿真角色产生的运动片段 $\hat{\mathbf{x}}$，将其扩散至某个噪声层级 $i$，得到含噪样本 $\mathbf{x}^i$，扩散模型预测噪声 $\hat{\epsilon} = f(\mathbf{x}^i)$。前向扩散过程中实际加入的噪声 $\epsilon$ 与预测噪声 $\hat{\epsilon}$ 之间的残差 $(\epsilon - \hat{\epsilon})$ 指示了将仿真运动拉回参考分布所需的修正方向。SMP 奖励定义为该残差的指数负形式：
$$
r^{\mathrm{smp}} = \exp \left(-\mathbf{w}_s \| \hat{\epsilon} - \epsilon \|_2^2\right), 
$$
其中 $\mathbf{w}_s$ 为权重系数。该奖励在仿真运动与参考分布一致时取得最大值，从而鼓励策略产生自然、类人的行为。

## 二、方法设计

### 2.1 集成分数匹配

由于 SDS 目标对扩散时间步 $i$ 较为敏感，单一时间步的评估会引入较大方差，不利于强化学习中的值函数与优势估计。为此，SMP 采用集成分数匹配（Ensemble Score-Matching, ESM），在预先定义的扩散时间步集合 $\mathbb{K}$ 上聚合多个 SDS 评估。ESM 奖励为
$$
r^{\mathrm{smp}} = \exp \left(-\frac{\mathbf{w}_s}{\| \mathbb{K} \|}\sum_{i \in \mathbb{K}} \| \hat{\epsilon}_i - \epsilon_i \|_2^2\right), 
$$
其中 $\hat{\epsilon}_i = f\left(\sqrt{\alpha_i}\hat{\mathbf{x}}^0 + \sqrt{1 - \alpha_i}\epsilon_i\right)$。论文中采用 $\mathbb{K} = \{22, 15, 8\}$，以平衡不同噪声层级提供的指导信息。此外，对每个时间步的 SDS 误差使用运行均值进行自适应归一化，以降低不同预训练模型和运动风格之间的尺度差异，减少人工调参负担。

### 2.2 生成式状态初始化

参考状态初始化（RSI）通常需要从原始运动数据集中采样初始状态，而 SMP 通过扩散模型的生成能力实现生成式状态初始化（Generative State Initialization, GSI）。具体而言，在训练新策略时，初始状态直接从预训练扩散模型中采样得到，无需保留原始运动数据集。GSI 与 SMP 奖励共享同一个扩散模型，从而使该模型同时充当奖励函数和初始状态分布，显著提升了框架的模块化程度。

### 2.3 风格条件与风格组合

SMP 支持在训练扩散模型时引入风格标签 $c$，从而得到风格条件扩散模型 $f(\mathbf{x}^i, c)$。通过无分类器引导（Classifier-Free Guidance, CFG），可以将通用先验调整为特定风格的先验：
$$
f_{\mathrm{style}} = f(\mathbf{x}^i, \mathbf{0}) + w_{\mathrm{cfg}}(f(\mathbf{x}^i, c_{\mathrm{style}}) - f(\mathbf{x}^i, \mathbf{0})), 
$$
其中 $w_{\mathrm{cfg}}$ 为引导权重。此外，可以通过混合不同风格在 $\epsilon$ 空间的预测来构造新风格，例如对上半身和下半身分别使用不同风格的条件预测：
$$
f_{\mathrm{comp}} = M_{\mathrm{upper}} \odot f(\mathbf{x}^i, c_{\mathrm{upper}}) + M_{\mathrm{lower}} \odot f(\mathbf{x}^i, c_{\mathrm{lower}}), 
$$
其中 $M_{\mathrm{upper}}$ 和 $M_{\mathrm{lower}}$ 为二值掩码。对于差异较大的风格组合，可采用多步分数匹配（Multi-Step Score Matching, MSM），通过部分去噪过程获得更连贯的复合风格。

### 2.4 运动表示与网络结构

运动片段由 $H$ 帧连续状态组成，$\mathbf{x} := (\mathbf{s}_{t-H+2}, \ldots, \mathbf{s}_{t+1})$。运动特征包括根节点在角色局部坐标系下的线速度与角速度、各关节的局部旋转（球关节采用 6D 表示）、以及末端执行器在局部坐标系下的 3D 位置。扩散模型采用两层 Transformer 编码器，使用自适应归一化注入噪声层级和风格条件，窗口长度 $H=10$，扩散步数 $N=50$，参数量约 3M。策略网络与值函数网络均为多层感知机，策略输出高斯动作分布，动作为各关节 PD 控制器的目标位置，球关节目标以 3D 指数映射表示。

## 三、训练流程

训练分为两个阶段。第一阶段，在参考运动数据集上训练运动扩散模型，该阶段完全任务无关，仅学习运动数据的分布。第二阶段，冻结扩散模型，将其作为 SMP 奖励模型，结合任务奖励训练控制策略。在每个时间步 $t$，策略与环境交互产生状态转移，并计算 SMP 奖励 $r_t^{\mathrm{smp}}$ 与任务奖励 $r_t^g$。二者线性组合为复合奖励：
$$
r_t = w^{\mathrm{prior}} r_t^{\mathrm{smp}} + w^g r_t^g.
$$
策略采用近端策略优化（PPO）更新，优势函数通过 GAE($\lambda$) 估计，值函数通过 TD($\lambda$) 更新。训练过程中，扩散模型保持固定，无需持续更新，也无需访问原始运动数据集。初始状态由生成式状态初始化提供。整体流程如算法 1 所示。

## 四、伪代码

<pre class="pseudocode">
\documentclass{article}
\usepackage{algorithm}
\usepackage{algpseudocode}
\usepackage{amsmath}
\usepackage{amssymb}
\usepackage{bm}

\begin{document}

\begin{algorithm}
\caption{Policy Training with SMP}
\begin{algorithmic}[1]
\Require 可选的风格标签 $c$
\State $f \leftarrow$ 加载预训练扩散模型
\State $\pi \leftarrow$ 初始化策略
\State $V \leftarrow$ 初始化值函数
\State $\mathcal{B} \leftarrow \emptyset$ 初始化回放缓冲区
\While{未结束}

    \For{轨迹 $j = 1, \dots, m$}
        \State 使用策略 $\pi$ 收集轨迹 $\tau^j \leftarrow \{(s_t, \bar{x}_t, a_t, r_t^j)_{t=0}^{T-1}, \bar{s}_T^j, \bar{x}_T\}$
        \For{$t = 0, \dots, T-1$}
            \For{扩散时间步 $i \in \mathbb{K}$}
                \State $\epsilon_i \sim \mathcal{N}(0, I)$
                \State $\hat{\epsilon}_i \leftarrow f(\sqrt{\alpha_i}\bar{x}_{t+1} + \sqrt{1 - \alpha_i}\epsilon_i, c)$
            \EndFor
            \State 根据式 (8) 使用 $\{\epsilon_i, \hat{\epsilon}_i\}_{i \in \mathbb{K}}$ 计算先验奖励 $r_t^{\mathrm{smp}}$
            \State $r_t \leftarrow w^{\mathrm{prior}} r_t^{\mathrm{smp}} + w^g r_t^g$
            \State 将 $r_t$ 记录到 $\tau^j$ 中
        \EndFor
        \State 将 $\tau^j$ 存入 $\mathcal{B}$
    \EndFor
    \State 使用轨迹集合 $\{\tau^j\}_{j=1}^m$ 更新 $V$ 与 $\pi$

\EndWhile
\end{algorithmic}
\end{algorithm}
\end{document}
</pre>

## 五、本项目实现与实验 (Smp-Yangge-G1)

在 Mjlab/Mimic 中实现并注册了秧歌舞蹈跟踪任务 `Smp-Yangge-G1`, 将 SMP 风格奖励与 tracking MDP 结合, 完整跑通"扩散模型预训练 $\rightarrow$ PPO 策略训练 $\rightarrow$ sim2sim $\rightarrow$ 真机部署"流程.

### 5.1 任务设置

| 项目 | 配置 |
| --- | --- |
| 参考动作 | 30 段秧歌参考动作 (`datasets/motions/yangge/*.npz`, tracking 格式, 50 fps, 由原始 30 fps CSV 插值生成) |
| 并行环境 | 12288 envs; 每个环境固定分配给一个动作, 按 `motion_weights.yaml` 权重用最大余数法分配 (6 段动作权重 2, 其余为 1) |
| Episode | 20 s (1000 步, 50 Hz); 多数秧歌动作时长 4.9–11.9 s |
| 策略/价值网络 | MLP 512-256-128, ELU, 观测归一化; 高斯策略, `init_std=0.3` (固定不学习) |
| PPO | `num_steps_per_env=24`, 5 epochs, 4 mini-batches, `clip_param=0.2`, `gamma=0.99`, `lam=0.95`, 自适应学习率 (`desired_kl=0.01`, 初始 1e-3) |
| 观测 | Actor 160 维: command(58) + anchor 位置(3)/朝向(6) + IMU 线速度(3)/角速度(3) + 关节位置(29)/速度(29) + 上一动作(29); critic 额外包含 `body_pos`, `body_ori` |
| 动作 | 29 个关节的位置设定点 (与 tracking 任务一致) |
| 终止条件 | `anchor_pos` (0.25), `anchor_ori` (0.8), `ee_body_pos` (0.25), `self_collision`, `time_out` |
| 初始化 | 参考动作 RSI (从所属舞蹈采样帧 reset), 并用该动作前 `W=10` 帧参考数据预热 SMP 特征缓冲; 本任务关闭 GSI |

### 5.2 SMP 奖励与多动作命令

奖励采用论文的**加法**形式:

$$
r_t = w^{\mathrm{prior}} r_t^{\mathrm{smp}} + w^{g} r_t^{g} + r^{\mathrm{reg}}
$$

- $w^{\mathrm{prior}} = 1.0$, $w^{g} = 1.0$, $\mathbf{w}_s = 1.0$; 扩散时间步集合 $\mathbb{K} = \{8, 15, 22\}$, 每个时间步的 SDS 误差使用运行均值归一化 (`DiffNormalizer`), 保证 $r_t^{\mathrm{smp}} \in (0, 1]$.
- 6 项 tracking 奖励: anchor 位置(0.5, std 0.3)/朝向(0.5, std 0.4), body 位置(1.0, std 0.3)/朝向(1.0, std 0.4)/线速度(1.0, std 1.0)/角速度(1.0, std 3.14); 正则项 `action_rate_l2=-0.1`, `joint_limit=-10.0`.
- `MultiMotionCommand`: 复用 mjlab tracking MDP 接口, 支持多动作环境分配 (largest-remainder)、每个动作独立的自适应失败区间采样 (`sampling_mode="adaptive"`), 以及 `prime_smp_buffer` 在 reset 时按所属动作的真实历史帧预热特征窗.

### 5.3 扩散模型预训练

在 30 段秧歌 window 数据 (`datasets/npz/yangge`, 共 10184 个 `(10, 59)` 窗口) 上以 DDPM $\epsilon$-prediction 训练 DiT 去噪器, L1 损失, 每个样本 10 组 `(t, ε)` 采样:

| 项目 | 配置 |
| --- | --- |
| 模型 | DiT-style Transformer, d_model 128, 4 heads, 3 layers, adaLN-single, SwiGLU, 约 962,738 参数 |
| 输入 | 窗口 `W=10`, 特征维 59 (根节点局部线/角速度, 关节局部旋转/速度, 末端执行器局部 3D 位置) |
| 扩散 | `num_timesteps=50`, 训练 epochs 10000, batch 1024, AdamW lr 3e-4, weight_decay 1e-4 |
| 训练耗时 | 约 1 h 58 min (2026-10-18 22:29 $\rightarrow$ 2026-10-19 00:27, 单卡) |
| 收敛 | 训练 L1 loss: $0.855 \rightarrow 0.048$ |
| 产物 | `logs/pretrain/pretrain/20261018_222952/pretrained.pt` (加载到 SMP 奖励) |

### 5.4 PPO 策略训练与结果

训练日志: `logs/rsl_rl/smp_yangge_g1/2026-10-19_00-58-51_smp_yangge_g1`, 共 15008 次迭代 (0–15007), 12288 envs, 约 15 h 51 min (2026-10-19 00:58 $\rightarrow$ 16:49).

| 指标 (最后 50 迭代均值) | 数值 |
| --- | ---: |
| `Train/mean_reward` | 30.83 (末值 36.95, 峰值 44.68) |
| `Train/mean_episode_length` | 429.7 步 (末值 512.9 步, 约 10.3 s) |
| `Episode_Reward/smp_prior` | 0.210 (峰值 0.257) |
| `Metrics/motion/error_anchor_pos` | 0.187 m (末值 0.184 m) |
| `Metrics/motion/error_body_pos` | 0.121 m (末值 0.108 m) |
| `Metrics/motion/error_body_rot` | 0.340 rad (末值 0.324 rad) |
| `Metrics/motion/error_body_lin_vel` | 0.500 m/s |
| `Metrics/motion/error_body_ang_vel` | 2.116 rad/s |
| `Episode_Termination/time_out` | 8.68 (末值 9.63) 每迭代 |
| `Episode_Termination/self_collision` | 16.84 (末值 15.83) 每迭代 |

> 说明: `Train/mean_episode_length` 低于 1000 步上限是因为部分回合被 `self_collision`/`ee_body_pos` 等终止条件提前结束; 训练后期 `smp_prior` 奖励稳定在 0.21 左右, 锚点/身体位置误差分别降至 0.19 m / 0.12 m. 末值取最后一次迭代, 均值取最后 50 次迭代.

### 5.5 部署

- **Sim2sim**: 在 MuJoCo sim2sim 环境中验证 6 段展示动作 (跺颤步, 狗熊哆嗦毛, 浪子踢球, 闪身步, 提背鼓, 摇头晃脑), 见顶部 sim2sim 视频.
- **真机**: 在 Unitree G1 上完成策略部署 (与朋友合作执行), 成功复现闪身步动作, 见顶部真机视频.
