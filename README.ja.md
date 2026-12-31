<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <strong>日本語</strong> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<p align="center">
  <img src="docs/media/hero.svg" width="100%" alt="예안버스 — 紺色と琥珀色で表現した Android バス到着案内イラスト" />
</p>

<p align="center">
  <a href="https://github.com/homesweetlove/YeaAnBus-OpenSource/actions/workflows/android.yml"><img alt="Android CI" src="https://github.com/homesweetlove/YeaAnBus-OpenSource/actions/workflows/android.yml/badge.svg?branch=main" /></a>
  <img alt="Kotlin 2.0" src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" />
  <img alt="Android 8.0+ (API 26)" src="https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-3DDC84?style=flat-square&logo=android&logoColor=white" />
  <img alt="NAVER Maps SDK" src="https://img.shields.io/badge/NAVER%20Maps-SDK%203.23.3-03C75A?style=flat-square" />
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-E5A642?style=flat-square" /></a>
</p>

# 예안버스 (YeaAnBus) — 安東・醴泉のバス到着情報 Android アプリ

**YeaAnBus（예안버스）** は、安東・醴泉地域のバス停検索、バス到着情報、リアルタイムのバス位置を1つのアプリで確認できるオープンソースの Android バスアプリです。Kotlin と Jetpack Compose で作成し、安東 BIS、公共データポータルの TAGO バス API、NAVER Maps Android SDK を使用します。

韓国・安東および醴泉向けのオープンソース Android バス到着アプリです。停留所と路線の検索、到着時刻、NAVER 地図上のリアルタイムバス位置、お気に入り、ホーム画面ウィジェットに対応しています。

> **公開ソースコードについて:** このリポジトリは、個人の API キーと地図認証情報を除去したオープンソース公開版です。開発者は Android 実機でのアプリ動作と、実際の TAGO API 照会・データ実験を完了しています。ただし、この記録はすべての機器・OS の組み合わせに対する認証や、到着予測精度の保証を意味しません。リポジトリの SVG 画像は実際のアプリのスクリーンショットではなく機能紹介用のイラストであり、個人キーを含む APK は公開しません。

## Features

- **安東・醴泉の統合検索** — 地域を別々に選ばず、両地域の停留所と路線をまとめて検索します。近くの停留所も両地域を合わせて距離順に表示し、結果の行に地域名を表示します。
- **バス到着情報の照会** — 安東は安東 BIS を優先して照会し、リクエストが失敗すると TAGO に切り替えます。醴泉は本人の TAGO キーで照会します。
- **リアルタイムのバス位置** — 車両 GPS をもとに1次元 Kalman フィルタで速度を安定化し、道路形状がある場合は道路に沿って位置を補間して地図に表示します。
- **到着予測の補助** — API ETA がある場合はそのまま 70% 反映し、道路の残り距離・最近の速度・停留所停車時間に基づく推定を 30% 混合します。係数は現地補正前のヒューリスティックです。
- **NAVER 地図** — 地図タブで表示領域の停留所マーカーを表示し、停留所を押すと到着予定のバスを選べます。バスを選ぶと車両位置と路線の線を表示します。
- **お気に入り通勤ダッシュボード** — お気に入り最大 3 か所の到着予定バスをホームに表示します。最近の照会 12 件も保存します。
- **ホーム画面ウィジェット 3 種** — 透明背景の小型（1 か所）・中型（2 か所）・大型（3 か所）ウィジェットを提供し、ウィジェットごとに表示するお気に入り停留所を個別に設定します。
- **通勤リアルタイム表示** — ユーザーが開始すると、最大 1 時間、フォアグラウンドサービス通知でお気に入りの到着情報を更新します。通知はロック画面に公開表示されるよう設定されており、実際の表示は端末の通知設定に従います。
- **個人設定** — オーシャンブルー・フォレスト・ラベンダー・サンセットオレンジのテーマ、ライト/ダークモード、文字サイズ（標準・115%・130%）、データ節約、地図画面の常時点灯を提供します。
- **エラー状態の区別** — API エラー、未提供地域、運行終了による空の到着一覧をそれぞれ区別して案内します。

<p align="center">
  <img src="docs/media/arrival.svg" width="32%" alt="バス到着情報画面のイラスト" />
  <img src="docs/media/map.svg" width="32%" alt="NAVER 地図のバス位置イラスト" />
  <img src="docs/media/favorites.svg" width="32%" alt="お気に入りとウィジェットのイラスト" />
</p>
<p align="center"><sub>機能紹介用のイラストであり、実際のアプリ画面のキャプチャではありません。</sub></p>

## Architecture

```mermaid
flowchart LR
    UI["Compose UI<br/>ホーム · 検索 · 到着 · 地図 · ユーザー"] --> VM["BusViewModel<br/>StateFlow"]
    VM --> REPO["BusRepository<br/>キャッシュ · fallback"]
    REPO --> BIS["安東 BIS<br/>(キー不要)"]
    REPO --> TAGO["TAGO バス API<br/>(本人キー)"]
    REPO --> DB[("Room<br/>お気に入り · キャッシュ")]
    REPO --> ALG["algorithm<br/>Kalman · ETA · 更新周期"]
    ALG --> MAP["NAVER Maps SDK"]
    REPO --> W["ホーム画面ウィジェット<br/>WorkManager"]
    REPO --> C["通勤フォアグラウンドサービス"]
```

- 安東: BIS 優先、失敗時は TAGO で代替照会。醴泉: TAGO。
- 一方の地域の照会が失敗したり TAGO キーがなくても、もう一方の地域の結果は維持し、照会できなかった地域を案内します。
- リアルタイム照会間隔はバスの距離・ETA に応じて 3~30 秒に変わり、アクティブな画面でのみ照会します。

## Quickstart / Build

要件: Android Studio、Android SDK Platform 35、JDK 17 または 21、Android 8.0（API 26）以上の機器またはエミュレータ。

```sh
git clone https://github.com/homesweetlove/YeaAnBus-OpenSource.git
cd YeaAnBus-OpenSource
```

### TAGO API キーの設定

TAGO キーがなくてもビルドと安東 BIS の照会は可能です。醴泉の照会と TAGO 代替照会には、公共データポータルで承認された本人のキーが必要です。

1. `app/src/keyTemplate/java/kr/yeaan/bus/config/ApiKeys.kt` を `app/src/main/java/kr/yeaan/bus/config/ApiKeys.kt` にコピーします。
2. コピーしたファイルの `TAGO_API_KEY` に、本人の TAGO **Decoding** キーを入力します。
3. アプリをローカルでビルドします。

関連サービス: [TAGO バス停留所情報](https://www.data.go.kr/data/15098534/openapi.do) · [TAGO バス路線情報](https://www.data.go.kr/data/15098529/openapi.do) · [TAGO バス到着情報](https://www.data.go.kr/data/15098530/openapi.do) · [TAGO バス位置情報](https://www.data.go.kr/data/15098533/openapi.do)

### NAVER 地図の設定

地図機能を使うには、`local.properties` に本人の NAVER Maps Client ID を入れ、NAVER クラウドコンソールで Android パッケージ `kr.yeaan.bus` を登録します。

```properties
NAVER_MAP_CLIENT_ID=YOUR_NCP_KEY_ID_HERE
```

### ビルドとテスト

macOS/Linux:

```sh
chmod +x gradlew
./gradlew assembleDebug testDebugUnitTest lintDebug
```

Windows:

```powershell
.\gradlew.bat assembleDebug testDebugUnitTest lintDebug
```

- APK: `app/build/outputs/apk/debug/app-debug.apk`
- 単体テスト結果: `app/build/reports/tests/testDebugUnitTest/index.html`
- Lint 結果: `app/build/reports/lint-results-debug.html`

エミュレータ UI テストと実際の安東 BIS 照会テスト:

```powershell
.\gradlew.bat connectedDebugAndroidTest
.\gradlew.bat connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.liveBis=true"
```

## API キーと個人情報

- 開発者個人の API キーは公開リポジトリに含まれていません。現在の公開 `main` は、アプリ実行中にキーを入力する設定画面ではなく、ビルド前にローカルファイルへキーを入れる方式を使います。
- 個人の `ApiKeys.kt`、`local.properties`、署名キー（`.signing/`）、ビルド成果物は `.gitignore` で除外されます。
- アプリはユーザー端末から TAGO API に直接リクエストします。このプロジェクトが運用するサーバーへキーを送ったり収集したりしません。
- **APK に含まれる API キーは解析ツールで抽出される可能性があります。** 個人キーを入れてビルドした APK を公開または配布しないでください。
- キー漏えいが疑われる場合は、ファイルを削除するだけでなく、発行機関でキーを破棄または再発行してください。
- 端末の位置情報は、ユーザーがボタンを押したときに一度だけ要求し、サーバーへ別途送信したり DB に保存したりしません。

詳細は [セキュリティポリシー](SECURITY.md) と [技術ドキュメント](docs/TECHNICAL.md) を参照してください。

## Tech Stack

| 領域 | 使用技術 |
|---|---|
| 言語 | Kotlin 2.0.21 |
| UI | Jetpack Compose (BOM 2024.12.01), Material 3 |
| アーキテクチャ | MVVM, ViewModel, Coroutines / Flow |
| ネットワーク | Retrofit 2.11.0, OkHttp 4.12.0, Gson |
| ローカル保存 | Room 2.6.1 (KSP), SharedPreferences |
| バックグラウンド | WorkManager 2.10.0, Foreground Service |
| 地図 | NAVER Maps Android SDK 3.23.3 |
| データ | 安東 BIS, 公共データポータル TAGO バス API |
| ビルド | Gradle Kotlin DSL, AGP 8.7.3, compileSdk/targetSdk 35, minSdk 26 |
| テスト | JUnit 4, MockWebServer, Compose UI Test, Espresso |

## Repository Structure

```text
.
├── app/src/main/java/kr/yeaan/bus/
│   ├── algorithm/          GPS・速度フィルタ・地図投影・ETA・更新ポリシー
│   ├── data/
│   │   ├── local/          Room エンティティ・DAO・Database
│   │   ├── model/          プロバイダ非依存のドメインモデル
│   │   ├── remote/         Retrofit・BIS/TAGO 応答の解釈
│   │   └── repository/     優先照会・fallback・キャッシュ・保存
│   ├── location/           一回限りの位置取得
│   ├── notification/       通勤フォアグラウンドサービス・WorkManager
│   ├── ui/                 ViewModel・画面(Home/Search/Arrival/Map/User)・設定・テーマ
│   ├── widget/             ホーム画面ウィジェット 3 種・ウィジェット設定
│   └── MainActivity.kt     Compose エントリ・権限・ナビゲーション
├── app/src/keyTemplate/    キーなしの ApiKeys.kt テンプレート
├── app/src/test/           アルゴリズム・API・Repository の単体テスト
├── app/src/androidTest/    エミュレータ画面テスト
├── app/schemas/            Room スキーマ
├── docs/                   技術ドキュメント・検証記録・プロジェクト状態・イラスト
└── .github/workflows/      Android CI (assembleDebug, testDebugUnitTest, lintDebug)
```

## 検証および配布状況

- 開発者は Android 実機でアプリの動作を確認しました。
- 開発者は本人承認の TAGO キーを用いた実際の API 照会とデータ実験を完了しました。
- 自動テストおよび過去の検証記録は [検証記録](docs/VALIDATION.md) にまとめられています。
- 実機検証を完了したという事実は、すべてのメーカー・OS バージョンでの動作や ETA 誤差率を保証しません。公開されていない精度の数値は恣意的に主張しません。
- このリポジトリはソースコード公開版であり、個人キーを含むインストール用 APK は提供しません。

現在の公開版の範囲と既知の制限は [プロジェクト状態](docs/PROJECT_STATUS.md) を参照してください。

## ドキュメント

- [プロジェクト状態および公開範囲](docs/PROJECT_STATUS.md)
- [詳細技術ドキュメント](docs/TECHNICAL.md)
- [検証記録](docs/VALIDATION.md)
- [配布案内](docs/RELEASE.md)
- [セキュリティポリシー](SECURITY.md)
- [MIT ライセンス](LICENSE)

<p align="center"><sub>安東と醴泉のあいだの移動を少しでも楽に · オープンソースポートフォリオ</sub></p>
