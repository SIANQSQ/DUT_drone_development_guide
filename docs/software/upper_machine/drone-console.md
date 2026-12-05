# 无人机控制台

`Drone_Task_Controller/upper_machine` 提供两个 Python 图形控制台：`drone_controller.py` 使用 Tkinter，`drone_controller_qt.py` 使用 PyQt5。它们通过 HTTP 控制机载任务，通过 UDP 接收自定义遥测，不需要在 Windows 安装 ROS。代码版本见[源码结构](../px4_controller/source-map.md)。

QSQ GroundControl 从 V2.0 起已将 QSQDC 功能整合到地面站主页，V2.4 还提供双 SSH 终端和策略快捷键。日常使用一体化地面站时，可直接阅读[软件使用](../QSQ_Groundcontrol/use.md)；本页保留独立 Python 工具的安装与调试方法。

## 安装与启动

在 Windows 终端进入代码包根目录。Tkinter 版使用标准库；Python 安装需包含 Tcl/Tk：

```powershell
python -m tkinter
python upper_machine/drone_controller.py
```

PyQt5 版直接导入 `pythoncom`、`win32com.client`，当前实现面向 Windows；安装环境并启动：

```powershell
python -m venv .venv-console
.venv-console\Scripts\python.exe -m pip install PyQt5 pywin32
.venv-console\Scripts\python.exe upper_machine/drone_controller_qt.py
```

脚本开头有旧文件名说明，实际文件名以以上命令为准。机载程序的构建与启动另见[任务控制器](../../jetson/task-controller.md)。

## 连接配置

HTTP 地址填 Jetson 的实际 IP，端口 **8880**。Qt 版的 1/2 号机快捷按钮使用 `192.168.0.101` / `.102`，只是代码预设，不能代替现场地址确认。先用只读根路由验证：

```powershell
curl.exe --connect-timeout 3 http://192.168.0.101:8880/
```

Qt 版遥测监听默认 18881，Tkinter 版默认 8881，后者需要在界面改为 **18881** 才与当前广播器一致。完整遥测格式见[数据遥测](data-telemetry.md)。HTTP 通、遥测通、视频通是三个分别验证的结果。

## 控制接口对照

服务端在 `src/web/WebServer.cpp` 注册 GET 路由，`Drone.cpp` 执行参数和状态检查。

| 路由 | 查询参数 | 实际约束 |
| --- | --- | --- |
| `/` | 无 | 返回欢迎文本，适合连通性检查 |
| `/setstat` | `newstate` | 接受 0～6，还要通过状态转移表 |
| `/setgoal` | `mode=0, px, py, pz` | 必须先进入 GOAL；X ±10 m，Y ±100 m，Z 0～5 m |
| `/setgoal` | `mode=1, vx, vy, pz` | 必须先进入 GOAL；水平每轴 ±3 m/s，Z 0～5 m |
| `/setpid` | `p, i, d, limit, deadzone` | 更新运行中 PID 对象，未持久化到 launch |
| `/throw` | `id=1..8` | 直接触发投放器命令；动作定义见[投放](../px4_controller/throw.md) |

例如 `mode=1` 中 `pz` 是保持高度，不能输入垂向速度。任务坐标 X 右、Y 前、Z 上，且使用固定参考偏航，详见[PX4 接口](../px4_controller/px4-interface.md)。

界面虽然写 KP/KI/KD，HTTP 真正的参数名是 **p/i/d**；两个 GUI 的发送实现已转换这些名字，文件顶部注释里的 `kp/ki/kd` URL 是旧说明。手写客户端照服务端路由，而非照旧注释。

## 一次请求在程序里如何流转

```text
按钮回调 → 解析输入 → _build_url() + urlencode()
        → 请求队列 → 后台工作线程 → HTTP GET
        → RequestResult → GUI 日志和状态更新
```

Qt 版的 `RequestWorker(QThread)` 负责同步网络 I/O，通过信号回传结果；Tkinter 版使用线程与队列。避免在界面线程直接等待网络，界面才能继续刷新。两版都用 Python `urllib`，不是 requests。

“发送成功”只表明服务端返回响应，状态命令也不意味着长流程已中断。`/throw` 的服务端没有完整传播执行失败，不能依据 GUI 成功提示判断瓶子已释放。

## PID 调参的生效范围

`/setpid` 直接改 `pos_pid_xy` 的字段，但后续阶段会重新用 `Kp_H/L` 等全局参数初始化 PID，所以临时修改可能被覆盖。当前瞄准调用把 `MaxVel` 和全局 `DeadZone` 直接传入或外部限幅，服务写入的 `pid.limit/deadzone` 不能视为全部控制分支的有效限制。长期参数应在 launch 中修改并重启核对日志。

界面通用初值如 P=2.0 与本项目像素控制所用的约 0.00018 量级相差很大；不要原样发送默认值。先核对单位和实际参数，再做受控调试。

## 常见现象

| 现象 | 解释与检查 |
| --- | --- |
| NONE 按钮返回 400 | 服务端数值检查拒绝 -1，虽然枚举中存在 NONE |
| 切换状态返回 403 | 违反合法转移表，查看当前任务状态 |
| GOAL 请求返回 400 | 尚未进入 GOAL，或参数缺失/越界 |
| 进入 WAITING 仍运动 | WAITING 不主动清除 SetPoint 节点的旧速度命令 |
| HTTP 正常但遥测空白 | 检查监听端口、广播网段、网卡、防火墙和网络隔离 |
| 改 PID 后又恢复 | 任务阶段重新初始化控制器，或修改项未被当前分支使用 |

服务端监听 `0.0.0.0:8880`，当前没有登录或鉴权；部署时应使用受控的调试网络。所有会切状态、修改目标或动作的 GET 请求都应按真实飞行指令对待。

源码：[Qt 控制台](https://github.com/SIANQSQ/Drone_Task_Controller/blob/f3e82ad/upper_machine/drone_controller_qt.py)、[Tkinter 控制台](https://github.com/SIANQSQ/Drone_Task_Controller/blob/f3e82ad/upper_machine/drone_controller.py)、[WebServer.cpp](https://github.com/SIANQSQ/Drone_Task_Controller/blob/f3e82ad/src/px4_controller/src/web/WebServer.cpp)。

