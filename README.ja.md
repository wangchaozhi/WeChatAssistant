<div align="center">

<img src="app/src/main/res/mipmap-xxxhdpi/ic_launcher.png" width="96" height="96" alt="WeChatAssistant Logo" />

# WeChatAssistant

**ジェスチャー録画・OpenCV テンプレートマッチング・マルチモーダル Vision AI を備えた Android 自動化アシスタント。**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/WeChatAssistant?color=007aff&label=Release)](https://github.com/wangchaozhi/WeChatAssistant/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/WeChatAssistant?style=flat&color=f59e0b)](https://github.com/wangchaozhi/WeChatAssistant/stargazers)

[English](README.md) | [简体中文](README.zh-CN.md) | **日本語**

[最新版をダウンロード](https://github.com/wangchaozhi/WeChatAssistant/releases/latest)

</div>

**WeChatAssistant**（连点助手）は、Kotlin と Jetpack Compose で構築された root 不要の Android 自動化ツールです。フローティングオーバーレイによるジェスチャー録画・再生、スクリプトおよびノードグラフ編集、OpenCV テンプレートマッチング、スケジュール・WeChat 通知トリガー、さらに Qwen / ModelScope のマルチモーダル Vision AI 連携を組み合わせ、画面解析から自動操作・クリップボードコピーまでを一貫して行えます。

## 主な機能

- **root 不要のジェスチャー録画・自動再生**：フローティングオーバーレイ（`OverlayService` / `RecordOverlayView`）でタップ・スワイプ・長押しを記録し、`AccessibilityService.dispatchGesture()` で正確に再生します。
- **スクリプト & グラフエディタ**：リスト形式（`ScriptEditorScreen`）とノードグラフ形式（`GraphEditorScreen`）の両方でスクリプトを編集でき、ループ回数・再生速度・待機時間の設定やインポート/エクスポート（`ScriptTransfer`）に対応。
- **画面キャプチャ & OpenCV 画像認識**：`MediaProjection`（`CaptureForegroundService`）でスクリーンショットを取得し、OpenCV のテンプレートマッチングおよび領域差分検出（`TemplateMatchUseCase`、`RegionDiff`、`TemplateCropView`）で UI 要素の位置特定や画面変化を判定。
- **マルチモーダル Vision AI 連携**：スクリーンショットとカスタムプロンプトを Qwen-VL（`QwenRepository`）または ModelScope（`ModelScopeRepository`）へ送信し（`ScreenshotAiUseCase`、`AiTapUseCase`）、回答のクリップボード自動コピーや AI 履歴（`HistoryScreen`）の閲覧が可能。
- **自動トリガー**：スケジュール実行（`ScheduleTriggers`）や WeChat 通知リスナー（`WeChatNotificationListener`）により、条件に応じて自動でスクリプトを起動。
- **Wi-Fi ADB ペアリング & クイック設定タイル**：ワイヤレスデバッグのペアリング補助（`WifiAdbManager`、`AdbMdns`）、タッチ読み取り（`WifiAdbTouchReader`）、クイック設定タイル（`OpenAppTileService`）を搭載。
- **ローカル永続化 & パフォーマンス最適化**：Room + DataStore によるデータ管理と、Jetpack Baseline Profile（`baselineprofile`）による起動最適化を実装。

## 動作要件

- Android 8.0（API 26）以上（`minSdk = 26`、`targetSdk = 36`、`arm64-v8a`）
- ソースからのビルドには Android Studio および JDK 17 が必要

## ダウンロード

[Releases](https://github.com/wangchaozhi/WeChatAssistant/releases) から最新の APK をダウンロードしてください。

## ソースからのビルド

1. リポジトリをクローンします：

```bash
git clone https://github.com/wangchaozhi/WeChatAssistant.git
cd WeChatAssistant
```

2. （任意）`local.properties` にデフォルトの API キーを設定します（アプリ内の設定画面からも入力できます）：

```properties
QWEN_API_KEY=your_qwen_api_key
MODELSCOPE_API_KEY=your_modelscope_api_key
```

3. Gradle で APK をビルドします：

```bash
./gradlew assembleDebug
# リリースビルドの場合
./gradlew assembleRelease
```

## 使用する権限

- **ユーザー補助サービス（Accessibility Service）**：root 権限なしでタップやスワイプの自動再生を実行します。
- **他のアプリの上に重ねて表示（`SYSTEM_ALERT_WINDOW`）**：フローティング操作パネルおよび録画オーバーレイを表示します。
- **画面キャプチャ（フォアグラウンドサービス）**：テンプレートマッチングや Vision AI 解析用のスクリーンショット取得に使用します。
- **通知へのアクセス**：WeChat 通知を検知してスクリプトを自動起動するために使用します。
- **通知（`POST_NOTIFICATIONS`）**：フォアグラウンドサービスの維持および Wi-Fi ADB ペアリング通知の返信に使用します。

## ドキュメント

- アーキテクチャおよび技術設計ドキュメント：[`docs/auto_clicker_tech_design.md`](docs/auto_clicker_tech_design.md)
