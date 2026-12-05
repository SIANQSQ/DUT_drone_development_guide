# 源码获取与版本固定

QSQ GroundControl 的定制仓库是 **[SIANQSQ/QSQGroundControl](https://github.com/SIANQSQ/QSQGroundControl)**，默认分支为 `master`。开发本教程介绍的任务面板、终端和检查表，应从该仓库开始。

## 1. 克隆定制仓库

```bash
git clone --recursive https://github.com/SIANQSQ/QSQGroundControl.git
cd QSQGroundControl
git branch --show-current
git rev-parse HEAD
git submodule status --recursive
```

若已克隆但缺少子模块，在源码根目录执行：

```bash
git submodule update --init --recursive
```

本次文档核对的提交为 `9292483161212bae35232c91e2fbc4d58551d287`。如需按相同源码阅读，可在没有未保存修改的工作副本中检出该提交，再更新子模块：

```bash
git checkout 9292483161212bae35232c91e2fbc4d58551d287
git submodule update --init --recursive
```

检出提交后处于 detached HEAD，继续开发前可创建自己的分支。该提交用于复现教程源码依据；公开安装包未提供提交映射，不能据此认定它就是 V2.4 安装包的构建 SHA。

## 2. 区分三个工程

| 仓库 | 负责的内容 |
| --- | --- |
| [QSQGroundControl](https://github.com/SIANQSQ/QSQGroundControl) | 定制 Qt/C++/QML 地面站，本章节开发对象 |
| [Drone_Task_Controller](https://github.com/SIANQSQ/Drone_Task_Controller) | 机载 ROS 控制、HTTP/遥测/视频发送及独立 Python 控制台 |
| [mavlink/qgroundcontrol](https://github.com/mavlink/qgroundcontrol) | QGroundControl 官方上游，用于理解通用架构和比较定制变化 |

只克隆官方 QGC 不会自动获得 QSQGC 的定制面板；机载包内的 Python 控制台也不是地面站 C++/QML 工程。普通用户下载安装包的入口见[软件安装](../install.md)。

## 3. 定制源码阅读地图 {#source-map}

以下路径已在上述固定提交中核对，链接均指向该提交：

| 文件 | 阅读重点 |
| --- | --- |
| [src/DroneControl/DroneControlPage.qml](https://github.com/SIANQSQ/QSQGroundControl/blob/9292483161212bae35232c91e2fbc4d58551d287/src/DroneControl/DroneControlPage.qml) | 状态、位置/速度、PID、舵机和遥测界面 |
| [src/DroneControl/DroneControllerBackend.cc](https://github.com/SIANQSQ/QSQGroundControl/blob/9292483161212bae35232c91e2fbc4d58551d287/src/DroneControl/DroneControllerBackend.cc) | 异步 HTTP、请求日志与自定义 UDP 解析 |
| [src/DroneControl/EmbeddedTerminal.cc](https://github.com/SIANQSQ/QSQGroundControl/blob/9292483161212bae35232c91e2fbc4d58551d287/src/DroneControl/EmbeddedTerminal.cc) | 终端进程、输入、输出处理和 SSH 自动连接 |
| [src/DroneControl/TakeoffChecklistPanel.qml](https://github.com/SIANQSQ/QSQGroundControl/blob/9292483161212bae35232c91e2fbc4d58551d287/src/DroneControl/TakeoffChecklistPanel.qml) | 起飞联合检查及起飞按钮 |
| [src/MainWindow/MainWindow.qml](https://github.com/SIANQSQ/QSQGroundControl/blob/9292483161212bae35232c91e2fbc4d58551d287/src/MainWindow/MainWindow.qml) | 主界面双终端、SSH 设置、六组策略按钮与面板缩放 |
| [src/FlyView/NTRIPQuickPanel.qml](https://github.com/SIANQSQ/QSQGroundControl/blob/9292483161212bae35232c91e2fbc4d58551d287/src/FlyView/NTRIPQuickPanel.qml) | NTRIP 快捷配置、连接状态和音效 |
| [CMakeLists.txt](https://github.com/SIANQSQ/QSQGroundControl/blob/9292483161212bae35232c91e2fbc4d58551d287/CMakeLists.txt)、[tools/configure.py](https://github.com/SIANQSQ/QSQGroundControl/blob/9292483161212bae35232c91e2fbc4d58551d287/tools/configure.py) | 编译入口、依赖检查和配置参数 |

主界面实际双终端布局应优先阅读 `MainWindow.qml`，不要仅依据文件名把 `EmbeddedTerminalPanel.qml` 当成当前主页终端的完整实现。

## 4. 保存可复现的开发记录

```bash
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
git submodule status --recursive
```

记录 Qt、MSVC、CMake、Python 版本以及 GStreamer、管理员启动、安装器等构建开关。已有未提交修改时先保存补丁及新增文件，再更新分支，避免覆盖。继续阅读[编译与运行](build.md)和[自定义功能扩展](custom.md)。
