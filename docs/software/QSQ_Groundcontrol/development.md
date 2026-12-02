# 源码获取

源码入口已按开发步骤整理：

1. [源码获取与版本固定](development/get-source.md)：取得官方上游与实际定制分支，记录提交和子模块。
2. [编译与运行](development/build.md)：Windows MSVC、CMake 和 Ninja 构建流程。
3. [自定义功能扩展](development/custom.md)：对接 Drone Task Controller 的 HTTP、UDP 与视频接口。
4. [打包与发行](development/package.md)：部署 Qt 依赖并生成安装程序。

当前 `Drone_Task_Controller` 不包含定制 QGC 工程；其中 `upper_machine` 是 Python 控制台。两者共用机载接口，但不是同一份客户端代码。

