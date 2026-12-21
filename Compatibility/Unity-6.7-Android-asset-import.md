# Unity 6.7 Android 资产包导入和构建

## 首次导入时缺少编译依赖

Unity 的资产包不携带 UPM 项目清单。完整框架可能引用目标模板没有安装的模块。编译失败时，需要先编译的导入脚本无法安装这些依赖。

根据第一条 CS0246、CS1069 或 CS0012 定位包名。关闭目标工程，备份项目清单，只补齐缺失项，由 UPM 解析依赖。保留已经安装的版本。验证时使用干净模板，避免已有工程的依赖掩盖问题。DOTween 的 2D 刚体扩展也需要 Physics 2D 模块。

## Android 构建取消

编辑器编译可通过，但 Android 构建会检查 Active Input Handling。日志出现 Both 相关取消提示时，检查运行时代码和场景输入模块后选定一种后端。依赖传统 Input API 的场景可使用 Input Manager (Old) 和 Standalone Input Module。切换平台后重新核对配置。

## 验收

在源版本修改并重新导出，在隔离的目标版本工程中导入。核对依赖、场景顺序和输入后端。运行实际 Player 构建，查看 BuildReport，并检查 APK 内包含目标 ABI 的原生库。没有连接设备时，将实机触摸验证保留为待验收。

工程源码和提交留在工程仓库。这份记录只保存可跨项目复用的排查方法。

## 切换输入模式后，编辑器和播放器序列化字段不一致

Unity 6.0 的 URP 构建可能报 DebugActionDesc 字段不一致。若编辑器声明 buttonAction，而 Android Player 声明 axisTrigger，分别检查编辑器编译时的输入系统宏和 Player Settings 的有效值。切换输入后，在编辑器和 Player 都使用同一个后端，再执行构建。仅修改序列化设置可能需要重启编辑器。

构建工具可在开始前检查 ENABLE_INPUT_SYSTEM 与 ENABLE_LEGACY_INPUT_MANAGER，发现配置和编辑器状态不一致时阻止构建并提示重启。验证需覆盖切换前、切换后和实际生成 APK。
