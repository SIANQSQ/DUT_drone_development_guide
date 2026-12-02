# 软件安装

QSQ Groundcontrol 的安装形式取决于项目发布物：可能是 Windows 安装程序，也可能是含 Qt 依赖的便携目录。本地教程没有附带可执行程序；已有项目入口为 [QSQ Groundcontrol](https://qsqgc.qsq.cool/)，本次未能核实该站当前下载内容，所以不指定未经确认的版本号或下载文件名。

## 安装程序

取得团队提供的安装程序后，核对发布说明、适用系统架构与文件来源。关闭正在运行的旧版本，安装至目标目录后，从快捷方式启动。升级前记录串口、网络连接、视频端口和自定义任务配置，保留可回退的旧安装包。

如果是按本项目[打包教程](development/package.md)生成的 Inno Setup 安装包，主程序通常仍叫 `QGroundControl.exe`；安装目录和快捷方式名称由打包脚本决定，不应据此判断它与其他版本完全相同。

## 便携目录

完整解压后从目录内运行主程序。除 exe 外，还需保留其随附的 Qt DLL、`platforms`、QML、资源与其他运行时文件；只复制一个 exe 通常无法运行。不要把另一 Qt 版本的 DLL 随意混入该目录。

缺 `qwindows.dll` 或 Qt platform plugin 时，先检查部署目录是否完整；缺 MSVC 运行库时使用与构建工具链匹配的官方运行库。便携版是否支持视频还取决于构建时是否启用并部署 GStreamer。

## 没有安装包时

现有[编译与运行](development/build.md)和[打包与发行](development/package.md)讲述本地构建方法。先取得实际定制分支；只克隆官方 QGC 会得到上游功能，不能自动生成项目任务面板。

若当前目标是控制 Drone Task Controller，可先运行[Python 无人机控制台](../upper_machine/drone-console.md)，并用独立 QGC 连接飞控。这两种程序对应不同工程。

## 首次启动验收

先验证程序可离线启动和正常关闭，再连接飞控确认串口/UDP 链路；然后依[使用说明](use.md)单独测试 HTTP、遥测与视频。当前编译教程的示例使用 `QGC_ENABLE_GSTREAMER=OFF`，按此构建的版本不能作为视频显示成功的预期依据。

记录实际版本、源码提交、构建日期和视频开关，保存到[更新记录](changelog.md)所列字段中。安装成功不等于所有定制功能已验证。

