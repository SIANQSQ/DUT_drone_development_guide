# Jetson Orin NX

Jetson 在本系统中运行 MAVROS、ROS 任务控制器、TensorRT 视觉节点和 I2C 投放服务。整机结构与已有模块规格见[机载计算机](../../mechanical/onboard-computer.md)，接口连接见[线路连接](../wiring/wiring.md)。模块规格与第三方载板的输入电压、接口、孔位需要分别核对。

## 本项目的软件分工

| 组件 | 工作内容 | 相关文档 |
| --- | --- | --- |
| MAVROS | 连接飞控，转换状态与设定值 | [PX4 接口](../../software/px4_controller/px4-interface.md) |
| Main | 状态机、瞄准、航线、Web 和遥测 | [任务控制器](../../jetson/task-controller.md) |
| cvisual | USB 相机、TensorRT 检测、视频流 | [瞄准与跟踪](../../software/px4_controller/aiming-tracking.md) |
| 舵机脚本 | PCA9685 的 0、1 两路 | [投放](../../software/px4_controller/throw.md) |

## 装机后检查

先记录载板型号、系统镜像版本、存储与散热配置，再检查接口枚举：

```bash
uname -m
cat /etc/nv_tegra_release
ls /dev/ttyACM* /dev/video* /dev/i2c-*
ip -4 addr
df -h
```

当前代码按 `aarch64` 启用 CUDA/TensorRT 构建；视觉要求的 OpenCV 配置见[部署说明](../../jetson/task-controller.md)。摄像头实际编号、飞控串口编号和网卡地址都可能随连接方式变化，不能只凭 USB 插口位置判断。

## 供电、散热和记录

动力电池经匹配的稳压支路供给载板，输出电压以载板铭牌为准；不要把 6S 动力电池直接接到计算模块。舵机动力使用独立适配的电源，按控制板要求共地。

持续运行视觉、录像和视频会增加功耗、温度与磁盘写入。调试中可用 `tegrastats` 观察负载和温度，用 `df -h` 检查录像目录剩余空间；不要把保存录像成功当成推理控制时效正常。

系统部署顺序为[烧录引导和系统](../../jetson/system-install.md) → [ROS](../../jetson/ros-install.md) → [任务控制器](../../jetson/task-controller.md)。

