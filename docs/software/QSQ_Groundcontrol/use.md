# 软件使用

本页按机载接口给出操作顺序，实际菜单位置以手中的 QSQ Groundcontrol 版本为准。当前代码包没有该地面站的 QML 源码，不能据此保证某个面板或菜单存在；接口可先用[Python 控制台](../upper_machine/drone-console.md)独立验证。

## 先连飞控，再连任务

使用现场数传串口或配置好的 MAVLink UDP 通道连接飞控，核对飞控型号、连接状态、姿态、定位、模式和电池信息。飞控链路正常后，再将任务控制地址设为 Jetson 的实际 IP、TCP 8880。

打开 `http://Jetson地址:8880/` 只能确认 HTTP 服务可达；它不能证明飞控已连接、处于 OFFBOARD、可解锁或任务已经启动。

## 状态与目标操作

练习模式 `InGame=false` 用于逐段验证任务。起飞后可进入等待，再依据[合法转移表](../px4_controller/state-machine.md)进入 GOAL、瞄准、侦察或返航。`InGame=true` 会在任务函数结束后自动衔接下一状态，现场开始前应在机载启动参数中确认。

GOAL 的位置控制使用 `px/py/pz`，速度控制使用 `vx/vy/pz`。参考方向为 X 右、Y 前、Z 上，`pz` 是米制高度；飞控本地原点和固定初始偏航的限制见[PX4 接口](../px4_controller/px4-interface.md)。服务端只在 GOAL 状态接受目标更新。

HTTP 返回 200 表示命令入口已接受，不证明动作完成。WAITING 不清旧速度，改变软件状态也不能保证中断正在执行的长流程。判断动作应结合遥测、MAVROS 话题、任务日志和实际飞行状态。

## 遥测显示

任务遥测监听 **UDP 18881**，解析 4 字节 `TEL\0` 头和 JSON。面板应显示任务状态及数据年龄；若只有飞控心跳，不能推断已经收到了任务控制器遥测。多机同时广播时必须区分发送地址，避免把另一架飞机的数据作为当前状态。

本协议未发送电池、RTK FIX 和雷达高度，这些应从相应飞控链路查看。字段说明与排查方法见[数据遥测](../upper_machine/data-telemetry.md)。

## 下视视频

Jetson 启动视觉时将 `video_stream_host` 指向地面电脑，默认端口 **5600**，编码是 H.264、RTP payload type 96。地面端需使用带对应视频支持的构建，并选择匹配的 UDP H.264 输入。上游选项说明见 [QGC 视频设置](https://docs.qgroundcontrol.com/master/en/qgc-user-guide/settings_view/video.html)。

```bash
roslaunch px4_controller train1.launch \
  InGame:=false engine_path:=$HOME/models/best20260801.engine \
  video_stream_host:=192.168.0.188 video_stream_port:=5600
```

该命令启动完整机载任务节点，应先完成[部署与现场检查](../../jetson/task-controller.md)。若 QGC 构建时关闭了 GStreamer，需换用已启用视频的构建或独立接收器；修改 Jetson 端口不能补上地面程序缺失的解码能力。

视频链路先尝试 Jetson 硬件编码，失败回退软件 x264；两种都失败时视觉检测可以继续运行。画面流畅与 `IR` 数据新鲜度也要分别检查。

## 舵机与 PID

舵机按钮对应 `/throw?id=1..8`；空载、拆桨后逐路核对行程，当前脚本固定 130°/70°，不会读取 launch 角度配置。失败投放策略与成功返回的限制见[投放解析](../px4_controller/throw.md)。

PID 的 URL 参数是 `p/i/d`，长期参数应写 launch。在线修改可能被下一阶段初始化覆盖，不能仅凭面板数值认定持续生效。结束调试后保存机载和地面日志，以及实际生效的参数文件。

