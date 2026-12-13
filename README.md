<p align="center">
  <img src="docs/media/hero.svg" width="100%" alt="예안버스 — 남색과 호박색으로 표현한 Android 버스 도착 안내 일러스트" />
</p>

<p align="center">
  <a href="https://github.com/homesweetlove/YeaAnBus-OpenSource/actions/workflows/android.yml"><img alt="Android CI" src="https://github.com/homesweetlove/YeaAnBus-OpenSource/actions/workflows/android.yml/badge.svg?branch=main" /></a>
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-2.0-335A81?style=flat-square" />
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack-Compose-335A81?style=flat-square" />
  <img alt="Android API 26+" src="https://img.shields.io/badge/Android-8.0%2B-197B64?style=flat-square" />
  <a href="LICENSE"><img alt="MIT 라이선스" src="https://img.shields.io/badge/License-MIT-E5A642?style=flat-square" /></a>
</p>

# 예안버스 — 지역 버스 정보를 한눈에

**YeaAnBus(예안버스)** 는 안동·예천 지역의 정류장, 노선, 도착 예정 정보와 버스 위치를 확인하기 위해 만든 Android 앱입니다.

두 지역을 한 번에 검색하고, 도착 정보는 읽기 쉽게, 자주 이용하는 정류장은 빠르게 찾아볼 수 있도록 구성했습니다.

> **공개 소스코드 안내:** 이 저장소는 개인 API 키와 지도 인증정보를 제거한 오픈소스 공개본입니다. Android 실기기에서의 앱 동작과 실제 TAGO API 조회·데이터 실험은 개발자가 완료했습니다. 다만 이 기록은 모든 기기·OS 조합에 대한 인증이나 도착 예측 정확도 보증을 뜻하지 않습니다. 저장소의 SVG 이미지는 실제 앱 스크린샷이 아닌 기능 소개용 일러스트이며, 개인 키가 포함된 APK는 공개하지 않습니다.

## 주요 기능

- **안동·예천 통합 검색** — 지역을 따로 선택하지 않고 정류장과 노선을 검색합니다.
- **실제 버스 데이터 조회** — 안동 BIS와 사용자 본인의 TAGO API 키를 이용한 조회를 지원합니다.
- **도착 및 위치 정보** — 제공기관의 도착 정보와 차량 위치를 표시하고, 필요한 경우 보조 예측을 적용합니다.
- **지도** — NAVER Maps Android SDK로 정류장과 버스 위치를 확인합니다.
- **개인화** — 즐겨찾기, 홈 화면 위젯, 출퇴근 보기, 테마, 화면 모드, 글자 크기 및 데이터 절약 설정을 제공합니다.
- **오류 처리** — API 오류나 미제공 지역을 성공한 빈 결과처럼 처리하지 않고 조회 상태를 안내합니다.

## API 키와 개인정보

이 프로젝트는 **개발자 개인의 API 키를 공개 저장소에 제공하지 않습니다.** 각 사용자는 본인이 발급·승인받은 TAGO Decoding 키를 사용해야 합니다.

현재 공개 main 브랜치에서는 키를 앱 실행 중 설정 화면에 입력하는 방식이 아니라, **앱을 빌드하기 전에 개인 로컬 설정 파일에 입력하는 방식**을 사용합니다.

1. app/src/keyTemplate/java/kr/yeaan/bus/config/ApiKeys.kt를 app/src/main/java/kr/yeaan/bus/config/ApiKeys.kt로 복사합니다.
2. 복사한 파일의 TAGO_API_KEY 값에 본인의 TAGO Decoding 키를 입력합니다.
3. 앱을 로컬에서 빌드합니다.

개인 ApiKeys.kt, local.properties, 서명키 및 빌드 산출물은 .gitignore에 포함되어 공개 저장소에 커밋되지 않습니다. 키 없는 템플릿만 저장소에서 관리합니다.

- 앱은 사용자 기기에서 TAGO API에 직접 요청합니다. 이 프로젝트가 운영하는 별도 서버로 API 키를 전송하거나 개발자에게 수집하는 구조는 아닙니다.
- **APK에 포함된 API 키는 분석 도구로 추출될 수 있습니다.** 개인 키를 포함해 빌드한 APK를 공개 저장소에 올리거나 타인에게 배포하지 마세요.
- 네이버 지도 Client ID는 로컬 local.properties에서 설정합니다. 네이버 클라우드 콘솔에서 Android 패키지 제한을 설정하세요.
- 키가 유출되었다고 의심되면 파일만 삭제하지 말고 발급기관에서 해당 키를 폐기하거나 재발급하세요.

API 키 설정 방식과 보안상 한계는 [보안 안내](SECURITY.md)와 [기술 문서](docs/TECHNICAL.md)를 참고하세요.

## 직접 빌드하기

1. Android Studio에서 저장소를 엽니다.
2. Android SDK Platform 35와 JDK 17 또는 21을 준비합니다.
3. 위의 안내에 따라 본인의 TAGO 키를 로컬 ApiKeys.kt에 입력합니다. TAGO 키 없이도 빌드와 안동 BIS 조회 코드를 확인할 수 있습니다.
4. 지도 기능을 사용하려면 local.properties에 NAVER_MAP_CLIENT_ID를 설정합니다.
5. Android 8.0(API 26) 이상 기기 또는 에뮬레이터에서 실행합니다.

    ./gradlew assembleDebug testDebugUnitTest lintDebug

Windows에서는 다음 명령을 사용합니다.

    .\gradlew.bat assembleDebug testDebugUnitTest lintDebug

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