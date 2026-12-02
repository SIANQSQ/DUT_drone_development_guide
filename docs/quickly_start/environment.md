# 环境部署

本项目分为三套环境：Ubuntu PC 用于仿真，Jetson 用于机载任务和视觉，Windows 地面电脑用于控制台或定制 QGC。下面沿用现有项目镜像的 ROS1 Noetic 环境，不要求所有电脑安装同一套工具。

## 环境与职责

| 机器 | 本项目环境 | 需要运行的组件 |
| --- | --- | --- |
| Ubuntu PC / ROS-DUT 虚拟机 | Ubuntu 20.04、ROS1 Noetic、项目配套 PX4/Gazebo | SITL、MAVROS、Main、SetPoint |
| Jetson Orin NX | 项目 L4T 35.6.1 / Ubuntu 20.04 镜像 | MAVROS、任务节点、TensorRT 视觉、I2C 舵机 |
| Windows 地面电脑 | Python GUI 或已打包 QSQ Groundcontrol | HTTP 控制、UDP 遥测、可选视频 |

Jetson 从[系统烧录](../jetson/system-install.md)和[镜像部署](../jetson/custom-image.md)开始；ROS 安装步骤见[ROS 安装](../jetson/ros-install.md)。ROS Noetic 的维护结束日期为 2025-05-31，见 [ROS 官方公告](https://discourse.openrobotics.org/t/ros-noetic-end-of-life-may-31-2025/43160)；本文描述既有项目环境，不代表其仍在维护期。

## 取得并准备工作空间

代码在 Windows 桌面的 `Drone_Task_Controller`；将整个目录复制到 Linux 用户主目录，或克隆项目仓库：

```bash
cd ~
git clone https://github.com/SIANQSQ/Drone_Task_Controller.git
cd Drone_Task_Controller
source /opt/ros/noetic/setup.bash
```

克隆远程最新分支不保证与本教程 `f3e82ad` 相同。复制已有目录时保留 `src`、`launch`、`config`、`scripts`；不要把它作为一个功能包再塞进另一工作空间的 `src`，它本身已经是工作空间。

Ubuntu 20.04 中准备构建依赖的示例：

```bash
sudo apt update
sudo apt install build-essential cmake git ripgrep \
  python3-rosdep python3-catkin-tools \
  ros-noetic-mavros ros-noetic-mavros-extras \
  ros-noetic-tf2 libeigen3-dev libopencv-dev \
  v4l-utils gstreamer1.0-tools
rosdep install --from-paths src --ignore-src -r -y
```

MAVROS 的 GeographicLib 数据按其[官方安装说明](https://github.com/mavlink/mavros/blob/master/mavros/README.md#installation)准备；已配置的项目镜像应先检查日志，避免重复部署。Jetson 的自编译 CUDA OpenCV 与 TensorRT 需使用镜像匹配版本，不能仅靠上述通用 apt 包替代。

## 编译和环境加载

```bash
cd ~/Drone_Task_Controller
source /opt/ros/noetic/setup.bash
catkin_make -DCMAKE_BUILD_TYPE=Release
source devel/setup.bash
rospack find px4_controller
```

每个新终端都要加载 ROS 和工作空间环境。若已有工作空间由 `catkin build` 创建，保持原构建工具，或使用单独目录重新构建；不要混用同一 build/devel 目录。

当前代码在 x86 不构建 `cvisual`；Jetson 视觉依赖、模型与相机检查见[任务控制器](../jetson/task-controller.md)。仓库不包含默认 `.engine` 模型；只编译通过不代表视觉可运行。

## 地面电脑与网络

Python 控制台安装见[无人机控制台](../software/upper_machine/drone-console.md)。机载端与地面电脑要能互访，当前工程三条网络链路分别为：

| 链路 | 目的地址 | 端口 / 格式 |
| --- | --- | --- |
| HTTP 控制 | Jetson 地址 | TCP 8880 |
| 自定义遥测 | Jetson 所在子网广播地址 | UDP 18881，`TEL\0` + JSON |
| 视频 | `video_stream_host` 指定地面电脑 | UDP 5600，H.264/RTP |

飞控 MAVLink 链路是独立通道，不能把自定义 JSON 发送到 MAVLink 接收器就期待出现任务状态。遥测广播目前在头文件中配置网卡和广播地址，切换网段需重编译，详见[数据遥测](../software/upper_machine/data-telemetry.md)。

## 进入下一阶段前检查

确认 `rospack find` 能找到本副本、MAVROS 有连接状态、launch 没有合并冲突、模型与标定文件路径存在。仿真先使用[仿真流程](simulation.md)，实机按[实机流程](real_machine.md)检查结构与连接，再启动任务。尤其先阅读源码中[当前实现边界](../software/px4_controller/source-map.md)，理解启动切模式、等待状态保留旧指令和失败后释放策略。
