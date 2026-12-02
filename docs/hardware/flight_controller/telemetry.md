# 数传电台

本项目的硬件数传见 [P8](../radio/telemetry-p8.md)与 [P9](../radio/telemetry-p9.md)。电台连接飞控与地面站，用于 MAVLink 遥测；它与任务控制器通过局域网发送的 UDP JSON 是不同链路。

## 三类数据不要混用

| 数据 | 来源与传输 | 查看位置 |
| --- | --- | --- |
| 飞控遥测 | 飞控 MAVLink，经数传串口或配置的 IP 链路 | QGC 飞控状态、参数与日志 |
| 任务遥测 | Main，经 UDP 18881，`TEL\0` + JSON | Python 控制台或实现相应解析的定制面板 |
| 下视视频 | cvisual，经 H.264/RTP UDP | 配套视频接收器 |

上位机 HTTP 任务控制使用 TCP 8880，也不由 P8/P9 自动提供。机载端使用 USB 连接 MAVROS 时，仍要独立配置飞控到地面站的数传连接。

## 连接检查

核对电台供电、天线、串口线序、飞控端口配置和地面站所选串口速率。当前接线资料将数传接到飞控 TELEM1，实际接线仍以[线路连接说明](../wiring/wiring.md)和本机装配为准。电台型号、区域版本与设备配置应与对应手册一致。

若飞控在线而任务面板没有数据，继续查[UDP 遥测](../../software/upper_machine/data-telemetry.md)，不要仅反复更改电台参数。若 HTTP 可达但飞控掉线，分别检查 Jetson 网络与 MAVROS/飞控串口。

