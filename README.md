<p align="center">
  <strong>English</strong> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<p align="center">
  <img src="docs/media/hero.svg" width="100%" alt="YeaAnBus — Android bus arrival illustration in navy and amber" />
</p>

<p align="center">
  <a href="https://github.com/homesweetlove/YeaAnBus-OpenSource/actions/workflows/android.yml"><img alt="Android CI" src="https://github.com/homesweetlove/YeaAnBus-OpenSource/actions/workflows/android.yml/badge.svg?branch=main" /></a>
  <img alt="Kotlin 2.0" src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" />
  <img alt="Android 8.0+ (API 26)" src="https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-3DDC84?style=flat-square&logo=android&logoColor=white" />
  <img alt="NAVER Maps SDK" src="https://img.shields.io/badge/NAVER%20Maps-SDK%203.23.3-03C75A?style=flat-square" />
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-E5A642?style=flat-square" /></a>
</p>

# YeaAnBus (예안버스) — Android app for bus arrivals in Andong and Yecheon

**YeaAnBus (예안버스)** is an open-source Android bus app for checking bus stop search, bus arrival information, and live bus locations in the Andong and Yecheon area in one app. It is built with Kotlin and Jetpack Compose, and uses Andong BIS, the Public Data Portal TAGO bus APIs, and the NAVER Maps Android SDK.

An open-source Android bus arrival app for Andong and Yecheon, South Korea: stop and route search, arrival times, live bus locations on a NAVER map, favorites, and home-screen widgets.

> **Public source code notice:** This repository is the open-source public release with personal API keys and map credentials removed. The developer has completed app operation on a physical Android device and live TAGO API queries and data experiments. However, this record does not mean certification for every device/OS combination or a guarantee of arrival-prediction accuracy. The SVG images in the repository are feature illustrations, not actual app screenshots, and APKs containing personal keys are not published.

## Features

- **Combined Andong and Yecheon search** — Search stops and routes in both regions together without selecting a region separately. Nearby stops are also shown in distance order across both regions, and the region name is displayed on each result row.
- **Bus arrival lookup** — Andong queries Andong BIS first and falls back to TAGO if the request fails. Yecheon is queried with your own TAGO key.
- **Live bus locations** — Speed is stabilized with a 1-dimensional Kalman filter based on vehicle GPS, and when road geometry is available, positions are interpolated along the road and shown on the map.
- **Arrival prediction assist** — If an API ETA is available, it is applied as-is at 70%, and an estimate based on remaining road distance, recent speed, and stop dwell time is mixed in at 30%. The coefficients are heuristics from before field calibration.
- **NAVER map** — The map tab shows stop markers in the visible area, and tapping a stop lets you choose an arriving bus. Choosing a bus shows the vehicle location and the route line.
- **Favorites commute dashboard** — Arrival buses for up to 3 favorite stops are shown on the home screen. The 12 most recent lookups are also saved.
- **3 home-screen widgets** — Small (1 stop), medium (2 stops), and large (3 stops) widgets with a transparent background are provided, and the favorite stop shown on each widget is configured separately.
- **Commute live view** — When the user starts it, favorite arrival information is updated for up to 1 hour through a foreground service notification. Notifications are configured to appear publicly on the lock screen, and actual display follows the phone's notification settings.
- **Personal settings** — Ocean Blue, Forest, Lavender, and Sunset Orange themes, light/dark mode, font size (default, 115%, 130%), data saver, and keeping the map screen on.
- **Distinct error states** — API errors, unsupported regions, and empty arrival lists due to the end of service are explained separately.

<p align="center">
  <img src="docs/media/arrival.svg" width="32%" alt="Bus arrival information screen illustration" />
  <img src="docs/media/map.svg" width="32%" alt="NAVER map bus location illustration" />
  <img src="docs/media/favorites.svg" width="32%" alt="Favorites and widgets illustration" />
</p>
<p align="center"><sub>These are feature illustrations, not captures of the actual app screens.</sub></p>

## Architecture

```mermaid
flowchart LR
    UI["Compose UI<br/>Home · Search · Arrival · Map · User"] --> VM["BusViewModel<br/>StateFlow"]
    VM --> REPO["BusRepository<br/>cache · fallback"]
    REPO --> BIS["Andong BIS<br/>(no key required)"]
    REPO --> TAGO["TAGO bus API<br/>(your own key)"]
    REPO --> DB[("Room<br/>favorites · cache")]
    REPO --> ALG["algorithm<br/>Kalman · ETA · refresh interval"]
    ALG --> MAP["NAVER Maps SDK"]
    REPO --> W["Home-screen widgets<br/>WorkManager"]
    REPO --> C["Commute foreground service"]
```

- Andong: BIS first, TAGO fallback if it fails. Yecheon: TAGO.
- If a lookup for one region fails or there is no TAGO key, results for the other region are kept, and the region that could not be queried is indicated.
- The live lookup interval changes between 3 and 30 seconds depending on bus distance and ETA, and lookups run only on the active screen.

## Quickstart / Build

Requirements: Android Studio, Android SDK Platform 35, JDK 17 or 21, and a device or emulator running Android 8.0 (API 26) or later.

```sh
git clone https://github.com/homesweetlove/YeaAnBus-OpenSource.git
cd YeaAnBus-OpenSource
```

### TAGO API key setup

The app can be built and Andong BIS can be queried without a TAGO key. Yecheon lookups and TAGO fallback lookups require your own key approved on the Public Data Portal.

1. Copy `app/src/keyTemplate/java/kr/yeaan/bus/config/ApiKeys.kt` to `app/src/main/java/kr/yeaan/bus/config/ApiKeys.kt`.
2. Enter your own TAGO **Decoding** key in `TAGO_API_KEY` in the copied file.
3. Build the app locally.

Related services: [TAGO bus stop information](https://www.data.go.kr/data/15098534/openapi.do) · [TAGO bus route information](https://www.data.go.kr/data/15098529/openapi.do) · [TAGO bus arrival information](https://www.data.go.kr/data/15098530/openapi.do) · [TAGO bus location information](https://www.data.go.kr/data/15098533/openapi.do)

### NAVER map setup

To use map features, put your own NAVER Maps Client ID in `local.properties`, and register the Android package `kr.yeaan.bus` in the NAVER Cloud console.

```properties
NAVER_MAP_CLIENT_ID=YOUR_NCP_KEY_ID_HERE
```

### Build and test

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
- Unit test results: `app/build/reports/tests/testDebugUnitTest/index.html`
- Lint results: `app/build/reports/lint-results-debug.html`

Emulator UI tests and live Andong BIS lookup tests:

```powershell
.\gradlew.bat connectedDebugAndroidTest
.\gradlew.bat connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.liveBis=true"
```

## API keys and privacy

- The developer's personal API keys are not included in the public repository. The current public `main` uses a method of putting keys in local files before the build, not a settings screen for entering keys while the app is running.
- Personal `ApiKeys.kt`, `local.properties`, signing keys (`.signing/`), and build outputs are excluded by `.gitignore`.
- The app requests the TAGO API directly from the user's device. Keys are not sent to or collected by a server operated by this project.
- **API keys included in an APK can be extracted with analysis tools.** Do not publish or distribute an APK built with personal keys.
- If a key leak is suspected, do not only delete the file; revoke or reissue the key with the issuing organization.
- Device location is requested only once when the user presses the button, and is not sent separately to a server or stored in a DB.

For details, see the [security policy](SECURITY.md) and [technical documentation](docs/TECHNICAL.md).

## Tech Stack

| Area | Technologies used |
|---|---|
| Language | Kotlin 2.0.21 |
| UI | Jetpack Compose (BOM 2024.12.01), Material 3 |
| Architecture | MVVM, ViewModel, Coroutines / Flow |
| Network | Retrofit 2.11.0, OkHttp 4.12.0, Gson |
| Local storage | Room 2.6.1 (KSP), SharedPreferences |
| Background | WorkManager 2.10.0, Foreground Service |
| Map | NAVER Maps Android SDK 3.23.3 |
| Data | Andong BIS, Public Data Portal TAGO bus APIs |
| Build | Gradle Kotlin DSL, AGP 8.7.3, compileSdk/targetSdk 35, minSdk 26 |
| Testing | JUnit 4, MockWebServer, Compose UI Test, Espresso |

## Repository Structure

```text
.
├── app/src/main/java/kr/yeaan/bus/
│   ├── algorithm/          GPS, speed filter, map projection, ETA, refresh policy
│   ├── data/
│   │   ├── local/          Room entities, DAO, Database
│   │   ├── model/          Provider-independent domain models
│   │   ├── remote/         Retrofit, BIS/TAGO response parsing
│   │   └── repository/     Preferred lookup, fallback, cache, storage
│   ├── location/           One-shot location acquisition
│   ├── notification/       Commute foreground service, WorkManager
│   ├── ui/                 ViewModel, screens (Home/Search/Arrival/Map/User), settings, theme
│   ├── widget/             3 home-screen widgets, widget settings
│   └── MainActivity.kt     Compose entry, permissions, navigation
├── app/src/keyTemplate/    ApiKeys.kt template without keys
├── app/src/test/           Algorithm, API, and Repository unit tests
├── app/src/androidTest/    Emulator UI tests
├── app/schemas/            Room schema
├── docs/                   Technical docs, validation records, project status, illustrations
└── .github/workflows/      Android CI (assembleDebug, testDebugUnitTest, lintDebug)
```

## Validation and release status

- The developer verified app operation on a physical Android device.
- The developer completed live API queries and data experiments using their own approved TAGO key.
- Automated tests and past validation records are summarized in the [validation records](docs/VALIDATION.md).
- Completing physical-device validation does not guarantee operation on every manufacturer or OS version, or an ETA error rate. Accuracy figures that have not been published are not claimed arbitrarily.
- This repository is a source-code public release and does not provide an installable APK that contains personal keys.

See [project status](docs/PROJECT_STATUS.md) for the scope of the current public release and known limitations.

## Documentation

- [Project status and public scope](docs/PROJECT_STATUS.md)
- [Detailed technical documentation](docs/TECHNICAL.md)
- [Validation records](docs/VALIDATION.md)
- [Release notes](docs/RELEASE.md)
- [Security policy](SECURITY.md)
- [MIT License](LICENSE)

<p align="center"><sub>Making travel between Andong and Yecheon a little easier · Open-source portfolio</sub></p>
