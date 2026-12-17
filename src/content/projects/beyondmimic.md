# BeyondMimic

## 视频演示

## 真机

<video width="1080" controls src="../public/projects/beyondmimic/gouxiongduosuomao_real.mp4"></video>

### BeyondMimic 第一阶段：运动跟踪策略训练(sim2sim)

<video width="1080" controls src="../public/projects/beyondmimic/beyondmimic-stage1-sim2sim.mp4"></video>

### BeyondMimic 第二阶段：潜在扩散模型训练与引导推理(sim2sim)

<video width="1080" controls src="../public/projects/beyondmimic/beyondmimic-stage2-sim2sim.mp4"></video>

### 第一阶段 play 演示视频

<div class="video-grid">
<figure>
<video width="100%" controls src="../public/projects/beyondmimic/beyondmimic-duochanbu.mp4"></video>
<figcaption>跺颤步</figcaption>
</figure>
<figure>
<video width="100%" controls src="../public/projects/beyondmimic/beyondmimic-gouxiongduosuomao.mp4"></video>
<figcaption>狗熊哆嗦毛</figcaption>
</figure>
<figure>
<video width="100%" controls src="../public/projects/beyondmimic/beyondmimic-langzitiqiu.mp4"></video>
<figcaption>浪子踢球</figcaption>
</figure>
<figure>
<video width="100%" controls src="../public/projects/beyondmimic/beyondmimic-shanshenbu.mp4"></video>
<figcaption>闪身步</figcaption>
</figure>
<figure>
<video width="100%" controls src="../public/projects/beyondmimic/beyondmimic-tibeigu.mp4"></video>
<figcaption>提背鼓</figcaption>
</figure>
<figure>
<video width="100%" controls src="../public/projects/beyondmimic/beyondmimic-yaotouhuangnao.mp4"></video>
<figcaption>摇头晃脑</figcaption>
</figure>
</div>

BeyondMimic 的核心思想在于将人形机器人控制分解为两个相互衔接的阶段：第一阶段通过可扩展的强化学习运动跟踪，从无标签人类运动数据中习得大量具有人类敏捷性与自然性的原子技能；第二阶段将已习得的运动跟踪策略蒸馏到潜在空间，并在该潜在空间上训练状态—动作扩散模型，从而利用扩散模型对数据分布梯度的建模能力，在推理阶段通过分类器引导实现在线任务优化。由此，系统无需针对下游任务重新训练或微调，即可完成速度跟踪、路点导航、摇杆遥操作、运动补间与避障等未见任务，并在真实人形机器人上实现零样本部署。

## 一、总体原理

设机器人运动跟踪问题为一个马尔可夫决策过程，其状态、动作与奖励均由统一的、与具体运动无关的公式定义。对于一段人类重定向参考运动，记其逐帧广义位置与速度分别为

$$
\mathbf{q}^{\mathrm{ref}}=(\mathbf{p}^{\mathrm{ref}}, R^{\mathrm{ref}}, \boldsymbol{\theta}^{\mathrm{ref}})\in\mathbb{R}^{3}\times \mathbf{SO}(3)\times\mathbb{R}^{n_{\mathrm{jnt}}}, 
$$

$$
\mathbf{v}^{\mathrm{ref}}=(\mathbf{v}^{\mathrm{ref}}, \boldsymbol{\omega}^{\mathrm{ref}}, \dot{\boldsymbol{\theta}}^{\mathrm{ref}})\in\mathbb{R}^{3}\times\mathbb{R}^{3}\times\mathbb{R}^{n_{\mathrm{jnt}}}.
$$

其中 $n_{\mathrm{jnt}}$ 为机器人关节数。通过前向运动学可得到各刚体 $b\in\mathcal{B}$ 的位姿 $T_b^{\mathrm{ref}}=(\mathbf{p}_b^{\mathrm{ref}}, R_b^{\mathrm{ref}})$ 与旋量 $\mathcal{V}_b^{\mathrm{ref}}=(\mathbf{v}_b^{\mathrm{ref}}, \boldsymbol{\omega}_b^{\mathrm{ref}})$。为避免相邻连杆冗余，选取目标刚体集合 $\mathcal{B}_{\mathrm{target}}\subset\mathcal{B}$，其中末端执行器集合为 $\mathcal{B}_{\mathrm{ee}}\subseteq\mathcal{B}_{\mathrm{target}}$。

为了在扰动与仿真到现实差异下允许全局漂移，同时保持运动风格，策略并不直接跟踪全局绝对位姿，而是跟踪以锚点刚体 $b_{\mathrm{anchor}}$ 为中心的相对位姿。锚点自身直接跟随参考：

$$
T_{\mathrm{anchor}}^{\mathrm{des}}=T_{\mathrm{anchor}}^{\mathrm{ref}}.
$$

对于非锚点刚体 $b\neq b_{\mathrm{anchor}}$，其期望位姿由参考位姿经偏航对齐、高度保持的变换 $\mathcal{A}(\cdot)$ 得到：

$$
T_b^{\mathrm{des}}=\mathcal{A}\left(T_b^{\mathrm{ref}}, T_{\mathrm{anchor}}\right), 
$$

而期望旋量保持不变：

$$
\mathcal{V}_b^{\mathrm{des}}=\mathcal{V}_b^{\mathrm{ref}}.
$$

由此，运动跟踪目标为

$$
\{T_{\mathrm{anchor}}^{\mathrm{des}}, \mathcal{V}_{\mathrm{anchor}}^{\mathrm{des}}, \{T_b^{\mathrm{des}}, \mathcal{V}_b^{\mathrm{des}}\}_{b\in\mathcal{B}_{\mathrm{target}}}\}.
$$

该设计既保留了运动风格，又允许良性全局漂移，从而提升鲁棒性与仿真到现实迁移能力。

## 二、第一阶段：可扩展运动跟踪的强化学习方法

第一阶段使用统一的强化学习配方训练每个运动的跟踪策略。其观测空间为连续、机器人中心式表示，且不进行时间堆叠：

$$
\mathbf{o}=[\psi, \mathbf{e}_{\mathrm{anchor}}, \mathcal{V}_{\mathrm{imu}}, \theta-\theta^{0}, \dot{\theta}, \mathbf{a}_{\mathrm{last}}].
$$

其中 $\psi=[\theta^{\mathrm{ref}}, \dot{\theta}^{\mathrm{ref}}]$ 为运动相位，仅作为进度提示；$\mathbf{e}_{\mathrm{anchor}}\in\mathbb{R}^{9}$ 为锚点位姿误差，包含位置误差与由旋转误差矩阵前两列构成的 6D 方向误差；$\mathcal{V}_{\mathrm{imu}}\in\mathbb{R}^{6}$ 为 IMU 坐标系下的旋量；$\theta-\theta^{0}$ 与 $\dot{\theta}$ 分别为相对默认关节位置与关节速度；$\mathbf{a}_{\mathrm{last}}$ 为上一时刻动作。动作定义为归一化关节位置设定点：

$$
\theta^{\mathrm{sp}}=\theta^{0}+\alpha\odot\mathbf{a}, 
$$

其中 $\mathbf{a}\in\mathbb{R}^{n_{\mathrm{joint}}}$ 为策略输出，$\alpha$ 为逐关节动作尺度，$\odot$ 表示逐元素乘积。该设定点作为位置 PD 控制器的指令，用于生成关节力矩，而非高精度位置目标。

奖励函数由统一任务项与三个正则项组成：

$$
r=r_{\mathrm{task}}-\lambda_l r_{\mathrm{limit}}-\lambda_s r_{\mathrm{smooth}}-\lambda_c r_{\mathrm{contact}}.
$$

任务项对所有目标刚体的位置、方向、线速度与角速度误差进行高斯型指数映射：

$$
r_{\mathrm{task}}=\sum_{s\in\{\mathbf{p}, R, \mathbf{v}, \boldsymbol{\omega}\}}r(\bar{e}_s, \sigma_s), 
$$

其中

$$
r(\bar{e}_s, \sigma_s)=\exp\left(-\bar{e}_s/\sigma_s^2\right), 
$$

而 $\bar{e}_s$ 为各目标刚体上对应误差的均方值。正则项分别为关节限位惩罚

$$
r_{\mathrm{limit}}=\sum_{j=1}^{N_j}\left[\max(l_j-\theta_j, 0)+\max(\theta_j-u_j, 0)\right], 
$$

动作平滑惩罚

$$
r_{\mathrm{smooth}}=\|\mathbf{a}_t-\mathbf{a}_{t-1}\|_2, 
$$

以及自接触惩罚

$$
r_{\mathrm{contact}}=\sum_{b\notin\mathcal{B}_{\mathrm{ee}}}\mathbf{1}\left[\|\mathbf{f}_b^{\mathrm{self}}\|>f_{\mathrm{th}}\right].
$$

训练中使用有限的域随机化，仅对真实不确定物理属性进行随机化，包括接触摩擦、恢复系数、默认关节位置偏移、躯干质心偏移以及周期性根速度扰动。为提升长序列中困难片段的训练效率，采用自适应采样：将参考运动划分为 $S$ 个一秒区间，每个区间的失败率用指数滑动平均更新：

$$
\bar{f}_s\leftarrow 0.999\bar{f}_s+0.001f_s.
$$

随后加入均匀底噪 $\bar{f}_s\leftarrow\bar{f}_s+0.1/S$，并施加非因果指数衰减核 $k(u)=\rho^u$，得到采样概率

$$
p_s=\frac{\sum_{u=0}^{K-1}\rho^u\bar{f}_{s+u}}{\sum_{j=1}^{S}\sum_{u=0}^{K-1}\rho^u\bar{f}_{j+u}}.
$$

最终按归一化概率 $\hat{p}_s=p_s/\sum_j p_j$ 进行多项式采样，以选择回合初始相位。

## 三、第二阶段：潜在状态—动作扩散模型

第二阶段的目标是学习人类运动跟踪策略所产生的状态—动作轨迹分布，并在推理时通过任务成本引导生成新轨迹。直接对原始动作空间进行扩散并不稳定，因为 PD 设定点包含尖锐力矩尖峰且不规则；同时大扩散网络会带来不可忽略的推理延迟。因此，BeyondMimic 采用潜在扩散模型：先训练一个条件变分自编码器，将运动跟踪策略压缩到平滑、结构化的潜在空间，再在该潜在空间上训练状态—潜变量扩散模型。

VAE 的编码器仅接收参考运动相关分量：

$$
\mathbf{z}=\mathcal{E}(\boldsymbol{\psi}, \mathbf{e}_{\mathrm{anchor}}), 
$$

解码器则结合该潜变量与其他本体感觉输入重构动作：

$$
\hat{\mathbf{a}}=\mathcal{D}(\mathbf{z}, [\mathbf{g}, \mathcal{V}_{\mathrm{imu}}, \boldsymbol{\theta}, \dot{\boldsymbol{\theta}}, \mathbf{a}_{\mathrm{last}}]), 
$$

其中 $\mathbf{g}$ 为根坐标系下的投影重力向量。VAE 通过 DAgger 训练，其修正 ELBO 为

$$
\mathcal{L}_{\mathrm{VAE}}=\mathbb{E}_{q_{\mathcal{E}}(\mathbf{z}|\boldsymbol{\psi}, \mathbf{e}_{\mathrm{anchor}})}\left[\|\hat{\mathbf{a}}-\mathbf{a}\|^2\right]+\beta D_{\mathrm{KL}}\left(q_{\mathcal{E}}(\mathbf{z}|\boldsymbol{\psi}, \mathbf{e}_{\mathrm{anchor}})\|\mathcal{N}(\mathbf{0}, \mathbf{I})\right).
$$

随后，滚动训练好的 VAE 策略并收集状态—潜变量轨迹：

$$
\tau=[\mathbf{s}_{t-N}, \mathbf{z}_{t-N}, \ldots, \mathbf{s}_t, \mathbf{z}_t, \ldots, \mathbf{s}_{t+H}, \mathbf{z}_{t+H}], 
$$

其中 $N$ 为历史长度，$H$ 为预测时域。扩散模型的前向过程为

$$
q_{\mathrm{forward}}(\mathbf{z}^k|\mathbf{z}^0)=\mathcal{N}\left(\sqrt{\bar{\alpha}_k}\mathbf{z}^0, (1-\bar{\alpha}_k)\mathbf{I}\right), 
$$

训练目标为预测干净潜变量：

$$
\mathcal{L}_{\mathrm{Diffusion}}=\mathbb{E}\left[\|z_{\phi}(\tau^{\mathbf{k}}, \mathbf{k})-\tau\|^2\right].
$$

反向去噪过程为

$$
\tau^{\mathbf{k}-1}=\alpha_{\mathbf{k}}\left(\tau^{\mathbf{k}}-\gamma_{\mathbf{k}}\left(\tau^{\mathbf{k}}-z_{\phi}(\tau^{\mathbf{k}}, \mathbf{k})\right)\right)+\sigma_{\mathbf{k}}\mathcal{N}(0, \mathbf{I}).
$$

推理时，当前动作由当前去噪潜变量 $\mathbf{z}_t$ 结合最新观测经 VAE 解码器得到。

## 四、基于分类器引导的在线任务优化

扩散模型学习的是数据分布得分函数 $\nabla_{\tau}\log p(\tau)$。通过贝叶斯规则，可将其转化为条件得分：

$$
\nabla_{\tau}\log p(\tau|\tau^{*})=\nabla_{\tau}\log p(\tau)+\nabla_{\tau}\log p(\tau^{*}|\tau).
$$

若以可微任务成本 $G(\tau)$ 近似条件似然，并令

$$
p(\tau^{*}|\tau)\propto\exp(-G(\tau)), 
$$

则条件得分简化为

$$
\nabla_{\tau}\log p(\tau^{*}|\tau)=-\nabla_{\tau}G(\tau).
$$

因此，在去噪过程的每一步均可注入任务成本梯度，从而在无需重新训练的情况下实现新任务优化。典型任务成本包括：摇杆速度跟踪

$$
G_{\mathrm{js}}(\hat{\tau}_i)=\frac{1}{2}\sum_{i=0}^{H}\|V_{xy, i}(\hat{\tau}_i)-\mathbf{g}_v\|^2, 
$$

路点导航

$$
G_{\mathrm{wp}}(\hat{\tau}_i)=\sum_{i=0}^{H}(1-e^{-2d_i})\|P_{xy, i}(\hat{\tau}_i)-\mathbf{g}_p\|^2+e^{-2d_i}\|V_{xy, i}(\hat{\tau}_i)\|^2, 
$$

以及基于符号距离场的避障成本

$$
G_{\mathrm{sdf}}(\hat{\tau}_i)=\sum_{i=0}^{H}\sum_{b\in\mathcal{B}}B(\mathrm{SDF}(P_{b, i}(\hat{\tau}_i))-r_b, \delta).
$$

其中 $B(x, \delta)$ 为松弛障碍函数。由此，同一扩散控制器可在推理时组合不同成本，实现未见任务组合与平滑任务切换。

## 五、整体流程

整体流程可概括为：首先收集并重定向人类运动数据；其次以统一 MDP、奖励、观测与动作定义，使用 PPO 与自适应采样训练各运动的跟踪策略；然后以 DAgger 训练条件 VAE，将运动跟踪策略蒸馏到潜在空间；接着滚动 VAE 策略并注入 OU 噪声以增强鲁棒性，收集状态—潜变量轨迹；再以自监督方式训练状态—潜变量扩散模型；最后在部署阶段，以当前状态为条件，从高斯噪声开始迭代去噪，并在每个去噪步中注入任务成本梯度，解码当前动作并执行。该流程完全任务无关，训练阶段不需要任务标签，推理阶段无需任务特定微调。

<pre class="pseudocode">
\documentclass{article}
\usepackage{algorithm}
\usepackage{algpseudocode}
\usepackage{amsmath}
\usepackage{amssymb}
\usepackage{bm}
\begin{document}

\begin{algorithm}
\caption{BeyondMimic 第一阶段：运动跟踪策略训练}
\begin{algorithmic}[1]
\Require 重定向参考运动集合 $\{\mathbf{q}^{\mathrm{ref}}, \mathbf{v}^{\mathrm{ref}}\}$，机器人模型，超参数 $\lambda_l, \lambda_s, \lambda_c, \sigma_s, \alpha$ 等
\Ensure 运动跟踪策略 $\pi_\theta$
\State 初始化策略网络 $\pi_\theta$ 与价值网络 $V_\psi$
\For{训练迭代 $m=1$ 到 $M$}

    \State 根据失败率指数滑动平均与卷积核计算各时间区间采样概率 $\hat{p}_s$
    \State 从参考运动中按 $\hat{p}_s$ 采样初始相位，并初始化机器人状态
    \State 对物理参数、关节偏移、躯干质心与根速度扰动进行域随机化
    \For{回合时间步 $t=1$ 到 $T$}
        \State 构造观测 $\mathbf{o}_t=[\psi,\mathbf{e}_{\mathrm{anchor}},\mathcal{V}_{\mathrm{imu}},\theta-\theta^{0},\dot{\theta},\mathbf{a}_{\mathrm{last}}]$
        \State 采样动作 $\mathbf{a}_t\sim\pi_\theta(\mathbf{o}_t)$
        \State 计算关节设定点 $\theta^{\mathrm{sp}}=\theta^{0}+\alpha\odot\mathbf{a}_t$ 并下发至 PD 控制器
        \State 执行动作，获得奖励
        $$
        r_t=r_{\mathrm{task}}-\lambda_l r_{\mathrm{limit}}-\lambda_s r_{\mathrm{smooth}}-\lambda_c r_{\mathrm{contact}}
        $$
        \State 判断是否因跟踪误差过大而终止回合
        \State 存储转移样本 $(\mathbf{o}_t,\mathbf{a}_t,r_t,\mathbf{o}_{t+1})$
    \EndFor
    \State 使用 PPO 更新策略网络与价值网络
    \State 根据回合失败情况更新各时间区间失败率 $\bar{f}_s$

\EndFor
\State \Return $\pi_\theta$
\end{algorithmic}
\end{algorithm}
\end{document}
</pre>

<pre class="pseudocode">
\documentclass{article}
\usepackage{algorithm}
\usepackage{algpseudocode}
\usepackage{amsmath}
\usepackage{amssymb}
\usepackage{bm}
\begin{document}

\begin{algorithm}
\caption{BeyondMimic 第二阶段：潜在扩散模型训练与引导推理}
\begin{algorithmic}[1]
\Require 运动跟踪策略 $\pi_\theta$，参考运动数据，任务成本 $G(\tau)$
\Ensure 可在线引导的潜在状态—动作扩散控制器
\State \textbf{训练阶段：}
\State 使用 DAgger 训练条件 VAE，编码器 $\mathcal{E}$ 与解码器 $\mathcal{D}$
$$
\mathcal{L}_{\mathrm{VAE}}=\mathbb{E}_{q_{\mathcal{E}}(\mathbf{z}|\boldsymbol{\psi}, \mathbf{e}_{\mathrm{anchor}})}\left[\|\hat{\mathbf{a}}-\mathbf{a}\|^2\right]+\beta D_{\mathrm{KL}}\left(q_{\mathcal{E}}(\mathbf{z}|\boldsymbol{\psi}, \mathbf{e}_{\mathrm{anchor}})\|\mathcal{N}(\mathbf{0}, \mathbf{I})\right)
$$
\State 滚动 VAE 策略并注入 OU 噪声，收集状态—潜变量轨迹
$$
\tau=[\mathbf{s}_{t-N}, \mathbf{z}_{t-N}, \ldots, \mathbf{s}_t, \mathbf{z}_t, \ldots, \mathbf{s}_{t+H}, \mathbf{z}_{t+H}]
$$
\State 训练扩散网络 $z_\phi$，最小化
$$
\mathcal{L}_{\mathrm{Diffusion}}=\mathbb{E}\left[\|z_{\phi}(\tau^{\mathbf{k}}, \mathbf{k})-\tau\|^2\right]
$$
\State \textbf{推理阶段：}
\State 输入当前状态与历史，初始化噪声轨迹 $\tau^{K}\sim\mathcal{N}(\mathbf{0}, \mathbf{I})$
\For{去噪步 $k=K$ 到 $1$}

    \State 预测干净轨迹 $\hat{\tau}=z_\phi(\tau^{k},k)$
    \State 计算任务成本 $G(\tau)$ 对轨迹的梯度 $\nabla_{\tau}G(\tau)$
    \State 按分类器引导修正得分：
    $$
    \nabla_{\tau}\log p(\tau|\tau^{*})=\nabla_{\tau}\log p(\tau)-\nabla_{\tau}G(\tau)
    $$
    \State 执行反向扩散更新：
    $$
    \tau^{k-1}=\alpha_{k}\left(\tau^{k}-\gamma_{k}\left(\tau^{k}-z_{\phi}(\tau^{k},k)\right)\right)+\sigma_{k}\mathcal{N}(0,\mathbf{I})
    $$

\EndFor
\State 从去噪后的轨迹中取当前潜变量 $\mathbf{z}_t$
\State 结合最新本体感觉观测，经 VAE 解码器得到动作
$$
\mathbf{a}_t=\mathcal{D}(\mathbf{z}_t, [\mathbf{g}, \mathcal{V}_{\mathrm{imu}}, \boldsymbol{\theta}, \dot{\boldsymbol{\theta}}, \mathbf{a}_{\mathrm{last}}])
$$
\State 执行 $\mathbf{a}_t$，并滚动至下一控制周期
\State \Return 在线引导后的动作序列
\end{algorithmic}
\end{algorithm}
\end{document}

</pre>

## 六、本项目实现与实验

在 Mjlab 中完整实现并跑通了 BeyondMimic 两阶段流程: 第一阶段为多动作并行的运动跟踪 RL (31 段秧歌参考动作), 第二阶段为自主实现的 CVAE + 状态-潜变量扩散模型 (含 DAgger 数据迭代与引导采样推理).

### 6.1 第一阶段: 多动作运动跟踪 RL (Mjlab)

- 任务: `Unitree-G1-Tracking-Multi-Priors` (G1, 29 DOF, 控制频率 50 Hz, `episode_length_s=10 s` = 500 步).
- 参考动作: 31 段秧歌参考动作 (`src/assets/motions/g1/yangge/*.npz`, tracking 格式, 来自 30 段秧歌 + 1 段 `dance1_subject2`), 按权重分配到 13312 个并行环境 (7 段动作权重 2, 其余 1).
- 多动作命令 `MultiMotionCommand`: 每个环境固定绑定一个动作; 自适应采样把参考动作划分为 1 s 区间, 按失败率 EMA (`adaptive_kernel_size=1`, `adaptive_lambda=0.8`, `adaptive_uniform_ratio=0.1`, `adaptive_alpha=0.001`) 调整采样概率.
- PPO: 策略/价值网络 MLP 512-256-128 ELU + obs normalization; `num_steps_per_env=24`, 5 epochs, 4 mini-batches, `clip_param=0.2`, `gamma=0.99`, `lam=0.95`, `entropy_coef=0.005`, 自适应学习率 (`desired_kl=0.01`, 初始 1e-3), 高斯策略 `init_std=1.0`.
- 训练过程: 共 23000 次迭代, 分 4 段续训 (`2026-10-03` / `10-17` / `10-21` / `10-22`, 最后一段 `yangge_multi/2026-10-22_21-14-25` 从 20000 续训到 23000, 约 3 h 23 min).
- 导出: 31 个分动作 ONNX 策略 (`<motion>.onnx`) + 汇总 `policy.onnx`.

**训练日志最终指标** (`2026-10-22_21-14-25`, 最后 50 次迭代均值):

| 指标 | 数值 |
| --- | ---: |
| `Train/mean_reward` | 31.51 (末值 32.13) |
| `Train/mean_episode_length` | 479.4 / 500 步 (约 9.6 s, 末值 489.6) |
| `Metrics/motion/error_body_pos` | 0.079 m |
| `Metrics/motion/error_body_rot` | 0.201 rad |
| `Metrics/motion/error_anchor_pos` | 0.330 m |
| `Metrics/motion/error_anchor_rot` | 0.111 rad |
| `Metrics/motion/error_joint_pos` | 0.840 rad |
| `Episode_Reward/motion_body_pos` | 0.890 (满分 1.0) |
| `Episode_Reward/motion_body_ori` | 0.735 |
| `Episode_Reward/motion_body_lin_vel` | 0.774 |
| `Episode_Reward/motion_body_ang_vel` | 0.619 |
| `Episode_Termination/time_out` | 25.95 每迭代 |
| `Episode_Termination/ee_body_pos` | 1.46 每迭代 |

### 6.2 第二阶段: CVAE + 状态-潜变量扩散 (自实现)

实现位于 `src/diffusion_prior/`:

| 模块 | 文件 |
| --- | --- |
| 特征布局 / 切片 | `specs.py` (actor obs 160 维, critic 286 维, action 29, joint 29, body 30) |
| 第一阶段策略 rollout 采集 | `collect.py` (支持 teacher / vae 策略, OU 动作噪声, 5 s episode 稳定性校验) |
| DAgger 学生策略与数据采集 | `dagger.py` (25 Hz 学生控制, 50 Hz 环境, 教师动作标签 + 编码器 latent 标签) |
| 离线 latent 标注 | `label.py` |
| 运动特征 / 镜像 / 归一化 | `features.py`, `mirror.py`, `dataset.py` |
| 模型 | `models/VAE.py` (CVAE), `models/LDM.py` (state-latent DiT), `models/diffusion.py` (DDPM/DDIM) |
| 训练入口 | `train.py`, `config.py` |

**CVAE (逐帧蒸馏第一阶段策略)**

- 编码器输入 $c = [\psi, e_{\mathrm{anchor}}] \in \mathbb{R}^{67}$ (command 58 + anchor 误差 9), 输出 latent $z \in \mathbb{R}^{32}$.
- 解码器输入 $[g, \mathcal{V}_{\mathrm{imu}}, \theta, \dot{\theta}, a_{\mathrm{last}}] \in \mathbb{R}^{96}$, 输出 29 维动作; 隐藏层 `[2048, 1024, 512]`.
- 训练: DAgger 行为克隆 + KL 正则 ($\beta = 10^{-3}$), AdamW lr 1e-3, batch 4096, 200 epochs, 5% episode 作为验证集 (按 episode 划分避免帧泄漏), 约 2.8M 参数.

**数据采集与 DAgger 迭代**

- 原始 teacher 数据 (`data/traj_raw.h5`): 30 段秧歌, 每段 100 个 episode, 共 3000 episodes / 750,000 步, 采集耗时 255.2 s.
- DAgger 4 轮 (`data/traj_dagger_r1..r4.h5`): 每轮 rollout 当前 CVAE 学生 (控制频率 25 Hz, 相对 50 Hz 环境每 2 步决策一次), 在访问状态上记录冻结 teacher 动作与编码器 latent; 每轮每段动作 25 个通过稳定性校验的 episode (30×25=750 episodes):

| 轮次 | episodes | steps | 采集耗时 |
| --- | ---: | ---: | ---: |
| raw (teacher) | 3000 | 750,000 | 255.2 s |
| DAgger r1 | 750 | 181,394 | 74.7 s |
| DAgger r2 | 750 | 176,301 | 99.4 s |
| DAgger r3 | 750 | 171,437 | 108.6 s |
| DAgger r4 | 750 | 169,120 | 120.1 s |

- 每次数据迭代后重新训练 VAE: `ckpt/vae.pt` (raw) $\rightarrow$ `vae_r1.pt` ... $\rightarrow$ `vae_r4.pt` (最终).
- LDM 训练数据合并 5 份 h5, 采用矢状面镜像增强后共 12000 episodes / 1,448,650 帧 (25 Hz).

**VAE 各轮验证指标** (200 epochs):

| 模型 | best_epoch | val_recon_per_dim | val_R² |
| --- | ---: | ---: | ---: |
| `vae.pt` (raw) | 190 | 0.01245 | 0.9438 |
| `vae_r1.pt` | 154 | 0.01548 | 0.9233 |
| `vae_r2.pt` | 178 | 0.01439 | 0.9225 |
| `vae_r3.pt` | 157 | 0.01767 | 0.9021 |
| `vae_r4.pt` | 143 | 0.01890 | 0.8911 |

> 随着 DAgger 轮次推进, 验证集来自学生自身访问的状态分布, 重建 $R^2$ 从 0.944 降至 0.891, 但逐维重建误差保持在 0.013–0.019 量级.

**状态-潜变量扩散模型 (State-Latent DiT)**

| 项目 | 配置 |
| --- | --- |
| 扩散对象 | 整段轨迹窗口的状态 token ($s \in \mathbb{R}^{99}$, 经重点投影 $P$ 强调根节点, $c=6$) + latent token ($z \in \mathbb{R}^{32}$), 每帧各一个 token |
| 窗口 | history $N=4$, horizon $H=16$, 当前帧 1 帧, 共 21 帧 (25 Hz 下 0.84 s) |
| 网络 | Transformer, d=512, 8 heads, 6 layers, 约 19.7M 参数; 每个 token 独立去噪步, 支持前缀 inpainting |
| 训练 | 预测干净轨迹, 1000 个扩散步, AdamW lr 1e-4, weight_decay 1e-3, batch 512, rollout EMA ($\gamma_{\max}=0.9999$), 计划 1000 epochs; 训练数据 12000 episodes / 1,448,650 帧 |
| 推理 | DDIM 20 步采样; 25 Hz 下从噪声轨迹去噪, 解码当前 latent 得动作; 可在去噪步中注入任务成本梯度做分类器/引导推理 |
| 产物 | `ckpt/vae_r4.pt`, `ckpt/ldm.pt`, `ckpt/ldm.ema.pt` |

**LDM 当前训练状态**: checkpoint `ckpt/ldm.pt` 保存于 epoch 2 / step 6726, 验证 `val_loss = 0.3897` (state 0.1661, latent 0.2236); 训练配置上限为 1000 epochs, 后续将继续训练.

### 6.3 部署

- 第一阶段策略已在 Unitree G1 真机上部署 (与朋友合作执行), 成功执行狗熊哆嗦毛等秧歌舞蹈动作, 见顶部真机视频.
- 第二阶段已完成模型实现、引导推理流程与 sim2sim 验证 (见顶部 stage2 sim2sim 视频); 尚未进行真机部署.

### 6.4 训练曲线

![alt text](../public/projects/beyondmimic/P2_scalars_mean_episode_length.png)

![alt text](../public/projects/beyondmimic/P2_scalars_error_joint_pos.png)
