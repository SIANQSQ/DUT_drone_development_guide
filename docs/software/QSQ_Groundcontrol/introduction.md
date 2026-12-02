# 软件简介

QSQ Groundcontrol 是本项目基于 QGroundControl 定制的地面站。已有[后记](../../afterword.md)记载了缩短飞控参数加载等待、集成任务操作与终端的开发动机，并给出了[项目发布入口](https://qsqgc.qsq.cool/)。这些属于项目经验记录，具体功能仍以实际安装版本为准。

## 与机载任务控制器的关系

| 链路 | 作用 | 当前机载端依据 |
| --- | --- | --- |
| 飞控 MAVLink | 飞行状态、校准、参数与常规地面站功能 | 飞控与 MAVROS / 数传配置 |
| HTTP，TCP 8880 | 切换任务、目标设置、PID 和投放器操作 | `WebServer.cpp`、`Drone.cpp` |
| 自定义 UDP 18881 | 显示任务状态、位置、速度 | `TelemetryBroadcaster.cpp` |
| H.264/RTP，UDP 5600 | 下视视觉画面 | `udp_video_streamer.cpp` |

其中后三项是机载代码提供的集成接口，客户端必须实际实现对应功能。官方 QGC 不能仅通过新建一个 MAVLink UDP 连接来理解 `TEL\0` + JSON。

## 本次可核对的源码范围

桌面 `Drone_Task_Controller` 只包含机载 ROS 工程和 Python 上位机，没有 QSQ Groundcontrol 的 C++/QML 工程、发行清单或版本记录。因此本组教程提供已核实的接口、操作验收方法和扩展接入示例；不虚构定制 QGC 的类名、按钮位置或版本功能。

若尚无定制地面站安装包，可使用包内[Python 控制台](../upper_machine/drone-console.md)验证同一套机载接口。标准 QGC 仍可负责飞控配置和 MAVLink 状态检查。

## 阅读顺序

1. [软件安装](install.md)：分清安装包、便携版和源码构建产物。
2. [软件使用](use.md)：分别验证飞控、任务、遥测、视频链路。
3. [源码获取](development/get-source.md)：区分官方上游与项目定制分支。
4. [自定义功能扩展](development/custom.md)：按当前服务端协议接入 Qt 网络层。
5. [编译](development/build.md)与[打包](development/package.md)：沿用项目已有开发流程。

上游的定制机制可参考 [QGroundControl Custom Builds 官方文档](https://docs.qgroundcontrol.com/master/en/qgc-dev-guide/custom_build/custom_build.html)，使用时匹配所选源码分支的版本。

