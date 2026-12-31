<p align="center">
  <a href="./README.md">English</a> |
  <strong>한국어</strong> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<p align="center">
  <img src="docs/media/hero.svg" width="100%" alt="예안버스 — 남색과 호박색으로 표현한 Android 버스 도착 안내 일러스트" />
</p>

<p align="center">
  <a href="https://github.com/homesweetlove/YeaAnBus-OpenSource/actions/workflows/android.yml"><img alt="Android CI" src="https://github.com/homesweetlove/YeaAnBus-OpenSource/actions/workflows/android.yml/badge.svg?branch=main" /></a>
  <img alt="Kotlin 2.0" src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" />
  <img alt="Android 8.0+ (API 26)" src="https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-3DDC84?style=flat-square&logo=android&logoColor=white" />
  <img alt="NAVER Maps SDK" src="https://img.shields.io/badge/NAVER%20Maps-SDK%203.23.3-03C75A?style=flat-square" />
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-E5A642?style=flat-square" /></a>
</p>

# 예안버스 (YeaAnBus) — 안동·예천 버스 도착정보 Android 앱

**YeaAnBus(예안버스)** 는 안동·예천 지역의 버스 정류장 검색, 버스 도착정보, 실시간 버스 위치를 한 앱에서 확인하는 오픈소스 Android 버스 앱입니다. Kotlin과 Jetpack Compose로 만들었고, 안동 BIS와 공공데이터포털 TAGO 버스 API, NAVER Maps Android SDK를 사용합니다.

An open-source Android bus arrival app for Andong and Yecheon, South Korea: stop and route search, arrival times, live bus locations on a NAVER map, favorites, and home-screen widgets.

> **공개 소스코드 안내:** 이 저장소는 개인 API 키와 지도 인증정보를 제거한 오픈소스 공개본입니다. Android 실기기에서의 앱 동작과 실제 TAGO API 조회·데이터 실험은 개발자가 완료했습니다. 다만 이 기록은 모든 기기·OS 조합에 대한 인증이나 도착 예측 정확도 보증을 뜻하지 않습니다. 저장소의 SVG 이미지는 실제 앱 스크린샷이 아닌 기능 소개용 일러스트이며, 개인 키가 포함된 APK는 공개하지 않습니다.

## Features

- **안동·예천 통합 검색** — 지역을 따로 선택하지 않고 두 지역의 정류장과 노선을 함께 검색합니다. 가까운 정류장도 두 지역을 합쳐 거리순으로 보여주고, 결과 행에 지역명을 표시합니다.
- **버스 도착정보 조회** — 안동은 안동 BIS를 우선 조회하고 요청이 실패하면 TAGO로 대체합니다. 예천은 본인 TAGO 키로 조회합니다.
- **실시간 버스 위치** — 차량 GPS를 바탕으로 1차원 Kalman 필터로 속도를 안정화하고, 도로 형상이 있으면 도로를 따라 위치를 보간해 지도에 표시합니다.
- **도착 예측 보조** — API ETA가 있으면 그대로 70% 반영하고, 도로 잔여 거리·최근 속도·정류장 정차 시간 기반 추정을 30% 혼합합니다. 계수는 현장 보정 전의 휴리스틱입니다.
- **NAVER 지도** — 지도 탭에서 보이는 영역의 정류장 마커를 표시하고, 정류장을 누르면 도착 예정 버스를 고를 수 있습니다. 버스를 고르면 차량 위치와 노선 선을 보여줍니다.
- **즐겨찾기 출퇴근 대시보드** — 즐겨찾기 최대 3곳의 도착 예정 버스를 홈에 표시합니다. 최근 조회 12개도 저장합니다.
- **홈 화면 위젯 3종** — 투명 배경의 소형(1곳)·중형(2곳)·대형(3곳) 위젯을 제공하고, 위젯마다 표시할 즐겨찾기 정류장을 따로 설정합니다.
- **출퇴근 실시간 보기** — 사용자가 시작하면 최대 1시간 동안 포그라운드 서비스 알림으로 즐겨찾기 도착 정보를 갱신합니다. 알림은 잠금화면에 공개로 표시되도록 설정되어 있으며, 실제 노출은 휴대폰 알림 설정을 따릅니다.
- **개인 설정** — 오션 블루·포레스트·라벤더·선셋 오렌지 테마, 밝게/어둡게 모드, 글자 크기(기본·115%·130%), 데이터 절약, 지도 화면 켜짐 유지를 제공합니다.
- **오류 상태 구분** — API 오류, 미제공 지역, 운행 종료로 인한 빈 도착 목록을 서로 구분해 안내합니다.

<p align="center">
  <img src="docs/media/arrival.svg" width="32%" alt="버스 도착정보 화면 일러스트" />
  <img src="docs/media/map.svg" width="32%" alt="NAVER 지도 버스 위치 일러스트" />
  <img src="docs/media/favorites.svg" width="32%" alt="즐겨찾기와 위젯 일러스트" />
</p>
<p align="center"><sub>기능 소개용 일러스트이며 실제 앱 화면 캡처가 아닙니다.</sub></p>

## Architecture

```mermaid
flowchart LR
    UI["Compose UI<br/>홈 · 검색 · 도착 · 지도 · 사용자"] --> VM["BusViewModel<br/>StateFlow"]
    VM --> REPO["BusRepository<br/>캐시 · fallback"]
    REPO --> BIS["안동 BIS<br/>(키 불필요)"]
    REPO --> TAGO["TAGO 버스 API<br/>(본인 키)"]
    REPO --> DB[("Room<br/>즐겨찾기 · 캐시")]
    REPO --> ALG["algorithm<br/>Kalman · ETA · 갱신 주기"]
    ALG --> MAP["NAVER Maps SDK"]
    REPO --> W["홈 화면 위젯<br/>WorkManager"]
    REPO --> C["출퇴근 포그라운드 서비스"]
```

- 안동: BIS 우선, 실패 시 TAGO 대체 조회. 예천: TAGO.
- 한 지역 조회가 실패하거나 TAGO 키가 없어도 다른 지역 결과는 유지하고, 조회하지 못한 지역을 안내합니다.
- 실시간 조회 간격은 버스 거리·ETA에 따라 3~30초로 바뀌고, 활성 화면에서만 조회합니다.

## Quickstart / Build

요구 사항: Android Studio, Android SDK Platform 35, JDK 17 또는 21, Android 8.0(API 26) 이상 기기 또는 에뮬레이터.

```sh
git clone https://github.com/homesweetlove/YeaAnBus-OpenSource.git
cd YeaAnBus-OpenSource
```

### TAGO API 키 설정

TAGO 키 없이도 빌드와 안동 BIS 조회는 가능합니다. 예천 조회와 TAGO 대체 조회에는 공공데이터포털에서 승인받은 본인 키가 필요합니다.

1. `app/src/keyTemplate/java/kr/yeaan/bus/config/ApiKeys.kt`를 `app/src/main/java/kr/yeaan/bus/config/ApiKeys.kt`로 복사합니다.
2. 복사한 파일의 `TAGO_API_KEY`에 본인의 TAGO **Decoding** 키를 입력합니다.
3. 앱을 로컬에서 빌드합니다.

관련 서비스: [TAGO 버스정류소정보](https://www.data.go.kr/data/15098534/openapi.do) · [TAGO 버스노선정보](https://www.data.go.kr/data/15098529/openapi.do) · [TAGO 버스도착정보](https://www.data.go.kr/data/15098530/openapi.do) · [TAGO 버스위치정보](https://www.data.go.kr/data/15098533/openapi.do)

### NAVER 지도 설정

지도 기능을 쓰려면 `local.properties`에 본인의 NAVER Maps Client ID를 넣고, 네이버 클라우드 콘솔에서 Android 패키지 `kr.yeaan.bus`를 등록합니다.

```properties
NAVER_MAP_CLIENT_ID=YOUR_NCP_KEY_ID_HERE
```

### 빌드와 테스트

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
- 단위 테스트 결과: `app/build/reports/tests/testDebugUnitTest/index.html`
- Lint 결과: `app/build/reports/lint-results-debug.html`

에뮬레이터 UI 테스트와 실제 안동 BIS 조회 테스트:

```powershell
.\gradlew.bat connectedDebugAndroidTest
.\gradlew.bat connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.liveBis=true"
```

## API 키와 개인정보

- 개발자 개인의 API 키는 공개 저장소에 포함되어 있지 않습니다. 현재 공개 `main`은 앱 실행 중 키를 입력하는 설정 화면이 아니라, 빌드 전에 로컬 파일에 키를 넣는 방식을 사용합니다.
- 개인 `ApiKeys.kt`, `local.properties`, 서명키(`.signing/`), 빌드 산출물은 `.gitignore`로 제외됩니다.
- 앱은 사용자 기기에서 TAGO API에 직접 요청합니다. 이 프로젝트가 운영하는 서버로 키를 보내거나 수집하지 않습니다.
- **APK에 포함된 API 키는 분석 도구로 추출될 수 있습니다.** 개인 키를 넣어 빌드한 APK를 공개하거나 배포하지 마세요.
- 키 유출이 의심되면 파일만 지우지 말고 발급기관에서 키를 폐기하거나 재발급하세요.
- 기기 위치는 사용자가 버튼을 누를 때 한 번만 요청하며, 서버로 따로 보내거나 DB에 저장하지 않습니다.

자세한 내용은 [보안 정책](SECURITY.md)과 [기술 문서](docs/TECHNICAL.md)를 참고하세요.

## Tech Stack

| 영역 | 사용 기술 |
|---|---|
| 언어 | Kotlin 2.0.21 |
| UI | Jetpack Compose (BOM 2024.12.01), Material 3 |
| 아키텍처 | MVVM, ViewModel, Coroutines / Flow |
| 네트워크 | Retrofit 2.11.0, OkHttp 4.12.0, Gson |
| 로컬 저장 | Room 2.6.1 (KSP), SharedPreferences |
| 백그라운드 | WorkManager 2.10.0, Foreground Service |
| 지도 | NAVER Maps Android SDK 3.23.3 |
| 데이터 | 안동 BIS, 공공데이터포털 TAGO 버스 API |
| 빌드 | Gradle Kotlin DSL, AGP 8.7.3, compileSdk/targetSdk 35, minSdk 26 |
| 테스트 | JUnit 4, MockWebServer, Compose UI Test, Espresso |

## Repository Structure

```text
.
├── app/src/main/java/kr/yeaan/bus/
│   ├── algorithm/          GPS·속도 필터·지도 투영·ETA·갱신 정책
│   ├── data/
│   │   ├── local/          Room 엔티티·DAO·Database
│   │   ├── model/          공급자 독립 도메인 모델
│   │   ├── remote/         Retrofit·BIS/TAGO 응답 해석
│   │   └── repository/     우선 조회·fallback·캐시·저장
│   ├── location/           일회성 위치 획득
│   ├── notification/       출퇴근 포그라운드 서비스·WorkManager
│   ├── ui/                 ViewModel·화면(Home/Search/Arrival/Map/User)·설정·테마
│   ├── widget/             홈 화면 위젯 3종·위젯 설정
│   └── MainActivity.kt     Compose 진입·권한·내비게이션
├── app/src/keyTemplate/    키 없는 ApiKeys.kt 템플릿
├── app/src/test/           알고리즘·API·Repository 단위 테스트
├── app/src/androidTest/    에뮬레이터 화면 테스트
├── app/schemas/            Room 스키마
├── docs/                   기술 문서·검증 기록·프로젝트 상태·일러스트
└── .github/workflows/      Android CI (assembleDebug, testDebugUnitTest, lintDebug)
```

## 검증 및 배포 상태

- 개발자는 Android 실기기에서 앱 동작을 확인했습니다.
- 개발자는 본인 승인 TAGO 키를 이용한 실제 API 조회와 데이터 실험을 완료했습니다.
- 자동 테스트 및 과거 검증 기록은 [검증 기록](docs/VALIDATION.md)에 정리되어 있습니다.
- 실기기 검증을 완료했다는 사실이 모든 제조사·OS 버전에서의 동작이나 ETA 오차율을 보증하지는 않습니다. 공개된 수치가 없는 정확도는 임의로 주장하지 않습니다.
- 이 저장소는 소스코드 공개본이며 개인 키가 포함된 설치 APK는 제공하지 않습니다.

현재 공개본의 범위와 알려진 한계는 [프로젝트 상태](docs/PROJECT_STATUS.md)를 참고하세요.

## 문서

- [프로젝트 상태 및 공개 범위](docs/PROJECT_STATUS.md)
- [상세 기술 문서](docs/TECHNICAL.md)
- [검증 기록](docs/VALIDATION.md)
- [배포 안내](docs/RELEASE.md)
- [보안 정책](SECURITY.md)
- [MIT 라이선스](LICENSE)

<p align="center"><sub>안동과 예천 사이의 이동을 조금 더 편하게 · 오픈소스 포트폴리오</sub></p>
