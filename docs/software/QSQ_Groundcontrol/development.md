# 源码获取

源码入口已按开发步骤整理：

1. [源码获取与版本固定](development/get-source.md)：克隆 [QSQGroundControl 定制仓库](https://github.com/SIANQSQ/QSQGroundControl)，记录提交和子模块，阅读定制模块地图。
2. [编译与运行](development/build.md)：Windows MSVC、CMake 和 Ninja 构建流程。
3. [自定义功能扩展](development/custom.md)：对接 Drone Task Controller 的 HTTP、UDP 与视频接口。
4. [打包与发行](development/package.md)：部署 Qt 依赖并生成安装程序。

定制地面站使用独立的 `QSQGroundControl` 仓库；`Drone_Task_Controller/upper_machine` 是 Python 控制台。两者共用机载接口，开发时应分别固定客户端与机载端版本。

