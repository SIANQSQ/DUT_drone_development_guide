# PX4接口

任务程序通过 MAVROS 访问 PX4。接口注册在 `core/main.cpp`，订阅回调在 `core/communication.cpp`，飞行指令封装在 `core/control.cpp`。源码版本见[源码结构](source-map.md)。

## ROS 通信表

以下名称按默认根命名空间展开。修改 launch 命名空间或 remap 后，要以 `rosnode info /main` 为准。

| 方向 | 名称 | 类型 | 用途 |
| --- | --- | --- | --- |
| 订阅 | `/mavros/state` | `mavros_msgs/State` | 连接、解锁、PX4 模式 |
| 订阅 | `/mavros/local_position/pose` | `geometry_msgs/PoseStamped` | 本地位置，回调转换水平坐标 |
| 订阅 | `/mavros/local_position/velocity_local` | `geometry_msgs/TwistStamped` | ENU 速度和速度测量时间 |
| 订阅 | `/mavros/imu/data` | `sensor_msgs/Imu` | 读取四元数、更新起飞参考偏航 |
| 订阅 | `/mavros/distance_sensor/hrlv_ez4_pub` | `sensor_msgs/Range` | 雷达高度，米转换为整数厘米 |
| 订阅 | `/IR` | `px4_controller/tbag` | 最近一帧检测，队列长度 1，TCP no-delay |
| 服务客户端 | `/mavros/cmd/arming` | `mavros_msgs/CommandBool` | 解锁 |
| 服务客户端 | `/mavros/set_mode` | `mavros_msgs/SetMode` | 请求飞行模式 |
| 服务客户端 | `/SendPosition` | `px4_controller/position` | 更新 SetPoint 节点的缓存指令 |
| 服务客户端 | `/ThrowCmd` | `px4_controller/throwcmd` | 舵机动作 |

程序没有直接订阅全球 GPS，也没有在起飞逻辑里自动核查 RTK FIX。定位健康度需要从飞控和地面站另行确认。

## 坐标约定

本项目的“机体坐标”是按 `initial_yaw` 旋转的任务参考系：**X 向右，Y 向前，Z 向上**。偏航在起飞前更新，`TakeOff()` 设置 `yaw_initialized=true` 后固定；并非每帧跟随姿态变化的即时机体系。

`main.h` 中的转换为：

```cpp
// 项目任务坐标 -> ENU
x_enu = x_body * sin(initial_yaw) + y_body * cos(initial_yaw);
y_enu = -x_body * cos(initial_yaw) + y_body * sin(initial_yaw);
```

`SetPoint()` 转换目标位置并构造保持初始偏航的四元数；`SetVel()` 转换水平速度，第三个参数 `pz` 是目标高度，单位米，**不是垂向速度**。`pos_cb()` 做反向转换；`PX4_Velocity` 保持 ENU，UDP 遥测再转换到任务坐标。

位置转换只有旋转，没有减去起飞点平移量。虽然 `Initial_x/y` 会被记录，`SetPoint()` 中加起飞点偏移的语句是注释。因此任务航点依赖飞控本地原点，不能把所有数值直接理解为从实际起飞点出发的相对距离。

## 连接与起飞调用链

```text
Main 初始化 → 启动 Web/遥测 → ConnectPX4()
  → 等待 connected → SetPoint(0,0,InitialHeight)
  → SetMode("POSCTL") → SetMode("OFFBOARD")
收到 TAKEOFF 状态 → TakeOff(3)
  → 固定 initial_yaw → 记录 Initial_x/y
  → SetPoint(0,0,InitialHeight) → Arm() → ShowPosition(3)
```

这意味着启动 `Main` 就会尝试切飞行模式，不能把启动主程序当成纯观察操作。`PX4_SetMode()` 的 `mode_sent` 表示请求被发送，`SetMode()` 继续等状态话题报告目标模式。`Arm()` 以 5 秒间隔请求解锁。

## 已知等待与检查问题

`SetMode()` 没有总超时，循环内调用 `spinOnce()`；`Arm()` 的等待循环没有持续调用 `spinOnce()`，只在解锁服务成功分支调用，异常时可能看不到最新状态。`CheckPosition()` 以 100 次循环计数判断稳定，但没有采样周期与回调处理，不能代表稳定 100 帧。

`SetPointSmart()` 按位置误差发速度，临近后锁位置，再改变高度；它不是避障规划器。其中 `abs(dy)/dy` 在 `dy=0` 时存在除零问题，等待循环也缺少总体超时。这些是后续代码维护点，本文未修改任务程序。

## 只读排查命令

```bash
rosnode info /main
rostopic echo -n 1 /mavros/state
rostopic hz /mavros/local_position/pose
rostopic hz /mavros/local_position/velocity_local
rostopic echo -n 1 /mavros/distance_sensor/hrlv_ez4_pub
rosservice type /SendPosition
```

源码：[communication.cpp](https://github.com/SIANQSQ/Drone_Task_Controller/blob/f3e82ad/src/px4_controller/src/core/communication.cpp)、[control.cpp](https://github.com/SIANQSQ/Drone_Task_Controller/blob/f3e82ad/src/px4_controller/src/core/control.cpp)。

