# 激光雷达

当前机载代码把单点测距用于投放高度参考。它订阅 MAVROS 的 `sensor_msgs/Range`，没有点云、建图或避障规划实现；接入一个雷达不能等同于具备自动避障。

## 数据与单位

`communication.cpp::lidar_cb()` 订阅 `/mavros/distance_sensor/hrlv_ez4_pub`，把 `msg->range` 的米数乘 100 转为整数厘米，交给 `Drone::update_Lidar()`。`cvisual` 也接收该测距供画面标定参考。

| 数值 | 单位 | 用途 |
| --- | --- | --- |
| `sensor_msgs/Range.range` | 米 | 飞控经 MAVROS 发布的测距 |
| `drone.get_Lidar()` | 整数厘米 | 下降阈值与标定查询 |
| `ThrowLidarHeight` | 厘米 | 目标投放测距 |
| `PX4_Position.z` | 米 | 飞控融合的本地高度 |
| `ThrowPX4Height` | 米 | 雷达到阈值时记录的保持高度 |

`hrlv_ez4_pub` 是当前 MAVROS 配置的话题名，不能据此推断实际雷达型号。文档资料未给出可核实的型号、量程和协议，因此不填写猜测的参数。

## 软件检查

```bash
rostopic list | rg distance_sensor
rostopic info /mavros/distance_sensor/hrlv_ez4_pub
rostopic echo -n 1 /mavros/distance_sensor/hrlv_ez4_pub
rostopic hz /mavros/distance_sensor/hrlv_ez4_pub
```

若没有该话题，应先查飞控驱动和 MAVROS distance_sensor 配置；若实际名字不同，需要同步 remap 或修改 Main 与视觉端的订阅。固定飞机、改变测距目标距离，核对安装朝向、读数变化及米/厘米转换。

## 投放高度逻辑的边界

`Locating()` 依据当前测距与目标测距的差，先快速下降再小步调整 PX4 高度，到阈值后锁定 PX4 高度。这样是用测距校准当次投放保持高度，而非直接把厘米值作为 PX4 的米制设定值。

当前 Main 的测距回调没有完整校验 `min_range/max_range`、非有限值和源时间戳，Drone 内只保存整数值。中瞄退出只做数值有效性检查，没有测距新鲜度保障；长时间保留旧正数也可能被当成可用测距。此限制需在后续代码维护中处理。

安装时保证视线不被支架、瓶子或机体遮挡，按实物手册核对供电、通信、电平和朝向。算法细节见[瞄准与跟踪](../../software/px4_controller/aiming-tracking.md)。

