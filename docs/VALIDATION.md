# 검증 기록

**문서 갱신:** 2026-12-13

이 문서는 자동화된 빌드·테스트 기록과 개발자가 보고한 실제 기기·API 검증을 구분합니다. 프로젝트의 현재 공개 범위는 [PROJECT_STATUS.md](PROJECT_STATUS.md)를 기준으로 확인하세요.

## 1. 후속 실기기 및 실제 API 검증

개발자는 Android 실기기에서 앱의 실제 동작을 확인했으며, 본인 승인 TAGO API 키를 이용한 실제 API 인증·조회와 데이터 실험을 완료했다고 보고했습니다.

이 후속 검증은 2026-09월 당시 기록에 남아 있던 “실기기 검증 필요” 및 “실제 TAGO 키 없이 MockWebServer로 검증” 상태 이후 수행된 것입니다.

다만 현재 공개 저장소에는 후속 실험의 전체 기기·OS 매트릭스, 원시 응답 로그, 현장 측정 데이터 및 정량적인 ETA 오차 통계가 포함되어 있지 않습니다. 따라서 이 문서는 실제 검증 수행 사실을 기록하되, 공개 근거가 없는 정확도 백분율이나 모든 환경에서의 성공을 주장하지 않습니다.

## 2. 자동화 검증 이력

아래는 과거 실행 당시의 기록이며, 이 문서 갱신 시점에 다시 실행한 결과가 아닙니다.

### 2026-09-10 사용자 설정 및 화면 개선

- assembleDebug, assembleDebugAndroidTest, lintDebug 성공
- 단위 테스트 39개 통과(실패·오류 0개)
- ThemeSettingsTest 1개 통과: 사용자 탭 이동, 테마·다크 모드 선택, Activity 재생성 후 설정 유지, 밝은 테마 변경 및 홈 복귀 확인
- 실제 휴대폰에서 지도 종료 문제 재검증과 일부 시각 상태 확인은 당시 기록상 미완료

### 2026-09-08 기준 빌드 및 테스트

| 검증 | 당시 결과 |
|---|---|
| assembleDebug | 성공 |
| assembleRelease | 성공, 서명 전 릴리스 APK 생성 |
| testDebugUnitTest | 37개 통과 |
| lintDebug | 오류 0개, 경고 10개 |
| connectedDebugAndroidTest + liveBis=true | 통합 검색 변경 전 2개 통과 |
| compileDebugAndroidTestKotlin | 테스트 소스 컴파일 성공 |

통합 검색 변경 후 빌드·단위 테스트·Lint 및 화면 테스트 소스 컴파일을 함께 실행해 BUILD SUCCESSFUL로 종료했다는 당시 기록이 있습니다. 위 결과는 해당 실행 시점의 기록입니다.

## 3. 자동 테스트 범위

단위 테스트는 실제 TAGO 키나 외부 네트워크 없이 다음 항목을 검증합니다.

- GPS 이상값, 중복 시각, 시간 경과에 따른 위치 추정 및 보정
- 도로 투영, 도착 시간, 거리·속도에 따른 갱신 간격
- TAGO 단일 객체·배열·빈 응답 처리
- TAGO 키 URL 인코딩 및 이중 인코딩 방지
- BIS 한국 시간대 해석
- 출발 예정 시각을 도착 중으로 잘못 해석하지 않는 회귀 테스트
- BIS 오류 시 TAGO 대체 조회, 캐시, 즐겨찾기, 취소 전파
- 정류장 중복 ID 제거 및 안동·예천 통합 검색
- 검색 취소, 일부 지역 조회 실패 및 오류 안내

MockWebServer 테스트는 요청 파라미터 구성과 응답 처리를 검증합니다. 실제 TAGO 서비스의 가용성이나 승인 키의 유효성을 대신하지 않습니다.

## 4. 실제 데이터 및 예측의 한계

개발자는 실제 TAGO API 데이터 조회와 실험을 수행했습니다. 그러나 API에서 데이터를 정상 수신하는 것과 버스 도착 예측이 모든 상황에서 정확하다는 것은 별개의 평가 항목입니다.

- TAGO 및 BIS의 응답 지연·누락·운행 종료 상태가 표시 결과에 영향을 줄 수 있습니다.
- 일부 BIS 경로는 공개 웹 서비스에서 관찰한 읽기 전용 경로로, 정식 개발자 API 계약이나 영구적인 안정성을 보장하지 않습니다.
- 도착 예측은 GPS, API ETA, 거리 및 속도 기반 보조 추정입니다.
- 공개된 정량 평가 데이터가 없는 정확도 수치는 기재하지 않습니다.

## 5. 재현 명령

    ./gradlew assembleDebug testDebugUnitTest lintDebug

Windows:

    .\gradlew.bat assembleDebug testDebugUnitTest lintDebug

실제 안동 BIS UI 조회 테스트는 네트워크 연결이 필요합니다.

    .\gradlew.bat connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.liveBis=true"

TAGO 실제 조회는 사용자가 본인 승인 키를 로컬 설정 파일에 넣은 개발 빌드에서 확인해야 합니다. 개인 키가 포함된 파일과 APK는 공개 저장소에 커밋하지 마세요.