# 数据遥测

`Main` 内的 `TelemetryBroadcaster` 以 **10 Hz** 向指定子网广播 UDP 数据，当前端口 **18881**。这是任务控制器的自定义协议，独立于飞控 MAVLink，也独立于 H.264/RTP 视频。

## 从 ROS 回调到网络

`communication.cpp` 的状态、位置、速度、IMU 回调更新 `TelemetrySnapshot`，使用 `telemetry_mutex` 保护。广播线程在锁内补充任务状态并构造 JSON，释放锁后调用 `sendto()`；发送节奏采用单调时钟。该锁保护遥测快照，不保护所有 Drone 状态和 Web 线程写入。

## 数据帧格式

每个 UDP 数据报为 4 字节魔数后接 UTF-8 JSON，无额外长度头：

```text
54 45 4C 00 | JSON...
 T  E  L NUL
```

C++ 必须使用 `std::string("TEL\x00",4)`，否则 C 风格字符串会在 NUL 处截断。示例字段如下，数值仅示意：

```json
{"ts":1700000000.1234,"connected":1,"armed":0,"mode":"OFFBOARD","state":0,"state_name":"WAITING","pos_x":0.0,"pos_y":0.0,"pos_z":4.5,"vel_x":0.0,"vel_y":0.0,"vel_z":0.0,"initial_yaw":0.0}
```

| 字段 | 含义与单位 |
| --- | --- |
| `ts` | 发送时的 ROS 时间，秒；仿真时可能来自 `/clock` |
| `connected` / `armed` | 以 0/1 序列化的 MAVROS 连接与解锁状态 |
| `mode` | PX4 模式字符串 |
| `state` / `state_name` | 本项目任务状态数值与名称 |
| `pos_x/y/z` | 任务参考坐标，米，X 右、Y 前、Z 上 |
| `vel_x/y/z` | 转换到任务参考系的速度，米/秒 |
| `initial_yaw` | 初始参考偏航，弧度，锁定后不代表实时航向 |

当前包不含电池、GPS FIX、雷达高度、检测框或各字段独立的源时间戳。`ts` 更新不代表每一个值都是新测量，使用端需要记录本地最后收包时间。UDP 没有交付保证，也没有当前协议内的包序号和可靠重传。

## 网卡与广播地址

`src/web/TelemetryBroadcaster.h` 当前配置为：

```cpp
#define TELEMETRY_UDP_PORT 18881
#define TELEMETRY_RATE_HZ 10
#define WIRELESS_IFACE_NAME "eth0"
#define WIRELESS_BROADCAST_IP "192.168.0.255"
```

宏名虽然写 WIRELESS，目前实际启用有线 `eth0`。代码另有注释的 `wlan0` / `10.5.255.255` 方案。应在 Jetson 上用 `ip -4 addr show eth0` 或 `ip -4 addr show wlan0` 读取实际 `brd`，一起修改接口名与广播地址，再重编译和重启 Main。这些不是 launch 参数。

发送器先尝试 `SO_BINDTODEVICE`，失败再尝试绑定接口 IP，最后允许默认路由发送。日志中的绑定告警不一定意味着广播彻底失败，但可能选错网卡；无须为了消除一条告警直接以 root 运行整个任务程序。

## 使用已有接收器

地面电脑在代码包根目录运行：

```bash
python upper_machine/telemetry.py --port 18881 --rate 10
```

此脚本命令行默认值已是 18881，但构造器默认值、帮助文字仍有 8881，开头旧注释甚至写 14550。以解析器实际默认值或显式 `--port` 为准。

另一个 `src/px4_controller/scripts/telemetry_receiver.py` 默认端口仍为 8881，可显式指定并用详细模式检查原始包：

```bash
python src/px4_controller/scripts/telemetry_receiver.py --port 18881 --verbose
```

两个脚本均可直接用 Python 运行；`colorama` 仅用于彩色终端，可选。GUI 端口差异见[无人机控制台](drone-console.md)。为减少绑定行为差异，调试时先只启动一个接收器。

## 最小接收示例

下面是按当前协议编写的说明示例，不是原文件逐字摘录：

```python
import json
import socket

with socket.socket(socket.AF_INET, socket.SOCK_DGRAM) as sock:
    sock.bind(("0.0.0.0", 18881))
    while True:
        raw, peer = sock.recvfrom(4096)
        if not raw.startswith(b"TEL\x00"):
            continue
        try:
            data = json.loads(raw[4:].decode("utf-8"))
        except (UnicodeDecodeError, json.JSONDecodeError):
            continue
        if isinstance(data, dict):
            print(peer[0], data.get("state_name"), data.get("pos_z"))
```

多机时应按发送地址区分，当前 JSON 没有无人机 ID；单个“最近数据”显示可能在两架飞机之间跳变。接收器不可把任意同端口 UDP 包直接当成 JSON 或 MAVLink。

## 排查链路

先确认 Main 已启动广播，再查 `ip -4 addr` 与路由、UDP 端口和防火墙，最后查客户端解析。Wi-Fi AP 客户端隔离、跨子网、VPN 和有线/无线并存都可能使 HTTP 可达但广播不可达。UDP 没有 TCP 握手，用 `Test-NetConnection -Port` 只能测 TCP，不能证明 18881 的 UDP 接收正常。

源码：[TelemetryBroadcaster.h](https://github.com/SIANQSQ/Drone_Task_Controller/blob/f3e82ad/src/px4_controller/src/web/TelemetryBroadcaster.h)、[TelemetryBroadcaster.cpp](https://github.com/SIANQSQ/Drone_Task_Controller/blob/f3e82ad/src/px4_controller/src/web/TelemetryBroadcaster.cpp)、[telemetry.py](https://github.com/SIANQSQ/Drone_Task_Controller/blob/f3e82ad/upper_machine/telemetry.py)。

