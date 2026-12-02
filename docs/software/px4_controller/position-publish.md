# 位置发布

本页解析 `src/px4_controller/src/core/SetPoint.cpp`。这里的“位置发布”是向 MAVROS 持续发送飞行设定值，目标检测得到的位置估计另见[瞄准与跟踪](aiming-tracking.md)。

## 为什么独立一个节点

`Main` 会进行同步任务、等待和视觉处理。`SetPoint` 节点负责独立维持 30 Hz 的设定值发布：主程序只在目标改变时调用 `SendPosition` 服务，服务端将最近一条命令缓存下来，主循环持续重发。它没有实现命令有效期，也不会因为 Main 停止更新就自动刹停。

```mermaid
sequenceDiagram
    participant Main
    participant SetPoint
    participant MAVROS
    Main->>SetPoint: SendPosition(mode, 位置/速度, 高度, 偏航)
    SetPoint-->>Main: success=true（缓存已更新）
    loop 30 Hz
        SetPoint->>MAVROS: 最近一条位置或速度命令
    end
```

## 服务字段

`srv/position.srv` 定义为：

```text
int32 mode
float64 x
float64 y
float64 z
float64 qw
float64 qx
float64 qy
float64 qz
float64 vx
float64 vy
float64 initial_yaw
---
bool success
```

| 字段 | `mode=0` 位置模式 | `mode=1` 速度模式 |
| --- | --- | --- |
| `x/y/z` | ENU 位置，米 | 使用 `z` 作为目标高度 |
| `qw/qx/qy/qz` | 目标姿态四元数 | 当前发布分支不使用该四元数 |
| `vx/vy` | 不使用 | 水平速度，米/秒，由 Main 转到 ENU 后传入 |
| `initial_yaw` | 已用于 Main 构造姿态 | 用作原始设定值的 yaw，弧度 |

`SetPosition()` 无范围校验，始终写缓存并返回 true。HTTP 层的限值不会保护其他直接调用该 ROS 服务的客户端；服务成功也不表示飞机到达目标。

## 两种发布分支

`mode=0` 时发布 `geometry_msgs/PoseStamped` 到 `/mavros/setpoint_position/local`，每次更新 `header.stamp`。其他数值都进入原始设定值分支，不能依赖服务端拒绝非法 mode。

速度分支发布 `mavros_msgs/PositionTarget` 到 `/mavros/setpoint_raw/local`，设置 `coordinate_frame=FRAME_LOCAL_NED`，掩码忽略 PX、PY 和 AFX/AFY/AFZ；PZ、VX/VY/VZ、yaw/yaw_rate 保持有效。代码固定 `velocity.z=0`、`yaw_rate=0`，并同时提供高度目标。FRAME 枚举与 MAVROS 消息端数值约定应一起检查，不能仅凭 `NED` 名称把 Main 传入的 X/Y 手工再换一次。

主循环先 `ros::spinOnce()` 再发布，因此服务更新会在当轮发布中生效，避免额外滞后一轮。

## 验证与故障定位

```bash
rosnode info /SetPoint
rosservice info /SendPosition
rostopic hz /mavros/setpoint_position/local
rostopic hz /mavros/setpoint_raw/local
```

当前未激活的发布分支没有消息是正常现象；应根据 mode 检查对应话题。若 ROS 命名空间改变，服务名也可能改变。若 Main 停止但 SetPoint 还在，最后命令仍会发布；该节点也会在尚未收到第一条服务请求时发布默认初始化的 pose。这些行为都需要纳入仿真与接管验证。

源码：[SetPoint.cpp](https://github.com/SIANQSQ/Drone_Task_Controller/blob/f3e82ad/src/px4_controller/src/core/SetPoint.cpp)、[position.srv](https://github.com/SIANQSQ/Drone_Task_Controller/blob/f3e82ad/src/px4_controller/srv/position.srv)。

