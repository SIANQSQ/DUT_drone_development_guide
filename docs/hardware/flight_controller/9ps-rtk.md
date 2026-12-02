# CUAV C-RTK 9PS

C-RTK 9Ps 是 GNSS RTK 定位模块，支持基站与移动端配置。官方资料列出 ZED-F9P 接收器、UART/USB 接口及 RTCM 3.x；双模块可用于定向，但不能把“安装一个模块”理解为已具备双天线航向。[CUAV 官方产品说明](https://doc.cuav.net/gnss/c-rtk-series/c-rtk-9ps/)

## 与本项目代码的关系

任务控制器通过 MAVROS 读取融合后的本地位置与 IMU，不直接解析 9PS 的原始数据。位置用来导航，IMU 偏航用来建立任务坐标参考。`imu_cb()` 在起飞前持续更新参考，`TakeOff()` 锁定偏航，因此定位和航向应在起飞前稳定。

## 安装与检查

天线固定并避开遮挡和强干扰，按具体线缆和飞控接口定义连接。9PS 与 [2HP RTK](2hp-rtk.md) 的接口和配置不能直接互抄；双 9PS 定向尤其要核对固件支持、主从连接与基线方向。接线和配置以[官方 9PS 文档](https://doc.cuav.net/gnss/c-rtk-series/c-rtk-9ps/)为准。

在地面站确认定位状态、差分数据与航向，再从 ROS 检查：

```bash
rostopic echo -n 1 /mavros/global_position/global
rostopic echo -n 1 /mavros/local_position/pose
rostopic echo -n 1 /mavros/imu/data
```

有经纬度不等于 RTK FIX，有卫星不等于定向有效。当前任务代码没有在解锁前自动检查 FIX，不应把 `connected=true` 作为定位合格条件。完整导航关系见[RTK 总览](rtk.md)。
