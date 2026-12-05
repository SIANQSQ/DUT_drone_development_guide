# 使用 Ninja 编译自定义 QGroundControl (Windows)

本教程在 Windows 环境下使用 **Ninja** 与 MSVC 编译器 (`cl.exe`) 构建 [QSQGroundControl 定制仓库](https://github.com/SIANQSQ/QSQGroundControl)。先按[源码获取](get-source.md)固定版本，再选择构建方式。

!!! note "视频构建与最小构建"
    下方最小示例关闭 GStreamer，不能用于验证新版主页的 GStreamer 视频接收。要保留图传功能，应安装所选分支要求的视频依赖，并在独立构建目录启用 `QGC_ENABLE_GSTREAMER=ON`，完成部署后检查实际视频。内嵌终端按发布说明要求以管理员模式运行，正式构建保留 `QGC_WINDOWS_REQUIRE_ADMIN=ON`。

最小构建围绕以下命令展开：

```bash
cmake -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_C_COMPILER="cl.exe" -DCMAKE_CXX_COMPILER="cl.exe" -DQGC_ENABLE_GSTREAMER=OFF ..
ninja
```

---

## 前置准备

### 1. 安装必需工具
- **Visual Studio** (推荐 2019/2022)：安装时勾选“使用 C++ 的桌面开发”工作负载，以获得 MSVC 编译器 (`cl.exe`) 和 Windows SDK。
- **CMake**：本次核对的定制提交在根 `CMakeLists.txt` 中要求至少 3.25，并进一步读取项目构建配置；实际应满足所选提交报告的完整要求。
- **Ninja**：可从 [GitHub Releases](https://github.com/ninja-build/ninja/releases) 下载 `ninja-win.zip`，解压后将 `ninja.exe` 放入某个 PATH 目录（例如 `C:\Windows` 或 CMake 的 bin 目录）。
- **Git**：用于克隆 QGC 源码。

### 2. 获取 QGC 源码
打开命令提示符 (或 PowerShell)，克隆仓库并进入目录：
```bash
git clone --recursive https://github.com/SIANQSQ/QSQGroundControl.git
cd QSQGroundControl
```
复现特定版本时按[源码获取](get-source.md)检出已记录提交，不要直接套用上游示例标签。更新子模块：
```bash
git submodule update --init --recursive
```

### 3. 配置 MSVC 环境
**关键**：需要在能调用 `cl.exe` 的环境下执行 CMake。打开 **“x64 Native Tools Command Prompt for VS 2022”**（或对应版本），它会自动设置 MSVC 编译器和相关库的路径。  
如果使用普通命令提示符，也可以手动运行 `vcvarsall.bat x64`，例如：
```bash
"C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvarsall.bat" x64
```

---

## 配置 CMake（生成 Ninja 构建文件）

确保位于 QGC 源码根目录。推荐使用**独立构建目录**（如 `build`）保持源码整洁：
```bash
mkdir build
cd build
```

执行以下 CMake 配置命令，该命令将：
- 指定生成器为 Ninja (`-G Ninja`)
- 设置构建类型为 Release
- 强制使用 MSVC 编译器 (`cl.exe`)
- 关闭 GStreamer 支持，避免依赖 GStreamer 库

```bash
cmake -G Ninja ^
      -DCMAKE_BUILD_TYPE=Release ^
      -DCMAKE_C_COMPILER="cl.exe" ^
      -DCMAKE_CXX_COMPILER="cl.exe" ^
      -DQGC_ENABLE_GSTREAMER=OFF ^
      ..
```

> **说明**  
> `-DCMAKE_C_COMPILER="cl.exe"` 和 `-DCMAKE_CXX_COMPILER="cl.exe"` 通常非必须（若在 Native Tools 终端中 CMake 会自动检测），但显式指定可避免环境混乱导致调用了 MinGW 或其他编译器。  
> `-DQGC_ENABLE_GSTREAMER=OFF` 禁用视频流功能，可加快编译并减少运行时依赖。  
> 行末的 `..` 表示上级目录（即源码根目录）的 CMakeLists.txt。

如果 CMake 配置成功，你会看到 `-- Build files have been written to: .../build` 类似信息。若有缺失依赖（如 Qt），请参考下文“常见问题”解决。

---

## 编译 QGC

生成构建文件后，直接使用 Ninja 编译（在 `build` 目录下）：
```bash
ninja
```
Ninja 会并行编译所有目标。如需指定并行任务数，可加 `-j N`（例如 `ninja -j 8`），但通常默认会根据 CPU 核心数自动优化。

编译完成后，在 `build` 目录下会生成 `qgroundcontrol.exe`（或 `staging` 子目录中，取决于 QGC 版本）。你可以双击运行测试。

---

## 构建 Release 安装程序

如果当前 QGC 源码提供了 `tools/configure.py`，建议通过该脚本配置正式发布构建。以下命令使用独立的 `build-release` 目录，不会与前面的日常开发构建混用。

### 1. 首次安装 NSIS

NSIS 用于生成 Windows 安装程序，只需安装一次：

```powershell
winget install NSIS.NSIS
```

安装完成后，建议重新打开终端，确保 CMake 能找到 NSIS。

### 2. 配置 Release 构建

在 QGC 源码根目录打开 PowerShell，然后执行：

```powershell
python .\tools\configure.py `
  -B .\build-release `
  --release `
  --qt-root 'C:\Qt\6.11.1\msvc2022_64'
```

如果需要明确使用 Python 3.14，可以将第一行改为：

```powershell
py -3.14 .\tools\configure.py `
  -B .\build-release `
  --release `
  --qt-root 'C:\Qt\6.11.1\msvc2022_64'
```

> 请根据本机实际安装位置修改 `--qt-root`。Qt 套件必须与 MSVC 架构匹配，例如这里使用的是 64 位 `msvc2022_64`。

### 3. 编译并生成安装程序

```powershell
cmake --build .\build-release --config Release --parallel
cmake --install .\build-release --config Release
```

`cmake --build` 负责完成 Release 编译，`cmake --install` 会部署所需运行时文件，并在启用安装器的情况下生成 NSIS 安装程序。最终输出位置由项目的安装规则决定，可在命令输出或 `build-release` 目录中确认。

---

## 构建便携版（不生成安装程序）

如果只需要部署后可直接运行的文件，而不需要 NSIS 安装程序，可关闭 `QGC_BUILD_INSTALLER`。下面的命令适用于 **CMD**：

```batch
cd /d D:\qgc

py -3.14 tools\configure.py -B build-release-portable --release --qt-root "C:\Qt\6.11.1\msvc2022_64" -- -DQGC_BUILD_INSTALLER=OFF -DQGC_WINDOWS_REQUIRE_ADMIN=ON

cmake --build build-release-portable --config Release --parallel
cmake --install build-release-portable --config Release
```

参数说明：

- `build-release-portable`：使用独立目录保存便携版构建结果。
- `--`：其后的参数会直接传递给 CMake。
- `-DQGC_BUILD_INSTALLER=OFF`：不生成安装程序。
- `-DQGC_WINDOWS_REQUIRE_ADMIN=ON`：程序运行时请求管理员权限；如果不需要，可改为 `OFF`。

如果使用 PowerShell，请将切换目录的命令改为：

```powershell
Set-Location D:\qgc
```

> `cd /d` 是 CMD 语法；PowerShell 不需要 `/d`。同样，CMD 使用 `^` 续行，而 PowerShell 使用反引号 `` ` `` 续行，请勿混用。

---

## 额外说明与常见问题

### 1. 必须使用 MSVC 编译器？
QGC 在 Windows 上仅官方支持 MSVC（Visual Studio 编译器）。`cl.exe` 是 MSVC 的 C/C++ 编译器驱动。若你配置了 MinGW，必须通过上述选项强制指定为 `cl.exe`，否则 CMake 可能选择错误编译器。

### 2. 缺少 Qt 依赖
QGC 依赖 Qt 库。最简单的办法是通过 QGC 官方提供的 **预编译 Qt 包**（或自行编译 Qt for MSVC）。  
Qt 版本须匹配当前源码的依赖检查，不应套用旧版 Qt 5 配置。可通过 `tools/configure.py --qt-root` 指定当前 Qt 6 MSVC 套件，或在 CMake 中使用实际安装路径，例如：
```bash
cmake ... -DCMAKE_PREFIX_PATH=C:\Qt\6.11.1\msvc2022_64
```
详细 Qt 安装说明请参考 [QGC 构建文档](https://docs.qgroundcontrol.com/master/en/qgc-dev-guide/build/build_windows.html)。

### 3. GStreamer 的作用
GStreamer 用于视频流接收（如 RTSP、UDP H.264）。关闭后仍可执行导航、遥测和参数配置，但不能使用 GStreamer 解码；其他视频后端是否可用取决于当前分支与部署依赖，应实际验证。为复现本教程介绍的图传配置，优先保留项目发布版本所用的视频后端。

### 4. 清理与重新配置
若要完全重新编译，只需删除 `build` 文件夹，再重复上述步骤：
```bash
rmdir /s /q build
mkdir build && cd build
cmake -G Ninja ... ..
ninja
```
Ninja 的增量编译很可靠，简单修改源码后直接 `ninja` 即可。

### 5. Debug 版本
将 `-DCMAKE_BUILD_TYPE=Release` 改为 `Debug` 即可生成带调试信息的版本。

---

## 总结
通过 Ninja 配合 MSVC 编译 QGC 的关键步骤：

1. 在正确配置的 MSVC 环境中打开终端。
2. 使用 CMake 指定 Ninja 生成器、编译器类型，并根据需要关闭 GStreamer。
3. 执行 `ninja` 完成编译。
4. 正式发布时使用 `tools/configure.py` 创建独立 Release 构建，再通过 `cmake --install` 部署运行时文件或生成安装程序。

这种方式相较于 Visual Studio 工程，**命令行更轻量，构建速度更快**，非常适合持续集成和快速迭代开发。祝你编译顺利！

# 总结：笔者使用的构建方式
```bash
cd /d D:\qgc

py -3.14 tools\configure.py -B build-release-portable --release --qt-root "C:\Qt\6.11.1\msvc2022_64" -- -DQGC_BUILD_INSTALLER=OFF -DQGC_WINDOWS_REQUIRE_ADMIN=ON

cmake --build build-release-portable --config Release --parallel
cmake --install build-release-portable --config Release
```
