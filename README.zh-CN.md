<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <strong>简体中文</strong> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<p align="center">
  <img src="docs/media/hero.svg" width="100%" alt="예안버스 — 以藏青色与琥珀色表现的 Android 公交到站信息插图" />
</p>

<p align="center">
  <a href="https://github.com/homesweetlove/YeaAnBus-OpenSource/actions/workflows/android.yml"><img alt="Android CI" src="https://github.com/homesweetlove/YeaAnBus-OpenSource/actions/workflows/android.yml/badge.svg?branch=main" /></a>
  <img alt="Kotlin 2.0" src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" />
  <img alt="Android 8.0+ (API 26)" src="https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-3DDC84?style=flat-square&logo=android&logoColor=white" />
  <img alt="NAVER Maps SDK" src="https://img.shields.io/badge/NAVER%20Maps-SDK%203.23.3-03C75A?style=flat-square" />
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-E5A642?style=flat-square" /></a>
</p>

# 예안버스 (YeaAnBus) — 安东·醴泉公交到站信息 Android 应用

**YeaAnBus（예안버스）** 是一款开源 Android 公交应用，可在同一应用中查询安东·醴泉地区的公交站点、公交到站信息和实时公交位置。应用使用 Kotlin 与 Jetpack Compose 开发，并使用安东 BIS、公共数据门户 TAGO 公交 API 以及 NAVER Maps Android SDK。

面向韩国安东与醴泉的开源 Android 公交到站应用：站点与线路搜索、到站时间、NAVER 地图上的实时公交位置、收藏以及主屏幕小组件。

> **公开源代码说明：** 本仓库是已移除个人 API 密钥和地图认证信息的开源公开版本。开发者已完成 Android 真机上的应用运行，以及实际 TAGO API 查询与数据实验。但该记录并不意味着对所有设备·操作系统组合的认证，也不保证到站预测准确度。仓库中的 SVG 图像是功能介绍用插图，并非实际应用截图；包含个人密钥的 APK 不予公开。

## Features

- **安东·醴泉联合搜索** — 无需单独选择地区，即可同时搜索两个地区的站点与线路。附近站点也会合并两个地区并按距离排序显示，并在结果行中显示地区名称。
- **公交到站信息查询** — 安东优先查询安东 BIS，请求失败时回退到 TAGO。醴泉使用本人的 TAGO 密钥查询。
- **实时公交位置** — 基于车辆 GPS，用一维 Kalman 滤波器稳定速度；若有道路形状，则沿道路插值位置并显示在地图上。
- **到站预测辅助** — 若有 API ETA，则按 70% 原样采用，并将基于道路剩余距离、近期速度和站点停靠时间的估计按 30% 混合。系数是现场校准前的启发式值。
- **NAVER 地图** — 地图标签页显示可见区域内的站点标记，点击站点后可选择即将到站的公交。选择公交后会显示车辆位置和线路。
- **收藏通勤仪表盘** — 在首页显示最多 3 个收藏站点的即将到站公交。同时保存最近 12 次查询。
- **3 种主屏幕小组件** — 提供透明背景的小型（1 处）、中型（2 处）、大型（3 处）小组件，并可分别为每个小组件设置要显示的收藏站点。
- **通勤实时查看** — 用户启动后，最多 1 小时内通过前台服务通知更新收藏到站信息。通知被设置为在锁屏上公开显示，实际展示遵循手机的通知设置。
- **个人设置** — 提供海洋蓝、森林、薰衣草、日落橙主题，浅色/深色模式，字体大小（默认、115%、130%），流量节省，以及保持地图屏幕常亮。
- **错误状态区分** — 分别提示 API 错误、未提供服务的地区，以及因运营结束导致的空到站列表。

<p align="center">
  <img src="docs/media/arrival.svg" width="32%" alt="公交到站信息界面插图" />
  <img src="docs/media/map.svg" width="32%" alt="NAVER 地图公交位置插图" />
  <img src="docs/media/favorites.svg" width="32%" alt="收藏与小组件插图" />
</p>
<p align="center"><sub>以上为功能介绍用插图，并非实际应用界面截图。</sub></p>

## Architecture

```mermaid
flowchart LR
    UI["Compose UI<br/>首页 · 搜索 · 到站 · 地图 · 用户"] --> VM["BusViewModel<br/>StateFlow"]
    VM --> REPO["BusRepository<br/>缓存 · fallback"]
    REPO --> BIS["安东 BIS<br/>(无需密钥)"]
    REPO --> TAGO["TAGO 公交 API<br/>(本人密钥)"]
    REPO --> DB[("Room<br/>收藏 · 缓存")]
    REPO --> ALG["algorithm<br/>Kalman · ETA · 刷新周期"]
    ALG --> MAP["NAVER Maps SDK"]
    REPO --> W["主屏幕小组件<br/>WorkManager"]
    REPO --> C["通勤前台服务"]
```

- 安东：优先 BIS，失败时回退到 TAGO。醴泉：TAGO。
- 即使某一地区查询失败或没有 TAGO 密钥，也会保留另一地区的结果，并提示未能查询的地区。
- 实时查询间隔会根据公交距离和 ETA 在 3～30 秒之间变化，并且仅在活动界面查询。

## Quickstart / Build

要求：Android Studio、Android SDK Platform 35、JDK 17 或 21，以及 Android 8.0（API 26）及以上的设备或模拟器。

```sh
git clone https://github.com/homesweetlove/YeaAnBus-OpenSource.git
cd YeaAnBus-OpenSource
```

### TAGO API 密钥设置

即使没有 TAGO 密钥，也可以构建应用并查询安东 BIS。醴泉查询和 TAGO 回退查询需要在公共数据门户获批的本人密钥。

1. 将 `app/src/keyTemplate/java/kr/yeaan/bus/config/ApiKeys.kt` 复制为 `app/src/main/java/kr/yeaan/bus/config/ApiKeys.kt`。
2. 在复制后的文件中，将本人的 TAGO **Decoding** 密钥填入 `TAGO_API_KEY`。
3. 在本地构建应用。

相关服务：[TAGO 公交站点信息](https://www.data.go.kr/data/15098534/openapi.do) · [TAGO 公交线路信息](https://www.data.go.kr/data/15098529/openapi.do) · [TAGO 公交到站信息](https://www.data.go.kr/data/15098530/openapi.do) · [TAGO 公交位置信息](https://www.data.go.kr/data/15098533/openapi.do)

### NAVER 地图设置

要使用地图功能，请在 `local.properties` 中填入本人的 NAVER Maps Client ID，并在 NAVER 云控制台注册 Android 软件包 `kr.yeaan.bus`。

```properties
NAVER_MAP_CLIENT_ID=YOUR_NCP_KEY_ID_HERE
```

### 构建与测试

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
- 单元测试结果: `app/build/reports/tests/testDebugUnitTest/index.html`
- Lint 结果: `app/build/reports/lint-results-debug.html`

模拟器 UI 测试和实际安东 BIS 查询测试：

```powershell
.\gradlew.bat connectedDebugAndroidTest
.\gradlew.bat connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.liveBis=true"
```

## API 密钥与隐私

- 开发者个人的 API 密钥未包含在公开仓库中。当前公开的 `main` 使用在构建前将密钥写入本地文件的方式，而不是在应用运行时输入密钥的设置界面。
- 个人 `ApiKeys.kt`、`local.properties`、签名密钥（`.signing/`）以及构建产物由 `.gitignore` 排除。
- 应用从用户设备直接请求 TAGO API。不会将密钥发送到或收集到本项目运营的服务器。
- **包含在 APK 中的 API 密钥可能被分析工具提取。** 请勿公开或分发使用个人密钥构建的 APK。
- 若怀疑密钥泄露，请不要只删除文件，而应向发放机构作废或重新申请密钥。
- 设备位置仅在用户按下按钮时请求一次，不会另行发送到服务器或保存到数据库。

详情请参阅 [安全策略](SECURITY.md) 和 [技术文档](docs/TECHNICAL.md)。

## Tech Stack

| 领域 | 使用技术 |
|---|---|
| 语言 | Kotlin 2.0.21 |
| UI | Jetpack Compose (BOM 2024.12.01), Material 3 |
| 架构 | MVVM, ViewModel, Coroutines / Flow |
| 网络 | Retrofit 2.11.0, OkHttp 4.12.0, Gson |
| 本地存储 | Room 2.6.1 (KSP), SharedPreferences |
| 后台 | WorkManager 2.10.0, Foreground Service |
| 地图 | NAVER Maps Android SDK 3.23.3 |
| 数据 | 安东 BIS, 公共数据门户 TAGO 公交 API |
| 构建 | Gradle Kotlin DSL, AGP 8.7.3, compileSdk/targetSdk 35, minSdk 26 |
| 测试 | JUnit 4, MockWebServer, Compose UI Test, Espresso |

## Repository Structure

```text
.
├── app/src/main/java/kr/yeaan/bus/
│   ├── algorithm/          GPS、速度滤波、地图投影、ETA、刷新策略
│   ├── data/
│   │   ├── local/          Room 实体、DAO、Database
│   │   ├── model/          与提供方无关的领域模型
│   │   ├── remote/         Retrofit、BIS/TAGO 响应解析
│   │   └── repository/     优先查询、fallback、缓存、存储
│   ├── location/           一次性位置获取
│   ├── notification/       通勤前台服务、WorkManager
│   ├── ui/                 ViewModel、界面(Home/Search/Arrival/Map/User)、设置、主题
│   ├── widget/             3 种主屏幕小组件、小组件设置
│   └── MainActivity.kt     Compose 入口、权限、导航
├── app/src/keyTemplate/    不含密钥的 ApiKeys.kt 模板
├── app/src/test/           算法、API、Repository 单元测试
├── app/src/androidTest/    模拟器界面测试
├── app/schemas/            Room 架构
├── docs/                   技术文档、验证记录、项目状态、插图
└── .github/workflows/      Android CI (assembleDebug, testDebugUnitTest, lintDebug)
```

## 验证与发布状态

- 开发者已在 Android 真机上确认应用运行。
- 开发者已使用本人获批的 TAGO 密钥完成实际 API 查询与数据实验。
- 自动化测试及过往验证记录整理在 [验证记录](docs/VALIDATION.md) 中。
- 完成真机验证并不保证在所有厂商、操作系统版本上的运行，也不保证 ETA 误差率。未公开的准确度数值不会被任意主张。
- 本仓库是源代码公开版本，不提供包含个人密钥的安装 APK。

当前公开版本的范围与已知限制请参阅 [项目状态](docs/PROJECT_STATUS.md)。

## 文档

- [项目状态及公开范围](docs/PROJECT_STATUS.md)
- [详细技术文档](docs/TECHNICAL.md)
- [验证记录](docs/VALIDATION.md)
- [发布说明](docs/RELEASE.md)
- [安全策略](SECURITY.md)
- [MIT 许可证](LICENSE)

<p align="center"><sub>让安东与醴泉之间的出行更轻松一些 · 开源作品集</sub></p>
