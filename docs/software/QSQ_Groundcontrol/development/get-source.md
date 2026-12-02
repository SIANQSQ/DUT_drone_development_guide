# 源码获取与版本固定

先区分两个仓库：`Drone_Task_Controller` 包含机载 ROS 与 Python 控制台；QGroundControl 是 Qt/C++/QML 地面站。QSQ Groundcontrol 需要其实际定制仓库或补丁，不能从机载包生成。

## 官方上游

用于建立基线的命令：

```bash
git clone --recursive https://github.com/mavlink/qgroundcontrol.git
cd qgroundcontrol
git rev-parse HEAD
git submodule status --recursive
```

需要复现旧构建时应检出项目实际使用的 tag 或提交，再更新子模块，而不是直接套用 master 的最新依赖。不同上游版本可能使用不同构建要求，Qt 和 MSVC 版本以所选分支文档为准。

## 取得项目定制部分

本地资料只有地面站编译和打包教程，没有明确的定制仓库地址和基线提交。应从团队保存的地面站工程、Git 远端或源码归档获取，不把 `SIANQSQ/Drone_Task_Controller` 当成 QGC 的 fork。

在已有地面站工程中可用以下只读命令确认来源：

```bash
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
git submodule status --recursive
```

有未提交修改时保存其补丁和新增文件，并记录上游基线；不要直接执行 reset 或覆盖目录。若只有 exe，无法据此可靠还原 C++/QML 定制源码。

## 用什么判断资料齐全

完整记录应能回答：基于哪个上游提交、定制源文件在哪里、CMake 如何加入目标、QML 资源如何注册、GStreamer 是否启用、与哪个机载版本联调通过。现阶段可核实的服务端协议见[自定义功能扩展](custom.md)，实际客户端文件位置需以取得的工程为准。

上游采用插件和资源覆盖等机制组织定制，参考 [Custom Builds 官方说明](https://docs.qgroundcontrol.com/master/en/qgc-dev-guide/custom_build/custom_build.html)；实际集成应沿用所选分支提供的扩展方式。取得源码后继续[编译与运行](build.md)。
