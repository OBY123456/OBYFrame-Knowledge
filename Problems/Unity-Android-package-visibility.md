# Unity Android 11 上已安装的应用无法按包名启动

## 适用条件和现象

Android 11（API 30）及以上，调用方的 `targetSdkVersion` 至少为 30。Unity 通过 Android `PackageManager.getLaunchIntentForPackage()` 获取另一应用的启动 Intent。目标应用已经安装，ADB 能解析桌面入口，Unity 中该方法却返回 `null`。部分项目会把这个空值记录为“未安装”。

## 原因和排查

1. 在同一 Android 用户下确认目标包已安装，并能解析 `MAIN/LAUNCHER` 入口。下方包名均为示例，`0` 应替换为被测应用所在的用户 ID。

   ```sh
   adb shell pm path --user 0 com.example.companion
   adb shell cmd package resolve-activity --brief --user 0 -a android.intent.action.MAIN -c android.intent.category.LAUNCHER -p com.example.companion
   ```

2. ADB shell 与 Unity 应用有不同的查询权限。ADB 能找到入口只能证明该入口可被 shell 解析。查看调用方最终 APK 的清单。在支持该诊断命令的设备上，可为调用方开启可见性日志，然后从应用界面走到实际调用点。例如启动逻辑位于第二个场景时，先点击入口按钮并等待该场景加载。检查 `AppsFilter` 是否记录了调用方查询目标包的 `BLOCKED`。

   ```sh
   adb shell cmd package log-visibility --enable com.example.game
   adb logcat -s AppsFilter:I ActivityTaskManager:I Unity:I
   ```

   抓取结束后用 `adb shell cmd package log-visibility --disable com.example.game` 恢复该包的诊断设置。若 ADB 也找不到入口，先核对包名、用户、应用启用状态和 Activity 声明。启动查询返回空值本身无法确定是包不可见、未安装，还是没有可用入口。参见 [桌面入口排查](../Compatibility/Unity-6-LDPlayer-launcher.md)。

## 修复

在实际参与 Unity Android 构建的应用清单中，将目标包加入 `<queries>`。该元素放在 `<manifest>` 直属层级，与 `<application>` 同级。Unity 工程可使用 `Assets/Plugins/Android/AndroidManifest.xml`，并以合并后的成品 APK 为准。目标包固定时，一条 `<package>` 声明就足以满足本例的查询。

```xml
<queries>
    <package android:name="com.example.companion" />
</queries>
```

## 验证与边界

- 重新构建 APK。用 `aapt dump xmltree game.apk AndroidManifest.xml` 核对最终清单中的目标包，再用 `adb install -r game.apk` 覆盖安装。
- 分别在目标进程已运行和完全停止时，从相同的界面入口触发跳转。核对 `ActivityTaskManager` 的 `START` 记录包含目标 Activity，来源 UID 与调用方应用一致。日志中不再出现针对该查询的 `BLOCKED`。应用自己打印“打开成功”以及直接用 ADB 启动目标 Activity，都无法验证这条调用链。
- 在 Unity 6、Android 11 实机及调用方 target SDK 35 的组合上，两种进程状态均通过。冷启动时确认了目标进程创建、后台服务运行和调用方恢复前台。外接交互设备的真实输入仍需单独验证。

参考 [Android 应用包可见性](https://developer.android.com/training/package-visibility) 和 [声明包可见性需求](https://developer.android.com/training/package-visibility/declaring)。
