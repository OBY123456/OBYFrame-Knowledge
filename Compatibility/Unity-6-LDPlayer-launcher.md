# Unity 6 Android 在雷电安装后没有桌面入口

## 症状

模拟器界面停留在“正在安装”或不出现应用图标。先用 adb shell pm path 加包名确认系统是否已安装，再用 adb shell cmd package resolve-activity 查询 MAIN 和 LAUNCHER。将安装失败、安装后无入口和启动后崩溃分开排查。

## 原因与修复

本例中系统已安装 APK，但最终 AndroidManifest.xml 把唯一的桌面入口 UnityPlayerActivity 标记为 android:enabled=false。框架自定义清单声明 Activity，项目的 Application Entry Point 选了 GameActivity。

用 aapt dump xmltree 检查成品 APK 的入口。将框架的 Application Entry Point 与自定义清单对齐，重新出包。构建前可校验两者是否一致。这里调整 ARMv7 或 ARM64 无法修复被禁用的入口。

## 验证与适用范围

在 Unity 6000.0.39f1 和 6000.7.0f1 各生成一份 Android APK。两份 APK 在雷电 Android 14 上均通过 adb install -r --streaming 安装，且都能解析到 UnityPlayerActivity。验证覆盖安装和桌面入口。

在该实例里，ADB 推送安装另报 Failed to restorecon，流式安装通过。遇到这个错误时先查看设备日志，区分安装传输方式和 APK 自身的问题。
