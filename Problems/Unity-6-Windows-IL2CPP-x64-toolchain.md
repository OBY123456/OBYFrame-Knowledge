# Unity 6 Windows IL2CPP 报错找不到 x64 工具链

## 现象与定位

在 Windows 上把 Standalone 从 Mono 切换到 IL2CPP。编辑器能重编译，构建预检也通过，但构建 Windows x64 播放器时出现 `ToolchainNotFoundException` 和 `Could not set up a toolchain for Architecture x64`。

先看这条错误后面的检测结果。本例中 Unity 同时报告没有可用的 Visual Studio C++ 工具链、没有满足最低版本要求的 Windows SDK。对应编辑器已经安装 Windows Build Support (IL2CPP)。C# 编译和场景预检都不会完成原生 C++ 编译与链接，所以这两项通过后仍需实际构建。

## 排查和修复

1. 确认当前编辑器版本以及 Windows Build Support (IL2CPP) 模块。在 Player Settings 检查 Standalone 的有效后端，有自定义 Build Profile 时同时检查覆盖项。Android 的后端独立配置。通过资产包分发框架时，导入脚本需分别设置两个目标并回读，导出 Assets 不会带上源工程的 ProjectSettings。
2. 使用 `vswhere.exe -products * -requires Microsoft.VisualStudio.Component.VC.Tools.x86.x64 -property installationPath` 查询包含 x86/x64 C++ 工具的实例。`-products *` 可包括独立 Build Tools。核对 x64 的 `cl.exe` 和 `link.exe`。若缺失，安装受编辑器支持的 MSVC 组件。
3. 按构建错误中列出的要求核对 Windows SDK。本例中 Unity 6000.0.39f1 要求至少 10.0.19041.0。检查安装程序注册的 SDK 目录和版本，确认存在 Windows 头文件、UCRT、x64 的 `kernel32.lib` 和资源编译器 `rc.exe`。缺少时通过微软安装程序补齐桌面 C++ SDK 及依赖。使用自定义安装目录时也要确认 Unity 能找到它。
4. 若安装器出现 `0x80072EE2`，先检查下载连接。在本次验证中，使用同一版本的微软官方安装源补齐下载文件，核对安装程序签名和清单中的文件大小及校验值，安装完成后复查组件。不要通过修改 Unity 包缓存或手填虚假的 SDK 注册表路径来跳过检测。

## 验证与边界

- 本例使用 Unity 6000.0.39f1、Visual Studio 2022 Build Tools、MSVC 14.44 和 Windows SDK 10.0.26100.0。首次构建因工具链缺失失败，补齐工具后用同一编辑器重新构建，BuildReport 为 `StandaloneWindows64`、`Succeeded`、0 错误。上述版本是一组已验证的组合。其他版本以实际编辑器要求为准。
- 向全新目录出包，检查 EXE 和 `GameAssembly.dll` 的 PE 架构均为 AMD64，确认 `<产品名>_Data/il2cpp_data/Metadata/global-metadata.dat` 存在且非空。交付包排除 Unity 标记为不随程序分发的调试和备份目录，解压后重新验证文件并启动。
- 本次完成离线启动、Direct3D 11 初始化和正常退出检查。IL2CPP 出包只验证基础构建链。接入 HybridCLR 后，仍需单独验证 AOT 补充元数据、热更新程序集加载和实际更新流程。
