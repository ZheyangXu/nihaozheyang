# 陆吾 — CyberDog2 四足速度跟踪 (Mjlab/MuJoCo)

## 项目进展

已完成 CyberDog2 在 Mjlab/MuJoCo 上的速度跟踪任务构建与训练, 并将 PACE 真机参数辨识结果回填训练环境; 已在平地与粗糙地形完成训练, 导出 ONNX 策略, 并在 Gazebo 与真机部署验证.

<video controls src="../public/projects/luwu/cyberdog2-flat.mp4" title="Title"></video>

### 训练结果

#### Flat 和 Rough 地形

<video width="1080" controls src="../public/projects/luwu/cyberdog2-flat-mjlab.mp4"></video>

<video width="1080" controls src="../public/projects/luwu/cyberdog2-rough-mjlab.mp4"></video>

### 真机部署

#### Flat

Gazebo

<video width="1080" controls src="../public/projects/luwu/cyberdog2-gazebo.mp4"></video>

真机

<video controls src="../public/projects/luwu/cyberdog2-flat.mp4" title="Title"></video>

#### Rough

<video width="1080" controls src="../public/projects/luwu/cyberdog2-gazebo-rough.mp4"></video>

---

## 1. 任务与训练配置

任务注册在 Mjlab 中, 对应 `Zouyu-Cyberdog2-Flat` 与 `Zouyu-Cyberdog2-Rough` 两个 task id.

| 项目 | 配置 |
| --- | --- |
| 机器人 | Xiaomi CyberDog2, 12 DOF (4×abad/hip/knee), 位置控制 |
| 物理引擎 | MuJoCo, `timestep = 0.005 s`, `decimation = 4` (策略频率 50 Hz) |
| Episode | 20 s = 1000 个策略步 |
| 并行环境 | Rough 4096 envs; Flat PACE 训练 8192 envs |
| 策略/价值网络 | MLP 512-256-128, ELU, 观测归一化 (obs normalization), 高斯分布 |
| PPO | `num_steps_per_env=24`, 5 epochs, 4 mini-batches, `clip_param=0.2`, `gamma=0.99`, `lam=0.95`, `entropy_coef=0.01`, 自适应学习率 (`desired_kl=0.01`, 初始 1e-3) |
| 训练轮数 | Flat 2000 iter; Rough 10000 iter |
| 导出 | `policy.onnx` (Flat / Rough 各一份), 可直接接入低层控制接口 |

平地任务在粗糙任务基础上覆盖: 地形改为 `plane`, 移除 `terrain_scan` 传感器与 actor/critic 的 `height_scan` 观测项, 并关闭地形课程.

---

## 2. PACE 执行器参数辨识结果接入

执行器参数来自 ETH RSL PACE 方法在 CyberDog2 真机上的辨识结果 (固定机身、0.1–5 Hz 扫频 chirp 激励, 500 Hz 采集; 49 参数 CMA-ES 黑盒优化, 12 组反射惯量/粘滞阻尼/库仑摩擦 + 编码器零偏 + 全局延迟).

### 2.1 逐关节参数

| 关节 | armature (kg·m²) | viscous_damping (Nm·s/rad) | frictionloss (Nm) |
| --- | ---: | ---: | ---: |
| FR_abad | 0.009363 | 0.058265 | 0.130077 |
| FR_hip | 0.007900 | 0.067475 | 0.024355 |
| FR_knee | 0.008936 | 0.071567 | 0.035641 |
| FL_abad | 0.010339 | 0.000217 | 0.152203 |
| FL_hip | 0.008842 | 0.059666 | 0.025473 |
| FL_knee | 0.009094 | 0.081836 | 0.028084 |
| RR_abad | 0.009105 | 0.031971 | 0.139382 |
| RR_hip | 0.008618 | 0.053219 | 0.034015 |
| RR_knee | 0.008439 | 0.067395 | 0.036080 |
| RL_abad | 0.012083 | 0.026566 | 0.111490 |
| RL_hip | 0.009777 | 0.039599 | 0.052491 |
| RL_knee | 0.008576 | 0.066953 | 0.030544 |

每个关节单独配置 `BuiltinPositionActuatorCfg`, 板载 PD 增益保持不变: `stiffness=20.0`, `damping=0.5`, `effort_limit=12.0`.

### 2.2 延迟映射与零偏

- **延迟**: PACE 在 500 Hz 下辨识出 4.47 步 ≈ 8.94 ms; 本任务物理步长为 5 ms, 取最近整数 `delay = 2` 个物理步 = 10 ms (`delay_min_lag = delay_max_lag = 2`).
- **编码器零偏**: **不注入** (`bias = 0`). PACE 拟合的 bias 在 12 个关节中有 8 个贴到 ±0.2 rad 边界, 属于公式中的不可辨识方向 (同时平移驱动器平衡点、评分与初始状态), 并非真实零位误差, 注入会破坏训练.
- 与出厂 URDF 默认值相比: 默认阻尼 0.01 (辨识 0.03–0.08), 默认摩擦 0.1 (hip/knee 0.02–0.05, abad 0.11–0.15), 且 URDF 未建模反射惯量 (实测 0.0079–0.0121 kg·m²).

---

## 3. 观测 / 动作 / 奖励 / 命令

### 3.1 Observations

观测组分为 `actor` (带噪声, `enable_corruption=True`) 与 `critic` (无噪声, 含特权信息), 均为单帧拼接.

**Actor 观测项**

| 观测项 | 物理含义 | 噪声 / 处理 |
| --- | --- | --- |
| `base_ang_vel` | IMU 角速度 (机体系) | 均匀噪声 ±0.2 |
| `projected_gravity` | 机体系重力投影 | 均匀噪声 ±0.05 |
| `command` | 速度命令 `[vx, vy, ωz]` | — |
| `phase` | 步态相位 (周期 0.6 s, 由 command 驱动) | — |
| `joint_pos` | 关节相对位置 `q - q0` | 均匀噪声 ±0.01 |
| `joint_vel` | 关节相对速度 | 均匀噪声 ±1.5 |
| `actions` | 上一步动作 | — |
| `height_scan` | 地形扫描高度 (Rough 专用; Flat 删除) | 均匀噪声 ±0.1, `scale = 1/5` |

**Critic 额外观测项**: `base_lin_vel` (IMU 线速度, 噪声 ±0.5)、`foot_height`、`foot_air_time`、`foot_contact`、`foot_contact_forces`.

### 3.2 Actions

`JointPositionAction`: 控制 12 个关节, `scale = 0.25`, `use_default_offset = True`, 即:

$$
q_i^{target} = q_{0, i} + 0.25\, a_i
$$

由 `set_joint_position_target` 下发给低层 PD 控制器.

### 3.3 Rewards

下表为 `env_cfgs.py` 最终生效权重 (Rough 与 Flat 共用; Flat 删除了 `height_scan` 观测, 不改变奖励表).

| 奖励项 | 权重 | 说明 |
| --- | ---: | --- |
| `track_linear_velocity` | `+3.0` | 跟踪 xy 线速度, `std = sqrt(0.25) = 0.5` |
| `track_angular_velocity` | `+2.0` | 跟踪偏航角速度, `std = sqrt(0.5) ≈ 0.707` |
| `body_orientation_l2` | `-1.0` | 机体非水平姿态惩罚 (作用 body) |
| `pose` | `+1.0` | 姿态约束 (可变 std: 站立 abad/hip/knee = 0.05/0.1/0.15; 行走与奔跑 = 0.15/0.35/0.5) |
| `body_ang_vel` | `-0.05` | 机体角速度惩罚 (作用 body) |
| `angular_momentum` | `-0.025` | 角动量惩罚 |
| `is_terminated` | `-200.0` | 摔倒/非法终止惩罚 |
| `joint_acc_l2` | `-2.5e-7` | 关节加速度平方惩罚 |
| `joint_pos_limits` | `-10.0` | 关节软限位惩罚 |
| `action_rate_l2` | `-0.05` | 动作变化率惩罚 |
| `foot_gait` | `+0.5` | 步态相位一致性 (周期 0.6 s, offset `[0, 0.5, 0.5, 0]`, threshold 0.56) |
| `foot_clearance` | `-1.0` | 抬脚高度偏差 (target 0.10 m) |
| `foot_slip` | `-0.25` | 触地滑移惩罚 |
| `soft_landing` | `-1e-3` | 落地冲击惩罚 |
| `stand_still` | `-1.0` | 零指令时静止约束 |

### 3.4 Commands 与课程学习

- 命令 `twist` 每 3–8 s 重采样; 5% 环境置为站立; 启用 heading command (`stiffness = 0.5`).
- 最终范围: `lin_vel_x ∈ [-1, 2] m/s`, `lin_vel_y ∈ [-1, 1] m/s`, `ang_vel_z ∈ [-1, 1] rad/s`.
- 命令课程 (`command_vel`): 前 5000 迭代 (120000 步) 使用 `lin_vel_x ∈ [-0.5, 1.0]`, `lin_vel_y ∈ [-0.5, 0.5]`; 第 5000 迭代后放开到最终范围. 这也解释了 Rough 两条曲线在 5000 迭代后跟踪指标出现台阶式下降.

### 3.5 Terrain

- Rough 使用地形生成器: 10×20 个 8 m×8 m 地形块, 难度范围 `[0, 1]`, 初始最大地形等级 5. 子地形占比: flat 20%, 正/倒金字塔台阶各 20% (台阶高 0–0.1 m, 宽 0.3 m), 正/倒坡各 10%, random rough 10% (噪声 0.02–0.1), wave terrain 10% (幅值 0–0.2, 4 波).
- 启用 `terrain_levels_vel` 课程: 根据移动距离升级/降级地形难度.

---

## 4. Sim2Real

### 4.1 域随机化与扰动

- **根状态重置**: `x, y ∈ [-0.5, 0.5] m`, `yaw ∈ [-π, π]`; 关节位置/速度偏移为 0.
- **周期性推搡 (`push_robot`)**: 每 5–6 s 注入一次根速度增量: `vx, vy ∈ [-0.5, 0.5]`, `vz ∈ [-0.4, 0.4]`, `roll/pitch ∈ [-0.52, 0.52]`, `yaw ∈ [-0.78, 0.78]`.
- **足端摩擦 (`foot_friction`)**: startup 时全部足端 geom 共享随机摩擦系数 `U(0.3, 1.6)`.
- **编码器零偏 (`encoder_bias`)**: startup 时关节零偏 `U(-0.015, 0.015) rad`.
- **质心偏移 (`base_com`)**: startup 时 body 质心三轴偏移 `U(-0.05, 0.05) m`.
- **观测噪声**: 见 3.1, 仅作用于 actor.
- **执行器参数**: 不再使用 URDF 默认标称值, 替换为 PACE 真机辨识的 armature/damping/friction + 10 ms 延迟.

### 4.2 地形感知

Rough 任务使用 `terrain_scan` 射线传感器生成高程扫描 (1.2 m × 1.4 m, 分辨率 0.1 m, 最大距离 5 m), 传感器挂在 body 前方 site (body x = 0.975 m), 覆盖 body x 0.375–1.575 m、y ±0.7 m 的地面区域, 与 D430 深度相机 0.39–1.56 m 的地面可视区对齐; 真机部署接入 `elevation_mapping_cupy` 获取高程图.

### 4.3 执行器友好正则

通过 `action_rate_l2`、`joint_acc_l2`、角动量与 soft landing 惩罚抑制高频抖动、过大力矩和硬着陆, 降低真机电机饱和与热负载风险.

---

## 5. 训练实验与结果

四条训练日志均在 `logs/rsl_rl/cyberdog2_velocity/` 下:

| 运行 | 地形 | 执行器参数 | envs | 迭代 | 时长 | mean_reward | track_lin (归一化) | track_ang (归一化) | error_vel_xy (m/s) | error_vel_yaw (rad/s) | terrain_level | episode_len | fell_over |
| --- | --- | --- | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `2026-09-05_12-38-58` | Flat | URDF 默认 | 4096 | 1297 | ~16 min | 54.34 | 0.814 (0.814) | 0.920 (0.920) | 0.491 | 0.365 | — | 999.8 | 0.001 |
| `2026-12-15_18-23-39` | Flat | PACE | 8192 | 2000 | ~56 min | 107.27 | 2.759 (0.920) | 1.841 (0.921) | 0.260 | 0.315 | — | 999.9 | 0.003 |
| `2026-10-16_15-39-06` | Rough | URDF 默认 | 4096 | 10000 | ~3h57m | 49.00 | 1.355 (0.452) | 1.448 (0.724) | 1.607 | 0.725 | 3.28 | 958.5 | 0.330 |
| `2026-12-15_23-57-57` | Rough | PACE | 4096 | 10000 | ~3h52m | 49.75 | 1.360 (0.453) | 1.451 (0.726) | 1.612 | 0.673 | 3.49 | 961.4 | 0.311 |

说明:

- 表中指标均为训练日志最后 100 次迭代的平均值; `track_*` 括号内为除以奖励权重后的归一化值; `episode_len` 上限 1000 步 (20 s); `fell_over` 为 rsl_rl 日志中的摔倒终止指标, 越低越好.
- **Flat 对照配置不完全一致**: 12-15 PACE run 同时把 `track_linear_velocity`/`track_angular_velocity` 权重从 1/1 提高到 3/2, 并将并行环境从 4096 增加到 8192, 因此原始 `mean_reward` 不可直接比较, 应看归一化跟踪值与误差.
- **Rough 对照严格**: 10-16 与 12-15 两次 run 除执行器参数 (armature/damping/friction/2 步延迟) 外, 其余配置完全一致 (4096 envs, 10000 iter, 奖励权重, 命令课程, 地形生成器全部相同).

### 5.1 结果分析

- **Flat**: 回填 PACE 参数并采用新训练配置后, 线速度跟踪误差由 0.491 降至 0.260 m/s (约 -47%), 偏航速度误差由 0.365 降至 0.315 rad/s (约 -14%), 归一化线速度跟踪奖励由 0.814 提升到 0.920; 平均回合长度保持 1000 步 (无摔倒), 2000 迭代收敛.
- **Rough (受控对照)**: 相同 4096 环境、10000 迭代下, 地形课程最终等级由 3.28 提升至 3.49 (+6.3%), 偏航速度误差由 0.725 降至 0.673 rad/s (-7.2%), 倒下终止指标 0.330→0.311; 水平速度误差与归一化跟踪奖励基本持平 (1.607 vs 1.612, 0.452 vs 0.453). 说明 PACE 参数在粗糙地形上主要改善偏航/高频跟踪与地形课程推进, 对 xy 速度误差影响有限.
- **训练过程**: 两条 Rough 曲线在 5000 迭代 (120000 步) 后命令范围从 `[-0.5,1.0]/[-0.5,0.5]` 扩展到 `[-1,2]/[-1,1]`, 导致 reward 与跟踪误差出现明显台阶; 后续 5000 迭代在新的更宽命令分布下继续训练并稳定.
- **ONNX 导出**: Flat / Rough 均导出 `policy.onnx` (Rough 最新目录另有 `exported/`), 用于 Gazebo 与真机部署.

### 5.2 下一步

- 将 PACE 参数训练得到的 Flat/Rough 策略重新部署到 CyberDog2 真机, 对比回填前后真机跟踪误差与稳定性.
- 用不同幅度的 chirp 数据交叉验证 PACE 参数, 避免只对单条激励轨迹过拟合; 高频段 (4–5 Hz) 残差可通过拆分静/动摩擦或增加执行器高频动态进一步压缩.
