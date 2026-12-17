# 带感知的人形机器人运控 (AME / PHP / Hiking in the Wild)

## 项目概述

本方向围绕 Unitree G1 (29 DOF) 人形机器人的**带感知运动控制**展开，在 IsaacLab / IsaacGym 平台上复现并训练了三类代表性工作:

| 工作 | 感知输入 | 核心方法 | 状态 |
| --- | --- | --- | --- |
| **AME-2** | 高程图 (含不确定性) | 注意力地图编码 + 概率融合神经建图 + Teacher-Student 蒸馏 | 仿真复现 (G1 / B2) |
| **PHP** (Perceptive Humanoid Parkour) | RayCaster 地形高度扫描 | 带感知运动跟踪 (HOI terrain mimic, 课程学习 + 域随机化) | 完成训练与 ONNX 导出 (G1, 仿真) |
| **Hiking in the Wild** | 原始深度图 (64×36, 8 帧历史) | 单阶段端到端 RL, CNN 深度编码 + 4 专家 MoE, PPO + AMP 判别器 | 完成 60000 迭代训练与 sim2sim (G1, 仿真) |

> 受限于实验条件，目前所有策略均为**仿真训练 + sim2sim 验证**，尚未在真机部署。

---

## 一、AME-2: 注意力地图编码与不确定性感知建图

### 1.1 方法

AME-2 提出了结合显式地形地图可解释性与端到端学习敏捷性的感知运控框架，包含三个核心模块:

- **基于注意力的地图编码**: 本体感知经 MLP 编码后与局部高程图 CNN 特征联合生成 Query，以高程图逐点特征作为 Key/Value 进行多头注意力 (MHA)，根据当前机器人状态动态聚焦关键地形区域；全局最大池化特征与注意力加权特征拼接后送入策略 MLP.
- **轻量级不确定性感知建图**: 局部高程图由概率 CNN 联合预测高程与对数方差，训练采用 $\beta$-NLL 损失 ($\beta=0.5$) 并用总变差 (TV) 对样本重加权；全局地图 (高程层 + 方差层) 采用**概率赢家通吃**融合策略，抑制重复观测被遮挡区域造成的过度自信.
- **Teacher-Student 蒸馏**: 教师策略使用真值高程图与特权本体状态训练；学生策略使用神经建图输出，通过 PPO 损失 + 动作蒸馏损失 + 地图表征对齐损失迁移教师行为，并结合动力学随机化与传感器噪声增强 sim2real 鲁棒性.

### 1.2 实现细节

| 项目 | 配置 |
| --- | --- |
| 机器人 | Unitree G1 (人形) / Unitree B2 (四足) |
| 观测 | 本体感知 + 高程图扫描 (vector map scans, 形状 $L \times W \times 3$) |
| 奖励 | 线速度跟踪 (+5.0), 角速度跟踪 (+3.0), 终止惩罚 (-200), 碰撞 (-1), 动作变化率 ($-5\times10^{-3}$), 关节加速度 ($-2.5\times10^{-7}$), 力矩 ($-2\times10^{-5}$), 关节位置/速度/力矩限制, 接触力, 足端滑移, 关节偏离, no-fly, 身体水平等 |
| 域随机化 | startup: 刚体材质, 基座质量, 质心; reset: 外力/外力矩, 根状态均匀重置, 关节按比例重置; interval: 速度脉冲推搡 |
| 地形验证 | 台阶 (stacks), 栏杆 (rails), 金字塔台阶 (pyramid stairs), 间隙 (hf gaps) 等 |

### 1.3 仿真演示

<video width="1080" controls src="../public/projects/ame/g1-stacks-ame2.mp4"></video>

<video controls src="../public/projects/ame/g1-rails-ame2.mp4" title="Title"></video>
<video controls src="../public/projects/ame/g1-pyramid_stairs-ame2.mp4" title="Title"></video>
<video controls src="../public/projects/ame/g1-hf_gaps-ame2.mp4" title="Title"></video>

---

## 二、PHP: 带感知人形机器人运动跟踪

参考论文: *Perceptive Humanoid Parkour: Chaining Dynamic Human Skills via Motion Matching* (arXiv:2602.15827). 论文通过 Motion Matching 将重定向的人体原子技能组合为长时序参考轨迹，训练运动跟踪 RL 专家策略，再通过 DAgger + RL 蒸馏为深度感知的多技能学生策略，实现 Unitree G1 的攀爬 (1.25 m 墙)、翻越、长时序跑酷.

**本项目复现范围**: 基于 Unitree RL Lab / HOI_Mimic 在 G1-29DOF 上实现带感知运动跟踪 (perceptive raycast) 任务 `Unitree-G1-29dof-Mimic-HOI_terrain-Perceptive-Raycast`: 在固定 HOI 障碍物地形 (`climb_15` 多箱体地形) 上进行运动跟踪训练，为 policy 与 critic 接入躯干挂载的合并地形 RayCaster 高度扫描.

### 2.1 感知与观测链路

```text
climb_15 地形 metadata / mjcf_boxes + ground plane
        ↓
HOI terrain mesh → torso_link RayCaster (HoiMergedTerrainRayCaster)
        ↓
mdp.height_scan (offset=0.5, clip=[-1, 5])
        ↓
policy / critic observations → PPO policy
```

| 项目 | 配置 |
| --- | --- |
| 任务 | `Unitree-G1-29dof-Mimic-HOI_terrain-Perceptive-Raycast` |
| 地形 / 参考运动 | `climb_15_z_scale_1.0_mimic` (固定多箱体障碍 + 地面), 单参考运动 tracking |
| 高度扫描 | `GridPatternCfg(size=[1.6, 1.6], resolution=0.1)` → 17×17 = 289 点; 挂载 `torso_link`, `ray_alignment="yaw"`; `rebake_on_reset=False`; 读取 `mjcf_boxes` 构建感知 mesh 并包含 ground plane |
| 观测 (policy) | `motion_command` (58), `motion_anchor_ori_b` (6, noise ±0.05), `projected_gravity` (3, noise ±0.05), `height_scanner` (289, noise ±0.02), `base_ang_vel` (3, noise ±0.2), `joint_pos_rel` (29, noise ±0.01), `joint_vel_rel` (29, noise ±0.5), `last_action` (29); 本体项与高度扫描均带 `history_length=8` |
| 观测 (critic) | 额外包含 `motion_anchor_pos_b`, `body_pos`, `body_ori`, `base_lin_vel` 等特权信息; 无噪声 |
| 动作 | 29 关节位置目标 (`JointPositionAction`, 默认关节偏置 + 逐关节 scale, `step_dt=0.02 s` → 50 Hz), PD 增益按 G1 关节分组配置 (如 hip/knee stiffness 40.2/99.1 等) |
| Episode | 30 s (1500 步) |
| 并行环境 | 4096, `env_spacing=4.5 m` |
| 策略 / PPO | ActorCritic MLP 512-256-128 ELU, `init_noise_std=1.0`; `num_steps_per_env=24`, 5 epochs, 4 mini-batches, `clip_param=0.2`, `gamma=0.99`, `lam=0.95`, `entropy_coef=0.005`, 自适应学习率 (`desired_kl=0.01`, 初始 1e-3) |

### 2.2 奖励、终止与课程

- **跟踪奖励**: `motion_global_anchor_pos` (+0.5, std 0.3), `motion_global_anchor_ori` (+0.5, std 0.4), `motion_body_pos` (+1.0, std 0.3), `motion_body_ori` (+1.0, std 0.4), `motion_body_lin_vel` (+1.0, std 1.0), `motion_body_ang_vel` (+1.0, std 3.14).
- **正则**: `action_rate_l2` (-0.1), `joint_limit` (-10.0), `applied_torque_limits_by_ratio` (-0.05), `undesired_contacts` (-0.1).
- **终止**: `anchor_pos` (0.25), `anchor_ori` (0.8), `ee_body_pos` (0.55), `invalid_robot_state`, `time_out`.
- **课程 `HOI curriculum`**: 随训练进展逐级放开 `push_level` (推力等级 0 → 7)、`ee_threshold_level` (末端误差阈值等级 0 → 7, 当前阈值 0.30), 以及域随机化范围: 刚体摩擦 0.2–1.8, 恢复系数 0.0–0.6, 基座质心 x ±0.03 / y,z ±0.06, 关节零偏 (ankle ±0.12, 其他 ±0.012), 速度推力 0.2–1.5 等.
- **高度扫描训练**: 输入为相对高度 $h = z_{sensor} - z_{hit} - 0.5$, 裁剪到 $[-1, 5]\,\text{m}$; policy 侧注入 ±0.02 均匀噪声, critic 侧使用无噪声特权高度.

### 2.3 训练结果

训练日志: `/opt/deepblue/HOI_Mimic/logs/rsl_rl/unitree_g1_29dof_mimic_hoi_terrain_perceptive_raycast/2026-09-19_11-10-19`, 共 **31176 次迭代** (0–31175), 4096 envs, 约 **34 小时** (2026-09-19 11:10 → 2026-09-20 21:14).

| 指标 (最后 50 迭代均值) | 数值 |
| --- | ---: |
| `Train/mean_reward` | 97.23 (末值 96.50, 峰值 102.25) |
| `Train/mean_episode_length` | 1424.6 / 1500 步 (约 28.5 s, 末值 1414.0) |
| `Episode_Termination/time_out` | 0.901 每迭代 (约 90% episode 跑满) |
| `Episode_Termination/anchor_pos` | 0.037 |
| `Episode_Termination/ee_body_pos` | 0.069 |
| `Metrics/motion/error_body_pos` | 0.058 m |
| `Metrics/motion/error_body_rot` | 0.179 rad |
| `Metrics/motion/error_anchor_pos` | 0.208 m |
| `Metrics/motion/error_anchor_rot` | 0.142 rad |
| `Metrics/motion/error_body_lin_vel` | 0.701 m/s |
| `Metrics/motion/error_body_ang_vel` | 2.239 rad/s |
| `Episode_Reward/motion_body_pos` | 0.922 (满分 1.0) |
| `Episode_Reward/motion_body_ori` | 0.804 |
| `Episode_Reward/motion_body_lin_vel` | 0.617 |
| `Episode_Reward/motion_body_ang_vel` | 0.576 |
| `Episode_Reward/motion_global_anchor_pos` | 0.360 |
| `Episode_Reward/motion_global_anchor_ori` | 0.430 |
| 课程进度 | `push_level = 7`, `ee_threshold_level = 7`, `ee_threshold_value = 0.30` |

- 导出产物: `exported/policy.pt`, `exported/policy.onnx`, `exported/policy.onnx.data`.
- 当前结果: 在带障碍物地形 (climb_15) 上完成带感知运动跟踪策略训练并导出 ONNX; 受限于没有真机, 未进行真机部署.

---

## 三、Hiking in the Wild: 单阶段端到端深度感知 Parkour

参考论文: *Hiking in the Wild: A Scalable Perceptive Parkour Framework for Humanoids* (arXiv:2601.07718). 论文以原始深度图和本体感知为输入, 通过单阶段端到端 RL 训练 MoE 结构策略, 结合 Terrain Edge Detection + Foot Volume Points 足端安全约束与 Flat Patch Sampling 命令生成, 在 Unitree G1 上实现最高 2.5 m/s 的室外复杂地形行走 (楼梯, 沟壑, 斜坡, 草地等).

**本项目复现范围**: 在 InstinctLab / instinct_rl 平台上训练 G1 parkour 深度感知策略 `g1_parkour`: 单阶段 PPO (WasabiPPO, 带 AMP 判别器风格约束) + 深度 CNN 编码器 + 4 专家 MoE 策略; 训练 60000 迭代并完成 sim2sim 验证.

### 3.1 任务与策略结构

| 项目 | 配置 |
| --- | --- |
| 机器人 | Unitree G1 (人形), 20 s episode (1000 步 @50 Hz) |
| 并行环境 | 1024 envs |
| 策略 | `EncoderMoEActorCritic`: 深度编码器 `Conv2dHeadModel` (输入 4 帧深度, 3×3 卷积, 通道 4→256, 隐藏 256/256, 输出 128, ReLU, maxpool) + 4 专家 MoE (actor/critic MLP 256-128-64, ELU) |
| 深度输入 | `camera` 64×36 深度图 (`distance_to_image_plane_noised_history`), 取 8 帧历史 (`num_output_frames=8`, `history_skip_frames=5`, 延迟范围 0–1 帧); 仿真噪声管线: crop & resize (crop `[18,0,16,16]`), 高斯模糊 (kernel 3, σ=1), 深度归一化到 [0,1] (深度范围 0–2.5 m) |
| 本体观测 | `base_ang_vel` (scale 0.25, noise ±0.2), `projected_gravity` (noise ±0.05), `velocity_commands`, `joint_pos` (noise ±0.01), `joint_vel` (scale 0.05, noise ±0.5), `actions`, 均 `history_length=8` |
| 动作 | `JointPositionAction`, use_default_offset, 按关节组设置 scale (hip yaw/pitch 0.548, hip roll/knee 0.351, ankle/waist/shoulder/elbow 0.439, wrist 0.0745) |
| 算法 | `WasabiPPO` (PPO + AMP 判别器): 5 epochs, 4 mini-batches, lr 1e-3 adaptive, `entropy_coef=0.006`, `gamma=0.99`, `lam=0.95`; 判别器 MLP 1024-512 ReLU, 最小二乘对抗损失 + 梯度惩罚 (系数 5.0), 风格奖励系数 0.25 |
| 命令 | `PoseVelocityCommand`, 每 8–12 s 重采样; 不同地形使用不同速度范围 (perlin rough / square gaps / pyramid stairs / obstacles 等, 线速度约 0.45–1.0 m/s, 角速度 ±1.0 rad/s), 仅正向线速度 |

### 3.2 地形、奖励与安全机制

- **地形生成器**: 10×20 个 8 m×8 m 网格块, 难度范围 [0,1], 初始最大地形等级 5; 子地形占比: `perlin_rough` 5%, `perlin_rough_stand` 5%, `square_gaps` 10%, `pyramid_stairs` 15%, `pyramid_stairs_high` 10%, `pyramid_stairs_inv` 15%, `pyramid_stairs_inv_high` 10%, `perlin_discrete_obstacles` 10%, `random_multi_box` 10%, `perlin_pyramid_sloped` 10%.
- **关键奖励** (权重): 线速度跟踪 `track_lin_vel_xy_exp` (+2.0, std 0.5), 角速度跟踪 `track_ang_vel_z_exp` (+2.0, std 0.5), `is_alive` (+3.0), `feet_air_time` (+0.5), `heading_error` (-1.0), `dont_wait` (-0.5), `stand_still` (-0.3), `volume_points_penetration` (-4.0), `feet_slide` (-0.4), 以及动作变化率, 关节位置/速度/力矩限制, 足端朝向, 身体水平, 膝关节/髋关节偏离等正则项.
- **足端安全 (Terrain Edge Detection + Foot Volume Points)**: 腿部挂载 `leg_volume_points` 虚拟点传感器, 惩罚足端体积点与地形边缘/障碍物的穿透 (`volume_points_penetration`), 促使策略将脚落在安全平坦区域.
- **域随机化**: 摩擦系数 0.3–1.6 (静/动) / 恢复系数 0.05–0.5 (64 buckets), 根状态重置 (位置 ±0.1 m, yaw ±0.1 rad, 速度 ±0.2), 关节初始偏移 ±0.15 rad.
- **终止条件**: `time_out`, `bad_orientation`, `base_contact`, `root_height`, `terrain_out_bound`, `dataset_exhausted`.

### 3.3 训练结果

训练日志: `/opt/deepblue/instinctlab/logs/instinct_rl/g1_parkour/20260922_201449_from20260921_153651` (从 `20260921_153651` 的 30000 迭代 checkpoint 续训), 本段共 **30000 次迭代** (30000–59999), 1024 envs, 约 **25 小时** (2026-09-22 20:14 → 2026-09-23 21:24); 前后两段累计 **60000 次迭代**.

| 指标 (最后记录值) | 数值 |
| --- | ---: |
| `Train/mean_reward_0` | 103.13 (峰值 113.43) |
| `Train/mean_episode_length` | 949.6 / 1000 步 (约 19.0 s) |
| `Episode_Termination/time_out` | 0.923 (约 92% episode 跑满 20 s) |
| `Episode_Termination/root_height` | 0.057 |
| `Episode_Termination/bad_orientation` | 0.014 |
| `Episode/Curriculum/terrain_levels` | 6.22 (峰值 6.59, 起始约 0.90) |
| `Episode/Metrics/base_velocity/error_vel_xy` | 0.365 m/s |
| `Episode/Metrics/base_velocity/error_vel_yaw` | 0.645 rad/s |
| `Episode/Metrics/base_velocity/tracking_exp_vel_xy` | 0.7845 |
| `Episode/Metrics/base_velocity/tracking_exp_vel_yaw` | 0.5832 |
| `Step/discriminator_reward` | 0.600 |
| `Policy/mean_noise_std` | 0.643 |

**训练过程说明**:
- 前 30000 迭代 (1024 并行环境): reward 已较高且 play 环境可行走, 但 sim2sim 中无法跨过第一块障碍物的沟壑.
- 后 30000 迭代: 策略可以跨过沟壑并稳定行走, 能追踪速度指令; 但尚不能保证 100% 成功, 偶有失误或摔倒. 考虑训练时间与计算资源未继续训练.
- 导出产物: `exported/actor.onnx`, `exported/actor.onnx.data`, `exported/0-depth_encoder.onnx`.

### 3.4 Sim2sim 演示

<video width="1080" controls src="../public/projects/humanoid_parkour/instinct-demo2.mp4"></video>

> 注: sim2sim 使用 MuJoCo 环境回放训练策略, 受限于没有真机, 未进行真机部署.

---

## 四、总结

| 方向 | 关键收获 |
| --- | --- |
| AME-2 | 注意力地图编码 (本体感知 Query + 高程图点云 Key/Value) 与不确定性感知神经建图 (概率赢家通吃融合) 的完整复现, 以及 Teacher-Student 蒸馏流程 |
| PHP | 在 HOI 多箱体障碍地形上接入 RayCaster 高度扫描 (289 点 × 8 帧历史) 完成带感知运动跟踪策略训练, 课程推进至最高等级 (push/ee threshold level 7), 轨迹跟踪 body 位置误差 0.058 m, 90% episode 跑满 30 s |
| Hiking in the Wild | 单阶段端到端深度感知 (64×36 深度图 8 帧历史) + CNN 深度编码 + 4 专家 MoE + PPO/AMP 训练, 累计 60000 迭代, 地形课程等级达到 6.22, 92% episode 跑满 20 s, sim2sim 可通过沟壑并追踪速度指令 |
