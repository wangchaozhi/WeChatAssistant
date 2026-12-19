<div align="center">

<img src="app/src/main/res/mipmap-xxxhdpi/ic_launcher.png" width="96" height="96" alt="WeChatAssistant Logo" />

# WeChatAssistant

**An Android automation & auto-clicker assistant with gesture recording, OpenCV template matching, and Vision AI.**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/WeChatAssistant?color=007aff&label=Release)](https://github.com/wangchaozhi/WeChatAssistant/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/WeChatAssistant?style=flat&color=f59e0b)](https://github.com/wangchaozhi/WeChatAssistant/stargazers)

**English** | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

[Download Latest](https://github.com/wangchaozhi/WeChatAssistant/releases/latest)

</div>

**WeChatAssistant** (连点助手) is a root-free Android automation tool written in Kotlin and Jetpack Compose. It combines floating-overlay gesture recording and playback, visual script and node-graph editing, OpenCV template matching, scheduled and WeChat notification triggers, and multimodal Vision AI (Qwen / ModelScope) for screen understanding and clipboard automation.

## Features

- **Root-Free Gesture Recording & Playback**: Record taps, swipes, and long-presses via a floating overlay (`OverlayService` / `RecordOverlayView`) and replay them with `AccessibilityService.dispatchGesture()`.
- **Visual Script & Graph Editor**: Manage automation scripts in both linear (`ScriptEditorScreen`) and node-graph (`GraphEditorScreen`) editors, with configurable loops, speed, delays, and script import/export (`ScriptTransfer`).
- **Screen Capture & Template Matching**: Capture the screen on demand using `MediaProjection` (`CaptureForegroundService`) and locate UI elements or detect screen changes via OpenCV template matching and region diff (`TemplateMatchUseCase`, `RegionDiff`, `TemplateCropView`).
- **Multimodal Vision AI Integration**: Send screenshots with custom prompts to Qwen-VL (`QwenRepository`) or ModelScope (`ModelScopeRepository`) models (`ScreenshotAiUseCase`, `AiTapUseCase`), automatically copy responses to the clipboard, and browse past results in AI History (`HistoryScreen`).
- **Automated Triggers**: Launch scripts automatically via scheduled triggers (`ScheduleTriggers`) or incoming WeChat notifications (`WeChatNotificationListener`).
- **Wi-Fi ADB & Quick Settings Tile**: Built-in Wi-Fi ADB pairing helper (`WifiAdbManager`, `AdbMdns`) with touch reader support (`WifiAdbTouchReader`) and a Quick Settings tile (`OpenAppTileService`).
- **Local Persistence & Performance**: Powered by Room, DataStore, and Jetpack Baseline Profiles (`baselineprofile`).

## Requirements

- Android 8.0 (API 26) or higher (`minSdk = 26`, `targetSdk = 36`, `arm64-v8a`)
- Android Studio / JDK 17 for building from source

## Download

Download the latest signed APK from [Releases](https://github.com/wangchaozhi/WeChatAssistant/releases).

## Building from Source

1. Clone the repository:

```bash
git clone https://github.com/wangchaozhi/WeChatAssistant.git
cd WeChatAssistant
```

2. (Optional) Configure default API keys in `local.properties` (can also be configured in the in-app Settings screen):

```properties
QWEN_API_KEY=your_qwen_api_key
MODELSCOPE_API_KEY=your_modelscope_api_key
```

3. Build the APK with Gradle:

```bash
./gradlew assembleDebug
# or for release build
./gradlew assembleRelease
```

## Permissions Used

- **Accessibility Service**: Executes recorded taps, swipes, and automated gestures without root.
- **Display Over Other Apps (`SYSTEM_ALERT_WINDOW`)**: Renders the floating control panel and gesture recording overlay.
- **Media Projection (Foreground Service)**: Captures screenshots during script playback or AI analysis.
- **Notification Listener**: Enables triggering scripts from incoming WeChat notifications.
- **Notifications (`POST_NOTIFICATIONS`)**: Keeps foreground services active and supports Wi-Fi ADB pairing notifications.

## Documentation

- Architecture and technical design notes: [`docs/auto_clicker_tech_design.md`](docs/auto_clicker_tech_design.md)
