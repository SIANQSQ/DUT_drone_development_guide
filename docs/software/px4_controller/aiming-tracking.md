# 瞄准与跟踪

视觉链路负责给出桶的图像位置，控制链路把像素误差转换为水平速度。主要文件是 `vision/cvisual.cpp`、`vision/visual_timing.h`、`aim/aim.cpp`、`aim/pid_core.h` 和 `vision/calibration.cpp`；版本依据见[源码结构](source-map.md)。

## 从图像到检测消息

`cvisual` 使用 GStreamer 打开 `/dev/video0`，输入为 **1920×1080、30 FPS、MJPEG**，输出 BGR 图像；`appsink` 设置 `max-buffers=1 drop=1`，尽量避免积压旧画面。采集线程保留最新帧及时间，推理线程使用自己的 TensorRT context、CUDA stream 和缓冲区。

当前模型接口固定为输入 binding `images`、输出 `output0`，输入 640×640、8400 个候选、1 个类别。预处理进行 BGR→RGB、缩放、归一化和通道拆分；解析检测框后做 NMS 和跟踪。源码阈值为置信度 0.4、NMS IoU 0.45，跟踪确认 3 帧、最多丢失 10 帧。更换 `.engine` 时，除了文件路径，还必须验证张量名称、布局和类别数，任意 YOLO 引擎不能直接互换。

节点发布 `IR` 话题，类型 `px4_controller/tbag`，最多三个目标。每组有 `Exist`、`PR`、`LU/RU/RD/LD` 四角坐标；`header.stamp` 对应图像采集时间估计，`seq` 为帧序号。目标编号来自检测/跟踪结果，不能当成永久桶 ID。

## 时间戳为什么参与控制

相机取帧后记录 ROS 时间，减去 `camera_timestamp_offset_ms` 作为采集时间估计。OpenCV 此处没有硬件曝光时间戳，固定偏移需要实测，也不能消除可变缓冲延迟。

`visual_cb()` 另外记录 ROS 接收时间和单调时钟接收时间。`GetVisualData()` 返回受互斥锁保护的快照；`PositioningImpl()` 用一份快照完成本轮控制，避免一轮中混用不同帧。

| 检查 | 依据 | 失败时的主要行为 |
| --- | --- | --- |
| 源时间新鲜度 | `now - header.stamp`，通常上限 0.15 秒 | 请求水平零速度并复位测量历史 |
| 未来时间容差 | `MaxVisualFutureSkew`，通常 0.02 秒 | 拒绝过度超前的帧 |
| 接收新鲜度 | 单调时钟的接收年龄 | 避免 `/clock` 暂停时一直复用旧观测 |
| 是否新帧 | 时间戳与序号 | 重复帧不再积分，不累计对准次数 |
| 乱序 / 时钟异常 | 时间倒退、同时间戳换序号 | 停止旧视觉修正或重置时间基准 |
| 速度新鲜度 | 速度源时间及接收年龄，通常上限 0.20 秒 | 低空完成条件不成立 |

PID 的 `dt` 取相邻有效图像的采集时间差，而不是 30 Hz 循环的固定周期。首帧使用 `NominalVisualDt`。零时间戳不能用于闭环控制；重放 rosbag 时也要保证 ROS 时间域一致。

## 搜索、聚类与选桶

`Locating()` 先飞到 `(0, TakeofftoThrow, InitialHeight)`，以 10 Hz 采样 50 次，收集存在目标的中心点；没有任何点时升高 1 米再采样 100 次。仅接收新鲜的新帧，重复读取同一帧不会重复采样。

有样本后，调用 `robustKMeans(data, 3, 100)`，重复 100 组随机初始化，选择类内平方和较小的结果。每轮更新中心时按距离筛选约 90% 内点，但最终组间评分遍历所有样本。聚类结果按 X 从左到右排序，再由 `ThrowBarrelMode` 选两个：

| 值 | 第 1 瓶目标 | 第 2 瓶目标 |
| --- | --- | --- |
| 1 | 左 | 中 |
| 2 | 中 | 右 |
| 3 | 左 | 右 |

粗定位使用经验映射 `x=u/390.47-2.458`、`y=1.383-v/390.47+TakeofftoThrow`，不是完整的相机内外参投影。相机姿态、高度、分辨率或安装位置改变后必须重新验证；少量样本也不能保证确实看到了三个不同桶。

`Positioning()` 的 `idx=0/1/2` 分别执行左侧优先、接近参考像素优先、右侧优先的选择。低瞄调用使用 `idx=1`，不是一直追踪聚类阶段的永久 ID；多桶接近、漏检或编号变化时仍需检查是否切换了目标。

## 高、中、低三段瞄准

高空段以图像中心 `(960,540)` 进行有限次数修正，然后下降至 `ThrowMidHeight=2.3 m`。`Positioning(...,tim,...)` 的 `tim` 是循环倒计数，不是毫秒；高空 `150` 次在理想 30 Hz 下约为 5 秒，调用和调度会增加实际耗时。

中空段使用 `RunMiddleAimForLow()`，单调时钟窗口最多 10 秒。两瓶的中瞄像素参考分别为 `(960,459)`、`(960,703)`。几何误差连续满足 `AlignmentConfirmFrames` 次可提前退出；到期也可进入后续下降，但必须成功请求零速度，并检查 connected、armed、OFFBOARD、位置和有效正测距。

!!! warning "中空退出的含义"
    当前中瞄退出不等待实际水平速度降到阈值，也不等待停车后的新速度样本。缺失新鲜目标仅记录告警，不必然阻止进入低瞄。10 秒只约束中瞄循环，不包括后续下降，也不是硬实时超时：同步回调和服务必须先返回。

下降时先按雷达与目标高度差快速下降，再逐步降低 PX4 高度，直到雷达读数小于等于 `ThrowLidarHeight`，记录此时 PX4 高度供低瞄保持。雷达使用厘米，PX4 使用米，`ThrowPX4Height_MIN=1.0 m` 是 PX4 本地高度下限，两者不能混淆。

## 高度到投放像素的标定

`config/calibration_data_1920x1080.txt` 每行格式为：

```text
# 高度(cm) x1 y1 x2 y2
70 960 273.1 960 806.9
80 960 351.3 960 728.7
```

`HeightCalibration::query(h)` 对相邻高度线性插值，范围外取最近端点，空表抛异常。例如 75 cm 对应两点约 `(960,312.2)` 与 `(960,767.8)`。这些是两路投放机构对应的瞄准像素，并非镜头畸变校正参数。`main` 加载失败后只记错误，未保证停止任务，因此部署前必须检查文件能成功加载。

## PID 输出与约束

瞄准的基本方向为：

```cpp
vx = -PID_Calculate(&pid, PID_AXIS_X, CenterX, BarrelX, dt, MaxVel);
vy =  PID_Calculate(&pid, PID_AXIS_Y, CenterY, BarrelY, dt, MaxVel);
SetVel(vx, vy, pZ);
```

相机方向改变时必须在固定机体的条件下核实正负号。高/中空走 legacy 控制器，源码 D 项符号是负号；低空走 `PID_InitLow()`，P+I+D，不能把两者当作完全一致的控制律。

低空 X、Y 分别保存积分、上次误差和输出，包含以下约束：

| 参数 | 作用 | C++ 回退值 |
| --- | --- | --- |
| `IntegralZone_L` | 误差在此范围内才积分 | 120 px |
| `IntegralOutputMax_L` | I 项限幅，带抗饱和积分条件 | 0.02 m/s |
| `DerivativeOutputMax_L` | D 项限幅 | 0.02 m/s |
| `TargetLostResetFrames_L` | 连续丢失后清积分，首帧丢失即重置 D 基准 | 3 帧 |
| `TargetJumpResetPx_L` | 大跳变按目标切换处理 | 120 px |
| `MaxAcceleration_L` | 每轴输出变化率上限 | 0.6 m/s² |
| `MaxVel_L` | 每轴最终速度上限 | 0.05 m/s |
| `DeadZone` | 速度输出死区 | 0.01 m/s |

表格是 `main.cpp` 的回退值；`train1.launch` 等会覆盖，例如当前低空速度上限是 0.10 m/s、积分输出上限是 0.005 m/s，应以启动参数和日志为准。先验证方向、帧时效、限速和标定，再小范围调整 P，最后评估 I/D；不要直接使用控制台界面的通用默认增益。

低空正常完成还要连续满足像素几何条件、实际水平速度阈值，再请求零速度，等待停车请求之后的多个新鲜速度样本。完整释放和失败处理见[投放](throw.md)。丢目标时当前低空实现会先发零速度，随后可能按中瞄记录位置以限速回找；不能概括成始终原地悬停。

## 画面与离线排查

`/aim_visual_phase` 是锁存的 `std_msgs/UInt8`，由任务代码发布阶段，视觉端据此画辅助标记。`show_debug` 控制本地窗口；无图形会话时可能禁用窗口。`record_enabled` 保存原始 JPEG 帧，`video_stream_enabled` 输出叠加后的 H.264/RTP 视频，两者用途不同。

```bash
rostopic hz /IR
rostopic echo -n 1 /IR/header
rostopic echo -n 1 /aim_visual_phase
rosparam get /MaxVisualAge
rosparam get /calibration_file
```

源码：[aim.cpp](https://github.com/SIANQSQ/Drone_Task_Controller/blob/f3e82ad/src/px4_controller/src/aim/aim.cpp)、[pid_core.h](https://github.com/SIANQSQ/Drone_Task_Controller/blob/f3e82ad/src/px4_controller/src/aim/pid_core.h)、[cvisual.cpp](https://github.com/SIANQSQ/Drone_Task_Controller/blob/f3e82ad/src/px4_controller/src/vision/cvisual.cpp)。

