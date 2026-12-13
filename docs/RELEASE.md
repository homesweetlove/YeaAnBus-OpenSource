# 빌드 및 배포 안내

## 공개 저장소의 배포 정책

이 저장소는 **소스코드 공개본**입니다. 개인 TAGO API 키, 네이버 지도 인증정보, 배포 서명키 또는 개인 키가 포함된 APK를 공개하지 않습니다.

개발자는 Android 실기기에서 앱 동작을 확인하고 실제 TAGO API 조회 및 데이터 실험을 수행했습니다. 이는 개발자 수행 검증 기록이며, Google Play 인증이나 모든 기기·OS 조합의 공식 호환성 인증을 의미하지 않습니다.

## 개인 API 키 설정

현재 공개 main 브랜치에서는 앱 실행 중 설정 화면이 아니라 빌드 전 로컬 설정 파일에 본인의 키를 입력합니다.

1. 공공데이터포털에서 필요한 TAGO 서비스의 활용 신청 및 승인을 받습니다.
2. app/src/keyTemplate/java/kr/yeaan/bus/config/ApiKeys.kt를 app/src/main/java/kr/yeaan/bus/config/ApiKeys.kt로 복사합니다.
3. TAGO_API_KEY에 본인의 Decoding 키를 입력합니다.
4. Android Studio 또는 Gradle로 로컬 빌드를 수행합니다.

개인 ApiKeys.kt는 .gitignore로 제외됩니다. 키가 없는 템플릿만 공개 저장소에 유지합니다.

**보안 주의:** 키를 포함해 빌드한 APK에서는 키가 추출될 수 있습니다. 개인 키가 포함된 APK를 GitHub Releases, 공개 파일 공유 또는 타인에게 배포하지 마세요. 공개 배포용 앱에서 키를 보호해야 한다면 서버 측 프록시와 인증·사용량 제한 구조가 필요합니다.

## 로컬 빌드

필요 환경:

- Android Studio
- Android SDK Platform 35
- JDK 17 또는 21
- Android 8.0(API 26) 이상 기기 또는 에뮬레이터

디버그 빌드와 기본 검사:

    ./gradlew assembleDebug testDebugUnitTest lintDebug

Windows:

    .\gradlew.bat assembleDebug testDebugUnitTest lintDebug

빌드 결과:

    app/build/outputs/apk/debug/app-debug.apk

이 파일은 본인 개발 환경에서 생성하는 로컬 빌드 결과입니다. 공개 저장소가 개인 키 포함 APK를 배포한다는 의미가 아닙니다.

## 지도 설정

local.properties에 본인의 NAVER Maps Client ID를 설정합니다.

    NAVER_MAP_CLIENT_ID=본인의_Client_ID

네이버 클라우드 콘솔에서 Android 패키지 kr.yeaan.bus를 등록하고 필요한 사용량 제한 및 알림을 설정하세요. local.properties는 Git에 커밋하지 않습니다.

## 서명된 릴리스 빌드

정식 배포 서명이 필요한 경우 개인 서명 정보를 .signing/release.properties에 설정합니다. 서명키 파일과 비밀번호는 안전한 별도 위치에 백업하고 Git에는 절대 커밋하지 않습니다.

Gradle은 서명 설정이 존재하면 assembleRelease 산출물에 해당 키를 적용합니다. 서명 설정이 없으면 서명되지 않은 릴리스 산출물이 생성될 수 있습니다.

자체 서명은 Google Play 등록·심사·Play Protect 인증을 뜻하지 않습니다. Google Play 배포는 별도 개발자 계정, 정책 확인 및 심사 절차가 필요합니다.

## 배포 전 확인

- [ ] 본인 승인 TAGO 키와 NAVER Maps Client ID 사용
- [ ] 개인 키 파일, local.properties, 서명키 및 비밀번호가 Git에 포함되지 않았는지 확인
- [ ] 개인 API 키가 포함된 APK를 공개하지 않았는지 확인
- [ ] 실제 사용 환경에서 API 응답 및 지도 표시 확인
- [ ] 서명키 백업 및 버전 코드 관리
- [ ] 데이터 제공기관과 지도 SDK의 이용 조건 확인

검증 기록은 [VALIDATION.md](VALIDATION.md), 현재 공개 범위는 [PROJECT_STATUS.md](PROJECT_STATUS.md)를 참고하세요.