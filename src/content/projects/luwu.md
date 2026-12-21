# 陆吾 — CyberDog2 四足速度跟踪与真机部署 (Mjlab/MuJoCo + NX)

## 项目进展

已完成 CyberDog2 在 Mjlab/MuJoCo 上的速度跟踪任务构建与训练 (平地/粗糙地形, PACE 参数辨识前后对照), 并将 PACE 真机参数辨识结果回填训练环境; 在真机 NX 主板完成高程图部署与实时采集实验; 基于 NX Docker + C++/ONNX Runtime 推理与 m813 固件新增 mode 84 完成 rough 策略的真机闭环部署与实验: 可完成站起保持、低速对角小跑和安全趴下, 简单场景可运行, 但面对两级窄箱等复杂障碍时后腿无法跨上 (详见第 5 节).

<video controls src="../public/projects/luwu/cyberdog2-flat.mp4" title="Title"></video>

### 训练结果

#### Flat 和 Rough 地形

<video width="1080" controls src="../public/projects/luwu/cyberdog2-flat-mjlab.mp4"></video>

<video width="1080" controls src="../public/projects/luwu/cyberdog2-rough-mjlab.mp4"></video>

### 真机部署

#### Flat (Gazebo / 真机)

<video width="1080" controls src="../public/projects/luwu/cyberdog2-gazebo.mp4"></video>

<video controls src="../public/projects/luwu/cyberdog2-flat.mp4" title="Title"></video>

#### Rough (Gazebo)

<video width="1080" controls src="../public/projects/luwu/cyberdog2-gazebo-rough.mp4"></video>

---

## 1. 任务与训练配置

任务注册在 Mjlab 中, 对应 `Zouyu-Cyberdog2-Flat` 与 `Zouyu-Cyberdog2-Rough` 两个 task id.

运行编号约定: **F1** = Flat 无 PACE, **F2** = Flat 有 PACE, **R1** = Rough 无 PACE, **R2** = Rough 有 PACE. 对应原始日志目录: F1=`2026-09-05_12-38-58`, F2=`2026-12-15_18-23-39`, R1=`2026-10-16_15-39-06`, R2=`2026-12-15_23-57-57`.

| 项目 | 配置 |
| --- | --- |
| 机器人 | Xiaomi CyberDog2, 12 DOF (4×abad/hip/knee), 位置控制 |
| 物理引擎 | MuJoCo, `timestep = 0.005 s`, `decimation = 4` (策略频率 50 Hz) |
| Episode | 20 s = 1000 个策略步 |
| 策略/价值网络 | MLP 512-256-128, ELU, 观测归一化 (obs normalization), 高斯分布 |
| PPO | `num_steps_per_env=24`, 5 epochs, 4 mini-batches, `clip_param=0.2`, `gamma=0.99`, `lam=0.95`, `entropy_coef=0.01`, 自适应学习率 (`desired_kl=0.01`, 初始 1e-3) |
| Actor 观测 | Rough: 242 维 (含 195 格 `height_scan`); Flat: 47 维 (无 `height_scan`) |
| 动作 | 12 关节位置目标: `q_target = q_default + 0.25 * action` |
| 部署导出 | `policy.onnx` (Flat / Rough 各一份), Rough 最终部署模型为 R2 的 `exported/policy.onnx` |

**四组训练配置矩阵** (PACE 辨识前 / 后 × Rough / Flat):

| 运行 | 地形 | 执行器参数 | 并行环境 | 训练迭代 | 备注 |
| --- | --- | --- | ---: | ---: | --- |
| **R1** | Rough | URDF 默认标称参数 | 4096 | 10000 | PACE 前基线 (armature 0.01/0.02, 无摩擦阻尼建模, 延迟 0) |
| **R2** | Rough | PACE 辨识参数 | 4096 | 10000 | PACE 后, 与上一行严格受控对照 (仅执行器参数不同); **最终部署模型** |
| **F1** | Flat | URDF 默认标称参数 | 4096 | 1297 | PACE 前基线, `track_lin/track_ang` 权重 1/1 |
| **F2** | Flat | PACE 辨识参数 | 8192 | 2000 | PACE 后, 权重调整为 3/2 且并行环境 8192 (非严格受控对照) |

平地任务在粗糙任务基础上覆盖: 地形改为 `plane`, 移除 `terrain_scan` 传感器与 actor/critic 的 `height_scan` 观测项, 并关闭地形课程. 详细观测/动作/奖励/命令/地形定义见附录 7.1.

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

## 3. 训练实验与结果

四条训练日志均在 `logs/rsl_rl/cyberdog2_velocity/` 下:

| 运行 | 地形 | 执行器参数 | envs | 迭代 | 时长 | mean_reward | track_lin (归一化) | track_ang (归一化) | error_vel_xy (m/s) | error_vel_yaw (rad/s) | terrain_level | episode_len | fell_over |
| --- | --- | --- | ---: | ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **F1** | Flat | URDF 默认 | 4096 | 1297 | ~16 min | 54.34 | 0.814 (0.814) | 0.920 (0.920) | 0.491 | 0.365 | — | 999.8 | 0.001 |
| **F2** | Flat | PACE | 8192 | 2000 | ~56 min | 107.27 | 2.759 (0.920) | 1.841 (0.921) | 0.260 | 0.315 | — | 999.9 | 0.003 |
| **R1** | Rough | URDF 默认 | 4096 | 10000 | ~3h57m | 49.00 | 1.355 (0.452) | 1.448 (0.724) | 1.607 | 0.725 | 3.28 | 958.5 | 0.330 |
| **R2** | Rough | PACE | 4096 | 10000 | ~3h52m | 49.75 | 1.360 (0.453) | 1.451 (0.726) | 1.612 | 0.673 | 3.49 | 961.4 | 0.311 |

说明:

- 表中指标均为训练日志最后 100 次迭代的平均值; `track_*` 括号内为除以奖励权重后的归一化值; `episode_len` 上限 1000 步 (20 s); `fell_over` 为 rsl_rl 日志中的摔倒终止指标, 越低越好.
- **Flat 对照配置不完全一致**: F2 同时把 `track_linear_velocity`/`track_angular_velocity` 权重从 1/1 提高到 3/2, 并将并行环境从 4096 增加到 8192, 因此原始 `mean_reward` 不可直接比较, 应看归一化跟踪值与误差.
- **Rough 对照严格**: R1 与 R2 除执行器参数 (armature/damping/friction/2 步延迟) 外, 其余配置完全一致 (4096 envs, 10000 iter, 奖励权重, 命令课程, 地形生成器全部相同).

### 3.1 结果分析

- **Flat**: 回填 PACE 参数并采用新训练配置后, 线速度跟踪误差由 0.491 降至 0.260 m/s (约 -47%), 偏航速度误差由 0.365 降至 0.315 rad/s (约 -14%), 归一化线速度跟踪奖励由 0.814 提升到 0.920; 平均回合长度保持 1000 步 (无摔倒), 2000 迭代收敛.
- **Rough (受控对照)**: 相同 4096 环境、10000 迭代下, 地形课程最终等级由 3.28 提升至 3.49 (+6.3%), 偏航速度误差由 0.725 降至 0.673 rad/s (-7.2%), 倒下终止指标 0.330→0.311; 水平速度误差与归一化跟踪奖励基本持平 (1.607 vs 1.612, 0.452 vs 0.453). 说明 PACE 参数在粗糙地形上主要改善偏航/高频跟踪与地形课程推进, 对 xy 速度误差影响有限.
- **训练过程**: 两条 Rough 曲线在 5000 迭代 (120000 步) 后命令范围从 `[-0.5,1.0]/[-0.5,0.5]` 扩展到 `[-1,2]/[-1,1]`, 导致 reward 与跟踪误差出现明显台阶; 后续 5000 迭代在新的更宽命令分布下继续训练并稳定.
- **ONNX 导出**: Flat / Rough 均导出 `policy.onnx` (Rough 最新目录另有 `exported/`), 用于 Gazebo 与真机部署.

### 3.2 下一步

- 将 PACE 参数训练得到的 Flat/Rough 策略重新部署到 CyberDog2 真机, 对比回填前后真机跟踪误差与稳定性.
- 用不同幅度的 chirp 数据交叉验证 PACE 参数, 避免只对单条激励轨迹过拟合; 高频段 (4–5 Hz) 残差可通过拆分静/动摩擦或增加执行器高频动态进一步压缩.

---

## 4. 真机高程图部署与实验 (CyberDog2 NX, 2026.12)

在小米 CyberDog2 的 NX 主板 (Jetson Xavier NX, aarch64, CUDA 10.2) 上完成了三组真机高程图实验: (1) 部署 elevation_mapping_cupy (EMC) 实时构建高程图并与真实深度/双目影像对照; (2) 自研 `nx_height_scan_node` 与 EMC 在同一 195 格网格上对比; (3) 实测深度图生成频率是否达到 50 Hz. 所有操作均在 ARM64 Docker 容器内完成, 不在 NX 宿主根文件系统写入文件, 不修改真机已有服务与进程.

### 4.1 实验一: elevation_mapping_cupy 真机部署

**部署环境**

| 项目 | 配置 |
| --- | --- |
| 平台 | Jetson Xavier NX, aarch64, CUDA 10.2 (`cupy-cuda102 12.3.0`, CUDA runtime/driver 10020) |
| 容器镜像 | ARM64 Ubuntu 20.04 + ROS 2 Galactic + EMC `emc-ros2` v2.2.0, 镜像 `emc-nx:latest` 1.39 GB; NX `/SDCARD` 剩余约 24 GB |
| 运行方式 | `--net=host`, 只读挂载 CUDA/`/etc/mi/cyclonedds.xml`/GPU 设备; 无 restart policy, 按精确名称管理容器 |
| 相机 | 机载 RealSense D430i: 深度 `16UC1` 640×480 (约 13–15 Hz), 双目 `infra1/2` `mono8` 640×480 (约 15 Hz); 无 RGB 彩色流 |
| 相机内参 | fx=fy=390.43, cx=321.41, cy=235.88, D=0 |
| 深度→点云 | `deproject_node.py`: 16UC1 毫米转 FLOAT32 PointCloud2 `/emc/depth_points`, 实时读取 `camera_info`, stride=2 (约 6.5 万点/帧), 剔除零深度, `min-depth 0.2 m`, `max-depth 1.8 m` 外点门限 |
| TF 链路 | `tf_fix_node.py` 以 RELIABLE 订阅 `/odom_out` (避开 RELIABLE→BEST_EFFORT 不投递的 QoS 坑), 50 Hz 发布 `odom → base_link`; 相机链 `camera_link → camera_depth_optical_frame` 由 RealSense 静态 TF 提供 |
| EMC 配置 | `map_frame=odom`, `resolution=0.05 m`, 地图 10 m×10 m (200×200), `max_ray_length=3.0`, `max_height_range=2.5`, 发布频率 5 Hz; 层: `elevation/min_filter/smooth/inpaint/variance`; 插件顺序 `min_filter` (dilation 3, iter 3) → `smooth_filter` → `inpainting` (telea, `max_hole_area=25`) |
| 站立控制 | 容器内 `stand_hold.py` 通过 LCM (`udpm://239.255.76.67:7671`) 以 50 Hz 发送 mode 12 保持站立; 结束时按 mode 12 → mode 7 (2 s) → mode 0 (6 s) 安全趴下; 单写者 pidfile, 超时 0.5 s 无命令会软趴 |

**部署中解决的关键问题**

- **ARM64 Docker 镜像**: ROS 2 Galactic arm64 deb 仅能从 `packages.ros.org` 获取 (下载慢), 将 `ros-galactic-tf2-py` / `ros-galactic-tf2-ros-py` 两个本地 `.deb` 放到独立层安装, 避免 apt 缓存失效; 固定 `numpy==1.23.5`、`fastrlock==0.8`、`cupy-cuda102==12.3.0` 等版本以兼容 focal Python 3.8 + CuPy 12.
- **CuPy 缺失函数**: `cupyx.scipy.ndimage.distance_transform_edt` 在 cupy-cuda102 12.3 不存在, 修改 `custom_kernels.py` 仅在 `dilation_size > 8` 时报错, 本配置 (dilation=3) 走直接 kernel.
- **cv_bridge ABI 冲突**: 纯 pointcloud 链路不需要 `cv_bridge`, 改为 try/except 懒导入.
- **OpenCV / libgomp TLS 错误**: 设置 `LD_PRELOAD=/lib/aarch64-linux-gnu/libgomp.so.1` 解决 `cannot allocate memory in static TLS block`.
- **深度离群点**: RealSense 帧中偶发 2.5–7 m 稀疏离群深度点会在 EMC 中形成远处“高墙”和负高度鬼影; 将 `max-depth` 从 5.0 收紧到 1.8 m (场景正常距离 99 分位约 1.37 m) 后高程图干净、无负值/远距离鬼影.
- **GridMap 解码方向**: `Float32MultiArray` 列主序存储, 正确解码 `reshape((rows, cols), order='F')`; row 0 对应 +X 前方, col 0 对应 +Y 左侧.

**实验结果 (2026-12-18 最终采集)**

- 真机站立状态下, 相机原图 (深度 + infra1/2) 与实时高程图采集成功; 高程图 200×200@0.05 m, 5 Hz 发布.
- 最终场景有效栅格 **297** 个 (全部位于前方 x≈0.46–1.53 m, y≈-0.35–1.05 m), 高度范围 **0.024–0.617 m**; 地面格 (z<0.1 m, 84 个) 中位高度 **0.043 m**; 高于地面 0.15 m 的障碍格 **104** 个, 包围盒 x `[0.875, 1.525] m`、y `[-0.225, 1.025] m`, 最大高出地面 **0.437 m**; 与真实深度/双目原图中的箱子、书本、置物架位置对应.
- 第一次干净采集同样验证: 396 个有效栅格, 前方纸箱区域 144 个高格 (`x=[0.725, 1.575] m`, `y=[-0.275, 1.025] m`, 最大高出地面 0.565 m).
- 可视化: `elevation_zoom.png` 为 10 m 全图中裁剪的机器人前方区域, 显示箱体/书本高程; `elevation_vis.png` 为 10 m 全图 (灰色为未观测区域); 与 `camera_raw_depth_preview.png`、`camera_raw_infra1.png` 对照物体位置一致.
- 局限: 站立时 `leg_odom_publisher` 的 yaw 会缓慢漂移 (本次约 -2° → +18°), 地图固定在 odom 系会随漂移偏转; 长时间站立不可靠 (曾观察到约 170 s 自行下降), 采集需在站起后 1–2 分钟内完成.

![EMC 高程图 (前方裁剪)](../public/projects/luwu/heightmap_emc_zoom.png)

![EMC 高程图 (10 m 全图)](../public/projects/luwu/heightmap_emc_vis.png)

![真实深度图 (伪彩预览)](../public/projects/luwu/heightmap_depth_preview.png)

![真实双目 infra1 原图](../public/projects/luwu/heightmap_infra1.png)

### 4.2 实验二: nx_height_scan_node 与 EMC 对比

自研 `nx_height_scan_node.py` 为 locomotion 策略生成与训练 Mjlab 配置严格对齐的 195 格高度扫描:

- 网格 `GridPatternCfg(size=(1.2, 1.4), resolution=0.1)` → 13×15 = **195 格**; body 系 x `0.375–1.575 m`, y `±0.7 m`, `ray_alignment="yaw"` (仅随机体 yaw 对齐, 不依赖 odom x/y/yaw).
- 语义 `clearance = base_z - hit_z` (正值=表面在机身下方, 负值=障碍高于机身), 观测缩放 `1/5.0`, miss 约定 5.0 m (归一化 1.0); 实测相机安装俯角 **12.39°**, `base_link->camera` 偏移 `(0.26932, 0, 0.11543)`.
- 每帧新深度到达后重建 195 格, 默认 `--rate 30` 发布; `max_scan_age=0.4 s` 需小于控制器 `fsm_state_rl_velocity.cpp` 对 `height_scan` 的 0.5 s 丢失超时.

**与 EMC 在相同 13×15 网格上的定量对比** (单帧深度 vs EMC 多帧累积地图):

| 指标 | 数值 |
| --- | ---: |
| 观测覆盖 | EMC 102/195 格, nx 87/195 格, 重叠 83 格 (EMC-only 19, nx-only 4) |
| 重叠格高度偏差 (EMC − nx) | 中位 +0.0162 m, 平均 +0.0015 m |
| MAE / RMSE / p95 绝对偏差 | 0.0588 m / 0.102 m / 0.194 m |
| 高度相关系数 | **0.858** |
| 高度范围 | nx 0.013–0.721 m, EMC 0.025–0.591 m |

- 两者在物体/地面高度上总体一致; 系统性 +1.6 cm 偏差主要来自 EMC 使用 URDF 10.89° 安装角而 nx 使用实测 12.39°、以及地面基准差异; EMC 多帧累积 + min/smooth/inpaint 后更平滑且覆盖多 15 格, nx 为单帧原始深度格内均值, 对单帧细节更直接、极值更大.
- **部署用 195 格 height_scan 生成**: 对最终深度帧按真机 `nx_height_scan_node` 同一几何生成 `clearance` 数据: 观测 87/195 格, 原始 clearance `-0.486 .. +0.222 m` (38 格为高于机身的负值); 未观测格用地面簇中位数先验 (`0.0208 m` 地面 → clearance 先验 `0.2142 m`) 填充, 并将负 clearance clamp 到 0 (rough 策略对负值会折叠腿部, clamp 38 格), 最终部署 clearance `0.000–0.222 m`, 归一化观测 `0.0000–0.0443`, 可直接作为 Mjlab rough 策略 `height_scan` 观测 (`obs[47:242]`).

![nx_height_scan_node 与 EMC 对比 (相对地面高度)](../public/projects/luwu/heightmap_nx_vs_emc.png)

![部署用 195 格 height_scan (原始与 clamp+先验填充)](../public/projects/luwu/heightmap_deploy.png)

### 4.3 实验三: 深度图生成频率与 50 Hz 可行性

2026-12-18 重启后在空闲负载下统计 30.008 s 话题到达率:

| 话题 | 消息数 | 平均频率 | 间隔中位数 | p95 间隔 | 最大间隔 |
| --- | ---: | ---: | ---: | ---: | ---: |
| `camera/depth/image_rect_raw` | 399 | **13.30 Hz** | 66.85 ms (~15 Hz) | 195.18 ms | 330.43 ms |
| `camera/depth/camera_info` | 450 | 15.00 Hz | 66.55 ms | 74.40 ms | 86.27 ms |
| `camera/infra1/image_rect_raw` | 448 | 14.93 Hz | 66.68 ms | 73.63 ms | 197.72 ms |
| `camera/infra2/image_rect_raw` | 450 | 15.00 Hz | 66.67 ms | 73.17 ms | 84.05 ms |
| `<ns>/odom_out` | 1437 | 47.89 Hz | 20.60 ms | 23.45 ms | 47.18 ms |

- 相机 profile 名义配置为 `640×480@30`, 但深度流实测平均仅 **13.3 Hz** (中位节拍约 15 Hz, 存在 195–330 ms 掉帧/抖动), 显然未达到 50 Hz.
- EMC 高程图固定 5 Hz; 轻量 `nx_height_scan_node` 可通过 `--rate 50` 对最近一次 195 格 scan 做零阶保持重发, 使控制回路 50 Hz 拿到最新观测, 但**新测量信息率仍约 13.3 Hz**.
- 风险与建议: 13.3 Hz 对应约 75 ms 更新周期, 0.3 m/s 时帧间位移约 2.3 cm (< 半个 0.1 m 格), 1 m/s 时约 7.5 cm 接近一格; 观测最大间隔 330 ms 距 `max_scan_age=0.4 s` 仅余约 70 ms, 距控制器 0.5 s 超时也较紧; locomotion 时不要同时跑 EMC/CuPy 等重负载, 保持 `--max-scan-age` 在 0.35–0.45 s, 重发旧 scan 时结合时间戳/机身姿态做重投影或限速测试, 不要对高度做线性插值; 若必须提高新深度帧率, 需调整相机启动配置 (关闭不用的 infra 流/交替结构光/降低分辨率提高帧率 profile), 或者接受 "13–15 Hz 测量 + 50 Hz 重发".

---

---

## 5. 真机部署设计与实验 (Rough 策略, 2026.12)

### 5.1 部署架构与约束

将 Mjlab `Zouyu-Cyberdog2-Rough` 最终模型 (R2 的 `exported/policy.onnx`, SHA256 `fb7bfc0c...6866`, 输入 `obs [1,242]`, 输出 `actions [1,12]`, opset 18, 观测归一化已折叠进 ONNX 图内) 部署到 CyberDog2 真机:

- **NX 主板**: Docker 容器 `locomotion-nx` (基于 `emc-nx:latest`, Ubuntu 20.04 + ROS 2 Galactic); C++17 程序 `locomotion_nx` 完成深度订阅、高程图投影、242 维观测构造、ONNX Runtime (aarch64 1.22.0) 推理与 LCM 通信; 不写 NX 宿主文件、不修改宿主服务.
- **m813 运控板**: 在原固件 (`cyberdog_locomotion` 2026-10-28 基线) 上**新增模式 84 (`kRlVelocityNx`)**, 接收 NX 推理出的 12 关节目标并由 500 Hz 固件控制环执行; **不使用 mode 15 (`kMotorCtrl`)**, 不改动 0/7/12/11/80/81/82/83 原有模式语义.
- **安全**: mode 84 继承固件 FSM、SafetyChecker、关节限位与通信超时保护; `nx_joint_cmd` 0.2 s 断流或进入 0.3 s 无首包立即切 `kPureDamper(7)`; `robot_control_cmd` 全局 0.5 s 超时仍有效; 原固件已双备份 (m813 `/mnt/UDISK/robot-software.bak20261219` 与本机 tar.gz), 支持一键回滚.

```mermaid
flowchart LR
  subgraph NX["NX Jetson Xavier NX: Docker locomotion-nx (C++17 + ROS2 Galactic)"]
    Depth["DepthRosNode<br/>depth/image_rect_raw + camera_info"] --> HS["HeightScanProcessor<br/>195 格 height_scan"]
    HS --> OB["ObservationBuilder<br/>242 维 obs"]
    IO["RobotIo LCM udpm"] --> OB
    OB --> ONNX["OnnxPolicy<br/>ONNX Runtime C++ aarch64 1.22.0"]
    ONNX --> APP["LocomotionApp 50 Hz 状态机"]
    APP --> IO
  end
  subgraph M813["m813 运控板: cyberdog_locomotion + mode 84 kRlVelocityNx"]
    FSM["ControlFsm to FsmStateRlVelocityNx 84"] --> LEG["LegController PD kp=20 kd=0.5 500 Hz"]
    LEG --> SAFE["SafetyChecker / 关节限位 / 看门狗"]
  end
  IO -- "robot_control_cmd 7671 mode 12/84/7/0" --> FSM
  IO -- "nx_joint_cmd 7676 q_des 12 @50Hz" --> FSM
  FSM -- "state_estimator 7669 + leg_control_data 7667" --> IO
```

### 5.2 接口契约

**观测布局 (242 维, 严格按训练 `env.yaml` 顺序)**

| 切片 | 名称 | 维度 | 来源 / 处理 |
| --- | --- | ---: | --- |
| 0:3 | `base_ang_vel` | 3 | LCM `state_estimator.omegaBody` (机体系), rad/s |
| 3:6 | `projected_gravity` | 3 | `state_estimator.quat` 投影 $R^T[0,0,-1]^T$ |
| 6:9 | `command` | 3 | NX 速度指令 `[vx, vy, wz]` |
| 9:11 | `phase` | 2 | `sin/cos(2πt/0.6)`, `‖command‖<0.1` 时置 0; 进入 mode 84 清零 |
| 11:23 | `joint_pos_rel` | 12 | `leg_control_data.q` 转 mjlab 系后减默认角 |
| 23:35 | `joint_vel_rel` | 12 | `leg_control_data.qd` 转 mjlab 系 |
| 35:47 | `actions` | 12 | 上一帧策略原始输出 (未乘 0.25, mjlab 序) |
| 47:242 | `height_scan` | 195 | 深度图投影到 15×13 网格: `clip(clearance, 0, 5) / 5.0` |

**关节与动作映射**

- 关节顺序 `[FR, FL, RR, RL] × [abad, hip, knee]`; 固件控制器系 hip/knee 符号与 mjlab 相反: `q_mjlab = diag(1,-1,-1) · q_ctrl`, `qd_mjlab = diag(1,-1,-1) · qd_ctrl`.
- 默认关节角 (mjlab 系): FR `(-0.10, 0.80, -1.50)`, FL `(0.10, 0.80, -1.50)`, RR `(-0.10, 1.00, -1.50)`, RL `(0.10, 1.00, -1.50)`.
- 动作: `q_target_mjlab = q_default_mjlab + 0.25 · a`, 转回控制器系 `q_des_ctrl = diag(1,-1,-1) · q_target_mjlab`; 动作防守性限幅 `a ∈ [-5, 5]`, 固件按关节软限位 (±0.04 rad 余量) 再钳位; PD 固定 `kp=20, kd=0.5`, 控制 50 Hz.

**高程图契约 (与第 4 节/height_map 对齐)**

- 网格 15 行 (y) × 13 列 (x), 0.1 m; x=0.375–1.575 m, y=±0.7 m; 扁平索引 `k = j*13 + i`.
- 参考高度按训练 `terrain_scan` site (机身 x=0.975 m) 修正: `frame_z = base_z - 0.975·sin(pitch)`; `clearance = frame_z - height_z`; 观测 `obs = clip(clearance, 0, 5) / 5.0`.
- 未观测格用已观测地面簇 (`height_z < 0.05 m` 中位数; 样本不足取观测高度 p10; 无观测取 0) 计算地面先验填充; 负 clearance 截断为 0 (rough 策略对超出训练分布的高障碍会折叠腿部); 深度失效/过期 (>0.5 s) 回退平地先验并清零速度指令.

### 5.3 软件模块与状态机

NX 端模块:

- `DepthRosNode`: 订阅深度 `16UC1 640×480` 与 `camera_info` (BEST_EFFORT, 队列 5), 回调中更新高程图; 深度实际约 13–15 Hz.
- `HeightScanProcessor`: 按实测安装几何 (12.39° 下俯、偏移 `(0.26932, 0, 0.11543)`) 去投影、过滤 (`z∈[0.15,1.8] m`, self radius, gate_z) 并聚合到 195 格.
- `ObservationBuilder` / `OnnxPolicy` / `LocomotionApp` / `RobotIo`: 242 维观测构造、ONNX 推理 (Xavier NX CPU 约 0.3–1.4 ms/次)、50 Hz 主循环、LCM 收发包与 CSV 日志.
- 速度指令通过环回 UDP `127.0.0.1:7677` 发送 ASCII `"vx vy wz"`, >0.5 s 无新包自动清零.

m813 端新增 `FsmStateRlVelocityNx`: `OnEnter` 以当前实测关节角作为初始目标避免跳变; `Run()` 500 Hz 非阻塞 drain `nx_joint_cmd(7676)`, 固定 `kp=20, kd=0.5, qd_des=0, tau=0`, 关节软限位钳位; `nx_joint_cmd` 断流 >0.2 s 或进入后 0.3 s 无首包切 `kPureDamper(7)`; 仅允许从 mode 12 进入, 退出可到 0/7/12 等.

```mermaid
stateDiagram-v2
  [*] --> WaitSensor
  WaitSensor --> StandUp: state/leg 数据新鲜
  StandUp --> StandUp: 每 20ms 重发 mode 12 keepalive
  StandUp --> LieDown: 站起超时 20s 或状态丢失
  StandUp --> RunLoop: p.z 超 0.18 持续 0.5s 且姿态正常/深度新鲜
  RunLoop --> RunLoop: 50Hz obs → ONNX → nx_joint_cmd + mode84
  RunLoop --> RunLoop: depth 超 0.5s 平地先验且速度清零
  RunLoop --> LieDown: SIGTERM/duration/state或leg超0.25s/跌落 z 低于 0.12/倾角超 0.6rad/推理失败
  LieDown --> [*]: mode7 2s → mode0 3s
```

```mermaid
sequenceDiagram
  participant App as locomotion_nx
  participant M813 as m813 FSM mode 84
  participant Leg as LegController
  participant Cam as D430i ROS2
  Note over App: 等待状态与关节数据新鲜
  App->>M813: robot_control_cmd mode 12 50Hz keepalive
  M813->>Leg: RecoveryStand 站起
  loop 50Hz 控制闭环
    Cam-->>App: 深度帧到 195 格高程图
    M813-->>App: state_estimator 与 leg_control_data
    App->>App: 242 维观测经 ONNX 策略输出动作
    App->>M813: nx_joint_cmd 7676 q_des 50Hz
    App->>M813: robot_control_cmd 7671 mode 84 vel_des
    M813->>Leg: PD kp 20 kd 0.5 500Hz
  end
  Note over App,M813: 看门狗: nx_joint_cmd 超 0.2s 切 kPureDamper, robot_control_cmd 超 0.5s 切 PureDamper
  App->>M813: SIGTERM 或时长到 触发 mode7 2s 后 mode0 3s
  M813->>Leg: PureDamper 趴下
```

### 5.4 离线验证与真机测试结果

**离线一致性验证** (`tools/verify_offline.py`)

- C++ 高程扫描投影 vs height_map 最终 deploy 数据: `max_abs_diff = 3.7e-9` (87/195 观测格, 38 格负值截断, 地面先验 0.2142 m);
- 242 维观测构造 vs Python 参考: `max_abs_diff = 4.8e-7`;
- ONNX Runtime C++ 推理 vs Python: `max_abs_diff = 5.2e-7`;
- 4 种 LCM 消息编解码与 lcm-gen 逐字节一致; 固件交叉编译产物含 `FsmStateRlVelocityNx<float>` (35 处符号).

**NX observe 模式 (2026-12-19, 趴姿, 不发送控制指令)**

- 深度 13–15 Hz; `height_scan` 观测 122–129/195 格, 负 clearance 截断 43–47 格; LCM state/leg 各约 49 Hz; ONNX 推理 0.3–1.4 ms/次; 退出自动恢复相机 lifecycle.

**mode 84 真机闭环测试**

| 测试 | 结果 |
| --- | --- |
| 零速度站立保持 | `STAND_READY z=0.236` → 进入 mode 84 保持 3.82 s, z=0.224–0.236 m, roll/pitch 约 ±3°; SIGTERM 后 mode 7 (2 s) → mode 0 (3 s) 安全趴下, 相机恢复 |
| 低速前进 0.15 / 0.2 / 0.25 / 0.3 m/s | 四腿对角小跑、姿态稳定、未触发安全中止并安全趴下; 但净位移明显低于指令 (0.2 m/s 2 s 仅约 0.027 m, 支撑脚相对地面后滑约 0.09–0.18 m/s); 加入 `--yaw-hold` 后偏航保持有效 |
| IMU 姿态校正 | 重启后站立 IMU 存在静态 roll≈2.7°/pitch≈−5.6° 偏差 (随重启变化); v1 直接固定 roll/pitch 冻结动态姿态导致“颤抖、被拉住”; v2 改为机身系四元数偏置 `q_corr = q_raw * conj(q_raw_stand) * q_target_stand` 保留动态姿态; 0.25 m/s × 4 s 时 yaw 稳定 (Δ −3.3°), 由入口/出口高程图地标估计净前进约 0.3 m (平均约 0.08 m/s), 仍低于指令速度 |
| 高障碍/箱体测试 | 见 5.5 节; 复杂两级窄箱场景后腿无法跨上 |

### 5.5 复杂场景失败归因: 后腿无法跨越两级窄箱

场景: 真机前方放置两级窄障碍——第一级 7 cm 高 (A4 纸大小), 紧贴其后 10 cm 高 (加固). 现象: 前腿 (FL/FR) 能逐级爬到 10 cm 第二级箱面, 后腿 (RR/RL) 始终留在地面, 机器人前高后低卡在箱上或顶开箱体.

**结论: 两个因素同时成立并相互耦合**

1. **直接瓶颈 (主因 H1): 后腿实际抬升与关节跟踪能力不足**
   - 策略给出的后腿原始目标抬脚本就小于前腿: 箱体附近/后段后腿目标抬脚 p90 仅约 3.5–5.9 cm, 前腿可达 8.7–9.3 cm;
   - 即使 NX 侧额外注入膝抬脚偏置/观测掩蔽, 由实测关节角 FK 得到的后脚球心实际世界高度最大值仅 3.7–8.8 cm; 而跨上 7 cm / 10 cm 箱面分别需要脚球心高度 ≥8.9 cm / 11.9 cm (足端球半径 0.019 m);
   - 前腿爬到箱上后机身抬头 12°–18°, 后脚 (x≈−0.17 m) 仅姿态几何就额外降低约 4–5 cm, 后腿实际所需相对抬升达约 14 cm; 后腿膝跟踪误差 RMSE 0.22–0.65 rad (42%–74% 帧 >0.2 rad), 膝关节达到 2.49 rad 软件限位附近, PD (kp=20, kd=0.5) 下跟踪下沉; 前腿在相同 PD 下可抬 13–20 cm, 说明不是测量尺度问题.
2. **结构性原因 (H2): 单帧仅前向 `height_scan` 看不到腹下, 策略无记忆**
   - 195 格高程图覆盖 x∈[0.375,1.575] m, x<0.375 m 区域一格都没有 (0/195), 而后脚/后髋位于 x≈−0.20…−0.16 m; 箱体被前腿带到底盘下方后完全离开高度图;
   - 相机 (x=0.269 m, 最小深度 0.15 m, self radius 0.30 m) 前向视场物理上无法看到腹下/身后;
   - actor 输入 242 维为单帧 MLP (`history_length=1`, 无 RNN/历史高度图, 仅有 1 帧 last_action, actor 无脚接触/足端力), 箱体从前方视野消失后策略无记忆也无腹下地形输入, 后腿目标回落为平地小跑水平;
   - 实测: 接近箱体时前腿目标明显升高 (如 FR p90 5.6→9.0 cm), 后腿反而降低/不变 (RR 5.9→5.4 cm, RL 7.9→4.1 cm); 入口箱面格 30–36 个, 前腿上箱后出口扫描仅剩 1–7 个且都在 x≥0.57 m. 训练侧 `height_scan` 网格也是同一前向范围, 属于策略观测设计的固有盲区, 不是部署标定错误.
3. **耦合因果链**:
   `前向扫描看到箱体 → 前腿抬高并上箱 → 箱体进入腹下离开 height_scan (单帧无记忆) → 后腿目标回落为平地小跑 ~4–6 cm → 机身抬头额外吃掉 4–5 cm 后脚高度 + PD 跟踪/膝限位 → 后脚实际最高 <9 cm 撞箱面 → 顶箱/卡住`.

**已尝试的缓解**: `--swing-lift-rad` 摆相抬膝补偿、障碍附近 boost、观测掩蔽、`--yaw-hold`、IMU 四元数校正; 补偿过小无效, 补偿过大 (`0.35 rad`) 导致高度失稳触发安全中止 (`height_collapse`); 即使加大到 0.35 + 掩蔽, 后脚实际仍仅 7.2–7.7 cm 且 roll 一度 24°.

**下一步方向**:

- H1: 评估提高 PD 刚度 (kp 20→30, kd 0.5→0.6~0.8) 或 NX 侧基于 FK 的足端高度闭环补偿, 而非开环膝偏置; 保留高度安全阈值.
- H2: 重新训练时加入腹下/机身下方高度图、足端接触/踝高反馈、历史帧或记忆模块, 并加入窄障碍/遮挡课程; 不重训时只能使用更宽/更缓的台阶 (踏面 ≥0.3 m) 匹配训练分布.
- 操作侧: 当前策略与机械条件下, 两级 7+10 cm 窄箱超出可靠能力; 单级 ≤7 cm 且踏面 ≥0.3 m 的台阶/斜坡成功率明显更高.

---

## 6. 总结

- **训练与参数辨识**: 完成 CyberDog2 在 Mjlab 上的 Flat/Rough 速度跟踪训练与 PACE 真机参数辨识闭环; Rough 受控对照中 PACE 使地形课程 3.28→3.49、偏航速度误差 0.725→0.673 rad/s; Flat 回填 PACE 并更新配置后线速度误差 0.491→0.260 m/s.
- **真机高程图**: 在 NX 主板 Docker 部署 elevation_mapping_cupy 实时构建 0.05 m/5 Hz 高程图; 自研 `nx_height_scan_node` 195 格扫描与 EMC 高度相关系数 0.858; 实测深度流仅约 13.3 Hz (非 50 Hz), 提出 13–15 Hz 测量 + 50 Hz 重发方案.
- **真机部署**: 实现 NX Docker (C++/ONNX Runtime) + m813 固件 mode 84 的完整部署闭环, 离线一致性验证误差 <1e-6, 真机可站起保持、低速对角小跑、安全趴下; 期间定位并修复高度扫描 site 俯仰杠杆臂、IMU 重启后静态姿态偏差 (四元数偏置校正) 等问题.
- **当前局限**: 复杂两级窄箱场景后腿无法跨上, 归因于后腿实际抬升/跟踪能力不足 (后脚最高 3.7–8.8 cm < 8.9/11.9 cm 需求) 与单帧前向高度图腹下盲区/无记忆的耦合; 后续需执行层闭环或重训观测并加入历史/腹下地形.

---

## 7. 附录

### 7.1 训练 MDP 定义 (观测 / 动作 / 奖励 / 命令 / 地形)


#### 7.1.1 Observations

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

#### 7.1.2 Actions

`JointPositionAction`: 控制 12 个关节, `scale = 0.25`, `use_default_offset = True`, 即:

$$
q_i^{target} = q_{0, i} + 0.25\, a_i
$$

由 `set_joint_position_target` 下发给低层 PD 控制器.

#### 7.1.3 Rewards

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

#### 7.1.4 Commands 与课程学习

- 命令 `twist` 每 3–8 s 重采样; 5% 环境置为站立; 启用 heading command (`stiffness = 0.5`).
- 最终范围: `lin_vel_x ∈ [-1, 2] m/s`, `lin_vel_y ∈ [-1, 1] m/s`, `ang_vel_z ∈ [-1, 1] rad/s`.
- 命令课程 (`command_vel`): 前 5000 迭代 (120000 步) 使用 `lin_vel_x ∈ [-0.5, 1.0]`, `lin_vel_y ∈ [-0.5, 0.5]`; 第 5000 迭代后放开到最终范围. 这也解释了 Rough 两条曲线在 5000 迭代后跟踪指标出现台阶式下降.

#### 7.1.5 Terrain

- Rough 使用地形生成器: 10×20 个 8 m×8 m 地形块, 难度范围 `[0, 1]`, 初始最大地形等级 5. 子地形占比: flat 20%, 正/倒金字塔台阶各 20% (台阶高 0–0.1 m, 宽 0.3 m), 正/倒坡各 10%, random rough 10% (噪声 0.02–0.1), wave terrain 10% (幅值 0–0.2, 4 波).
- 启用 `terrain_levels_vel` 课程: 根据移动距离升级/降级地形难度.

---

### 7.2 Sim2Real 域随机化与地形感知

#### 7.2.1 域随机化与扰动

- **根状态重置**: `x, y ∈ [-0.5, 0.5] m`, `yaw ∈ [-π, π]`; 关节位置/速度偏移为 0.
- **周期性推搡 (`push_robot`)**: 每 5–6 s 注入一次根速度增量: `vx, vy ∈ [-0.5, 0.5]`, `vz ∈ [-0.4, 0.4]`, `roll/pitch ∈ [-0.52, 0.52]`, `yaw ∈ [-0.78, 0.78]`.
- **足端摩擦 (`foot_friction`)**: startup 时全部足端 geom 共享随机摩擦系数 `U(0.3, 1.6)`.
- **编码器零偏 (`encoder_bias`)**: startup 时关节零偏 `U(-0.015, 0.015) rad`.
- **质心偏移 (`base_com`)**: startup 时 body 质心三轴偏移 `U(-0.05, 0.05) m`.
- **观测噪声**: 见 3.1, 仅作用于 actor.
- **执行器参数**: 不再使用 URDF 默认标称值, 替换为 PACE 真机辨识的 armature/damping/friction + 10 ms 延迟.

#### 7.2.2 地形感知

Rough 任务使用 `terrain_scan` 射线传感器生成高程扫描 (1.2 m × 1.4 m, 分辨率 0.1 m, 最大距离 5 m), 传感器挂在 body 前方 site (body x = 0.975 m), 覆盖 body x 0.375–1.575 m、y ±0.7 m 的地面区域, 与 D430 深度相机 0.39–1.56 m 的地面可视区对齐; 真机部署接入 `elevation_mapping_cupy` 获取高程图.

#### 7.2.3 执行器友好正则

通过 `action_rate_l2`、`joint_acc_l2`、角动量与 soft landing 惩罚抑制高频抖动、过大力矩和硬着陆, 降低真机电机饱和与热负载风险.

---
