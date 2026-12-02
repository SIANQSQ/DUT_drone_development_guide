# 源码结构与阅读路线

本组代码解析依据本机 `Desktop/Drone_Task_Controller` 的实际文件编写，核对日期为 **2026-12-02**，代码仓库提交为 `f3e82ad`。文中的路径均相对于该代码仓库根目录；部署命令在 Ubuntu / Jetson 的 Bash 中执行，桌面上的 Windows 副本用于阅读和编辑。

## 系统如何协同

```mermaid
flowchart LR
    UI[Python 控制台或自定义地面站] -->|HTTP 8880| MAIN[Main：状态机与任务逻辑]
    MAIN -->|SendPosition 服务| SP[SetPoint：30 Hz 持续发布]
    SP -->|位置或原始设定值| MAV[MAVROS]
    MAV <--> PX4[PX4 飞控]
    MAV -->|状态、位置、速度、IMU、测距| MAIN
    CAM[下视摄像头] --> VIS[cvisual：检测与跟踪]
    VIS -->|IR / tbag| MAIN
    MAIN -->|ThrowCmd 服务| SERVO[Python 舵机节点]
    MAIN -->|TEL + JSON / UDP 18881| UI
    VIS -->|H.264 RTP / UDP 5600| UI
```

`Main`、`SetPoint`、`cvisual` 是 C++ 可执行程序；`servo_control_node.py` 是独立 Python ROS 节点。状态机、侦察、瞄准和 Web 服务是 `Main` 内的类、函数或线程，**不是六个分别启动的 ROS 节点**。

## 文件与职责

| 路径 | 入口 / 核心对象 | 阅读重点 |
| --- | --- | --- |
| `src/px4_controller/CMakeLists.txt` | 构建目标与架构判断 | aarch64 才构建 `cvisual`；消息和服务代码生成 |
| `src/px4_controller/src/core/main.cpp` | `main()` | 读取参数、注册 ROS 通信、启动 Web/遥测、连接飞控、40 Hz 状态分发 |
| `src/px4_controller/src/drone/Drone.cpp` | `Drone` | 合法转移表、HTTP 命令入口、任务链 |
| `src/px4_controller/src/core/communication.cpp` | 各订阅回调 | 坐标转换、数据快照与时间戳 |
| `src/px4_controller/src/core/control.cpp` | `SetPoint` / `SetVel` / `Detect` | MAVROS 服务封装、航线、起降、投放服务客户端 |
| `src/px4_controller/src/core/SetPoint.cpp` | `SendPosition` | 缓存最近命令并以 30 Hz 发布 |
| `src/px4_controller/src/aim/aim.cpp` | `Locating` / `PositioningImpl` | 聚类选桶、分段瞄准、下降、重试与释放 |
| `src/px4_controller/src/aim/pid_core.h` | `PID_CalculateLow` | 独立双轴历史、真实采样间隔、限幅和丢失复位 |
| `src/px4_controller/src/vision/cvisual.cpp` | 相机、推理、发布循环 | TensorRT、时间戳、跟踪、叠加画面 |
| `src/px4_controller/src/vision/calibration.cpp` | `HeightCalibration` | 高度到两个投放像素点的插值 |
| `src/px4_controller/src/web/` | `WebServer` / `TelemetryBroadcaster` | HTTP 命令与 UDP 状态广播 |
| `src/px4_controller/scripts/servo_control_node.py` | `handle_throw_cmd` | PCA9685 两路舵机控制 |
| `upper_machine/` | 两个 GUI 与 `telemetry.py` | HTTP 请求队列、遥测接收、界面更新 |

建议先读[任务控制器部署](../../jetson/task-controller.md)，再按[状态机](state-machine.md) → [PX4 接口](px4-interface.md) → [位置发布](position-publish.md) → [瞄准与跟踪](aiming-tracking.md) → [投放](throw.md) → [侦察](detection.md)的顺序阅读。

## 当前副本的实现边界

以下是源码核对结果，不代表已经修复：

| 位置 | 当前行为 | 对使用的影响 |
| --- | --- | --- |
| `launch/start.launch` | `MaxAlignmentSpeed` 周围保留 Git 合并冲突标记和重复参数 | 使用前必须解决冲突并明确阈值；现成的 `start.sh` 也会调用该文件 |
| `scripts/servo_control_node.py` | 直接创建 `ServoKit(channels=16)`，开关角固定为 130°/70° | launch 中 I2C、脉宽、角度、延时参数没有被脚本读取 |
| `control.cpp::ThrowBottle` | 只判断服务调用是否成功，没有检查 `response.success` | 日志或 HTTP 的“成功”不能证明舵机动作成功 |
| `aim.cpp::Locating` | 二次低瞄失败可强制释放当前瓶；高空两次搜索为空可释放两瓶 | `AllowBlindTimeoutThrow=false` 不能关闭这些外层任务分支 |
| `control.cpp` | 多处同步等待；部分循环没有超时或充分处理回调 | HTTP 状态切换不能视为即时、可确认的任务取消 |
| `Drone` 与 `WebServer` | Web 线程直接读写状态、目标和 PID 对象 | 遥测快照有锁不等于整个任务状态线程安全 |
| `launch/*x86.launch` | 不启动 `cvisual`，仍启动真实舵机脚本 | 普通 PC 仿真需要单独处理舵机节点及视觉输入 |
| 代码包文件清单 | 没有 `.engine` 模型和 QSQ Groundcontrol 的 C++/QML 工程 | 模型需另行部署；无法据此逐文件解析定制 QGC |

`src/core/throw.cpp` 是旧实现，CMake 中 `Throw` 目标已注释；当前投放以 Python 服务为准。`scripts/Visual.py` 是另一个视觉入口，含固定模型路径和相机编号，launch 没有自动启用它。`USE_MPC` 默认未定义，正常构建走 PID 分支。

## 源码定位

在线索引：[代码仓库固定提交](https://github.com/SIANQSQ/Drone_Task_Controller/tree/f3e82ad)。如果更新代码，应重新核对启动文件、接口和参数，不要把本文参数当成跨版本常量。
