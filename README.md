<div align="center">

<img src="app/src/main/res/mipmap-xxxhdpi/ic_launcher.png" width="96" height="96" alt="WeChatAssistant Logo" />

# WeChatAssistant（连点助手）

**基于 Kotlin 与 Jetpack Compose 的 Android 自动化连点与视觉 AI 辅助工具。**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/WeChatAssistant?color=007aff&label=Release)](https://github.com/wangchaozhi/WeChatAssistant/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/WeChatAssistant?style=flat&color=f59e0b)](https://github.com/wangchaozhi/WeChatAssistant/stargazers)

**简体中文** | [English](README.en.md) | [日本語](README.ja.md)

[下载最新版](https://github.com/wangchaozhi/WeChatAssistant/releases/latest)

</div>

**WeChatAssistant（连点助手）** 是一款使用 Kotlin 与 Jetpack Compose 编写的免 Root Android 自动化辅助工具。它将悬浮窗手势录制与回放、脚本与流程图可视化编辑、OpenCV 模板匹配、定时与微信通知自动触发，以及多模态视觉 AI（千问 / ModelScope）结合在一起，支持截屏识别、AI 点击与结果自动写入剪贴板。

## 核心功能

- **免 Root 手势录制与自动回放**：通过悬浮覆盖层（`OverlayService` / `RecordOverlayView`）录制点击、滑动与长按操作，并基于无障碍服务 `AccessibilityService.dispatchGesture()` 自动回放。
- **脚本与流程图编辑器**：支持列表式脚本编辑（`ScriptEditorScreen`）和节点图编辑（`GraphEditorScreen`），可自定义循环次数、回放速度与延迟，并支持脚本导入/导出（`ScriptTransfer`）。
- **屏幕截图与 OpenCV 图像匹配**：基于 `MediaProjection`（`CaptureForegroundService`）实时截屏，结合 OpenCV 模板匹配与区域差异检测（`TemplateMatchUseCase`、`RegionDiff`、`TemplateCropView`）实现按图找点与画面变化判定。
- **多模态视觉 AI 集成**：支持接入阿里云千问（`QwenRepository`）与 ModelScope（`ModelScopeRepository`）多模态模型（`ScreenshotAiUseCase`、`AiTapUseCase`），可自定义 Prompt 分析屏幕内容或辅助点击，自动将结果写入系统剪贴板并保存 AI 历史记录（`HistoryScreen`）。
- **自动化触发器**：支持定时触发（`ScheduleTriggers`）以及微信通知监听触发（`WeChatNotificationListener`），自动拉起并执行指定脚本。
- **Wi-Fi ADB 配对与快捷磁贴**：内置无线调试配对助手（`WifiAdbManager`、`AdbMdns`）、触摸读取支持（`WifiAdbTouchReader`）以及系统下拉快捷开关（`OpenAppTileService`）。
- **本地存储与性能优化**：采用 Room + DataStore 持久化数据，并集成 Jetpack Baseline Profile（`baselineprofile`）优化冷启动性能。

## 环境要求

- Android 8.0（API 26）及以上设备（`minSdk = 26`，`targetSdk = 36`，`arm64-v8a`）
- 从源码构建需安装 Android Studio 与 JDK 17

## 下载安装

前往 [Releases](https://github.com/wangchaozhi/WeChatAssistant/releases) 下载最新 APK 安装包。

## 从源码构建

1. 克隆仓库：

```bash
git clone https://github.com/wangchaozhi/WeChatAssistant.git
cd WeChatAssistant
```

2. （可选）在根目录 `local.properties` 中配置默认 API Key（也可以在应用内设置页面直接填写）：

```properties
QWEN_API_KEY=your_qwen_api_key
MODELSCOPE_API_KEY=your_modelscope_api_key
```

3. 使用 Gradle 编译 APK：

```bash
./gradlew assembleDebug
# 或编译 Release 包
./gradlew assembleRelease
```

## 权限说明

- **无障碍服务**：免 Root 执行录制的点击、滑动及脚本回放手势。
- **悬浮窗权限（`SYSTEM_ALERT_WINDOW`）**：显示悬浮控制面板与录制覆盖层。
- **屏幕录制 / 截图（前台服务）**：用于脚本执行过程中的模板匹配与视觉 AI 截屏。
- **通知使用权**：用于监听微信通知并触发对应自动化脚本。
- **通知权限（`POST_NOTIFICATIONS`）**：保持前台服务稳定运行并支持 Wi-Fi ADB 配对码快捷回复。

## 技术文档

- 架构与详细技术设计文档：[`docs/auto_clicker_tech_design.md`](docs/auto_clicker_tech_design.md)
