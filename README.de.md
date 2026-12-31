<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <strong>Deutsch</strong> |
  <a href="./README.fr.md">Français</a>
</p>

<p align="center">
  <img src="docs/media/hero.svg" width="100%" alt="예안버스 — Android-Illustration zur Busankunft in Marineblau und Bernstein" />
</p>

<p align="center">
  <a href="https://github.com/homesweetlove/YeaAnBus-OpenSource/actions/workflows/android.yml"><img alt="Android CI" src="https://github.com/homesweetlove/YeaAnBus-OpenSource/actions/workflows/android.yml/badge.svg?branch=main" /></a>
  <img alt="Kotlin 2.0" src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" />
  <img alt="Android 8.0+ (API 26)" src="https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-3DDC84?style=flat-square&logo=android&logoColor=white" />
  <img alt="NAVER Maps SDK" src="https://img.shields.io/badge/NAVER%20Maps-SDK%203.23.3-03C75A?style=flat-square" />
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-E5A642?style=flat-square" /></a>
</p>

# 예안버스 (YeaAnBus) — Android-App für Busankünfte in Andong und Yecheon

**YeaAnBus (예안버스)** ist eine Open-Source-Android-Bus-App, mit der sich Haltestellensuche, Busankunftsinformationen und Live-Buspositionen in der Region Andong und Yecheon in einer App prüfen lassen. Sie wurde mit Kotlin und Jetpack Compose erstellt und verwendet Andong BIS, die TAGO-Bus-APIs des öffentlichen Datenportals und das NAVER Maps Android SDK.

Eine Open-Source-Android-App für Busankünfte in Andong und Yecheon, Südkorea: Haltestellen- und Liniensuche, Ankunftszeiten, Live-Buspositionen auf einer NAVER-Karte, Favoriten und Homescreen-Widgets.

> **Hinweis zum öffentlichen Quellcode:** Dieses Repository ist die Open-Source-Veröffentlichung, aus der persönliche API-Schlüssel und Karten-Zugangsdaten entfernt wurden. Der Entwickler hat den App-Betrieb auf einem physischen Android-Gerät sowie echte TAGO-API-Abfragen und Datenexperimente abgeschlossen. Dieser Nachweis bedeutet jedoch keine Zertifizierung für jede Geräte-/OS-Kombination und keine Garantie der Genauigkeit der Ankunftsvorhersage. Die SVG-Bilder im Repository sind Illustrationen der Funktionen, keine echten App-Screenshots, und APKs mit persönlichen Schlüsseln werden nicht veröffentlicht.

## Features

- **Gemeinsame Suche für Andong und Yecheon** — Haltestellen und Linien beider Regionen werden gemeinsam gesucht, ohne eine Region separat auszuwählen. Nahegelegene Haltestellen werden ebenfalls über beide Regionen hinweg nach Entfernung angezeigt, und der Regionsname erscheint in jeder Ergebniszeile.
- **Abfrage der Busankunftsinformationen** — Andong fragt zuerst Andong BIS ab und weicht bei fehlgeschlagener Anfrage auf TAGO aus. Yecheon wird mit dem eigenen TAGO-Schlüssel abgefragt.
- **Live-Buspositionen** — Die Geschwindigkeit wird anhand des Fahrzeug-GPS mit einem eindimensionalen Kalman-Filter stabilisiert; liegt eine Straßengeometrie vor, wird die Position entlang der Straße interpoliert und auf der Karte angezeigt.
- **Unterstützung der Ankunftsvorhersage** — Liegt eine API-ETA vor, wird sie unverändert zu 70% übernommen, und eine Schätzung auf Basis der verbleibenden Straßenentfernung, der letzten Geschwindigkeit und der Haltezeit an der Haltestelle wird zu 30% beigemischt. Die Koeffizienten sind Heuristiken vor einer Feldkalibrierung.
- **NAVER-Karte** — Der Karten-Tab zeigt Haltestellenmarker im sichtbaren Bereich, und durch Tippen auf eine Haltestelle kann ein ankommender Bus gewählt werden. Wird ein Bus gewählt, werden Fahrzeugposition und Linienverlauf angezeigt.
- **Favoriten-Pendler-Dashboard** — Ankunftsbusse für bis zu 3 Favoritenhalte werden auf dem Startbildschirm angezeigt. Die 12 letzten Abfragen werden ebenfalls gespeichert.
- **3 Homescreen-Widgets** — Es gibt kleine (1 Halt), mittlere (2 Halte) und große (3 Halte) Widgets mit transparentem Hintergrund, und die angezeigte Favoritenhaltestelle wird für jedes Widget separat eingestellt.
- **Live-Ansicht für den Arbeitsweg** — Wenn der Nutzer sie startet, werden Favoriten-Ankunftsinformationen bis zu 1 Stunde lang über eine Foreground-Service-Benachrichtigung aktualisiert. Benachrichtigungen sind so eingestellt, dass sie öffentlich auf dem Sperrbildschirm erscheinen; die tatsächliche Anzeige folgt den Benachrichtigungseinstellungen des Telefons.
- **Persönliche Einstellungen** — Themen Ocean Blue, Forest, Lavender und Sunset Orange, heller/dunkler Modus, Schriftgröße (Standard, 115%, 130%), Datensparen und das eingeschaltete Halten des Kartenbildschirms.
- **Unterscheidung von Fehlerzuständen** — API-Fehler, nicht abgedeckte Regionen und leere Ankunftslisten wegen Betriebsende werden jeweils getrennt erläutert.

<p align="center">
  <img src="docs/media/arrival.svg" width="32%" alt="Illustration des Bildschirms mit Busankunftsinformationen" />
  <img src="docs/media/map.svg" width="32%" alt="Illustration der Busposition auf der NAVER-Karte" />
  <img src="docs/media/favorites.svg" width="32%" alt="Illustration von Favoriten und Widgets" />
</p>
<p align="center"><sub>Dies sind Illustrationen der Funktionen, keine Aufnahmen der tatsächlichen App-Bildschirme.</sub></p>

## Architecture

```mermaid
flowchart LR
    UI["Compose UI<br/>Start · Suche · Ankunft · Karte · Nutzer"] --> VM["BusViewModel<br/>StateFlow"]
    VM --> REPO["BusRepository<br/>Cache · fallback"]
    REPO --> BIS["Andong BIS<br/>(kein Schlüssel nötig)"]
    REPO --> TAGO["TAGO-Bus-API<br/>(eigener Schlüssel)"]
    REPO --> DB[("Room<br/>Favoriten · Cache")]
    REPO --> ALG["algorithm<br/>Kalman · ETA · Aktualisierungsintervall"]
    ALG --> MAP["NAVER Maps SDK"]
    REPO --> W["Homescreen-Widgets<br/>WorkManager"]
    REPO --> C["Foreground-Service für den Arbeitsweg"]
```

- Andong: zuerst BIS, bei Fehler TAGO als Ausweichabfrage. Yecheon: TAGO.
- Wenn die Abfrage einer Region fehlschlägt oder kein TAGO-Schlüssel vorhanden ist, bleiben die Ergebnisse der anderen Region erhalten, und die nicht abfragbare Region wird angezeigt.
- Das Live-Abfrageintervall ändert sich je nach Busentfernung und ETA zwischen 3 und 30 Sekunden, und Abfragen laufen nur auf dem aktiven Bildschirm.

## Quickstart / Build

Voraussetzungen: Android Studio, Android SDK Platform 35, JDK 17 oder 21 sowie ein Gerät oder Emulator mit Android 8.0 (API 26) oder neuer.

```sh
git clone https://github.com/homesweetlove/YeaAnBus-OpenSource.git
cd YeaAnBus-OpenSource
```

### TAGO-API-Schlüssel einrichten

Ohne TAGO-Schlüssel sind Build und Andong-BIS-Abfrage möglich. Für Yecheon-Abfragen und TAGO-Ausweichabfragen ist ein eigener, im öffentlichen Datenportal genehmigter Schlüssel erforderlich.

1. Kopieren Sie `app/src/keyTemplate/java/kr/yeaan/bus/config/ApiKeys.kt` nach `app/src/main/java/kr/yeaan/bus/config/ApiKeys.kt`.
2. Tragen Sie in der kopierten Datei Ihren eigenen TAGO-**Decoding**-Schlüssel in `TAGO_API_KEY` ein.
3. Bauen Sie die App lokal.

Zugehörige Dienste: [TAGO-Bushaltestelleninformationen](https://www.data.go.kr/data/15098534/openapi.do) · [TAGO-Buslinieninformationen](https://www.data.go.kr/data/15098529/openapi.do) · [TAGO-Busankunftsinformationen](https://www.data.go.kr/data/15098530/openapi.do) · [TAGO-Buspositionsinformationen](https://www.data.go.kr/data/15098533/openapi.do)

### NAVER-Karte einrichten

Um die Kartenfunktionen zu nutzen, tragen Sie Ihre eigene NAVER Maps Client ID in `local.properties` ein und registrieren das Android-Paket `kr.yeaan.bus` in der NAVER-Cloud-Konsole.

```properties
NAVER_MAP_CLIENT_ID=YOUR_NCP_KEY_ID_HERE
```

### Build und Tests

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
- Ergebnisse der Unit-Tests: `app/build/reports/tests/testDebugUnitTest/index.html`
- Lint-Ergebnisse: `app/build/reports/lint-results-debug.html`

Emulator-UI-Tests und echte Andong-BIS-Abfragetests:

```powershell
.\gradlew.bat connectedDebugAndroidTest
.\gradlew.bat connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.liveBis=true"
```

## API-Schlüssel und Datenschutz

- Die persönlichen API-Schlüssel des Entwicklers sind nicht im öffentlichen Repository enthalten. Das aktuelle öffentliche `main` verwendet das Verfahren, Schlüssel vor dem Build in lokale Dateien einzutragen, und keinen Einstellungsbildschirm zur Schlüsseleingabe während der App-Laufzeit.
- Persönliche `ApiKeys.kt`, `local.properties`, Signaturschlüssel (`.signing/`) und Build-Artefakte werden durch `.gitignore` ausgeschlossen.
- Die App stellt TAGO-API-Anfragen direkt vom Gerät des Nutzers. Schlüssel werden nicht an einen von diesem Projekt betriebenen Server gesendet oder dort gesammelt.
- **In einer APK enthaltene API-Schlüssel können mit Analysetools extrahiert werden.** Veröffentlichen oder verteilen Sie keine APK, die mit persönlichen Schlüsseln gebaut wurde.
- Bei Verdacht auf ein Schlüssel-Leck löschen Sie nicht nur die Datei, sondern widerrufen oder erneuern Sie den Schlüssel bei der ausstellenden Stelle.
- Der Gerätestandort wird nur einmal angefordert, wenn der Nutzer die Schaltfläche drückt, und wird nicht gesondert an einen Server gesendet oder in einer Datenbank gespeichert.

Weitere Einzelheiten finden Sie in der [Sicherheitsrichtlinie](SECURITY.md) und der [technischen Dokumentation](docs/TECHNICAL.md).

## Tech Stack

| Bereich | Verwendete Technologien |
|---|---|
| Sprache | Kotlin 2.0.21 |
| UI | Jetpack Compose (BOM 2024.12.01), Material 3 |
| Architektur | MVVM, ViewModel, Coroutines / Flow |
| Netzwerk | Retrofit 2.11.0, OkHttp 4.12.0, Gson |
| Lokale Speicherung | Room 2.6.1 (KSP), SharedPreferences |
| Hintergrund | WorkManager 2.10.0, Foreground Service |
| Karte | NAVER Maps Android SDK 3.23.3 |
| Daten | Andong BIS, TAGO-Bus-APIs des öffentlichen Datenportals |
| Build | Gradle Kotlin DSL, AGP 8.7.3, compileSdk/targetSdk 35, minSdk 26 |
| Tests | JUnit 4, MockWebServer, Compose UI Test, Espresso |

## Repository Structure

```text
.
├── app/src/main/java/kr/yeaan/bus/
│   ├── algorithm/          GPS, Geschwindigkeitsfilter, Kartenprojektion, ETA, Aktualisierungsrichtlinie
│   ├── data/
│   │   ├── local/          Room-Entitäten, DAO, Database
│   │   ├── model/          Anbieterunabhängige Domänenmodelle
│   │   ├── remote/         Retrofit, Auswertung von BIS-/TAGO-Antworten
│   │   └── repository/     Bevorzugte Abfrage, Fallback, Cache, Speicherung
│   ├── location/           Einmalige Standortbestimmung
│   ├── notification/       Foreground-Service für den Arbeitsweg, WorkManager
│   ├── ui/                 ViewModel, Bildschirme (Home/Search/Arrival/Map/User), Einstellungen, Thema
│   ├── widget/             3 Homescreen-Widgets, Widget-Einstellungen
│   └── MainActivity.kt     Compose-Einstieg, Berechtigungen, Navigation
├── app/src/keyTemplate/    ApiKeys.kt-Vorlage ohne Schlüssel
├── app/src/test/           Unit-Tests für Algorithmus, API und Repository
├── app/src/androidTest/    Emulator-Bildschirmtests
├── app/schemas/            Room-Schema
├── docs/                   Technische Dokumentation, Validierungsnachweise, Projektstatus, Illustrationen
└── .github/workflows/      Android CI (assembleDebug, testDebugUnitTest, lintDebug)
```

## Validierungs- und Veröffentlichungsstatus

- Der Entwickler hat den App-Betrieb auf einem physischen Android-Gerät bestätigt.
- Der Entwickler hat echte API-Abfragen und Datenexperimente mit dem eigenen genehmigten TAGO-Schlüssel abgeschlossen.
- Automatisierte Tests und frühere Validierungsnachweise sind in den [Validierungsnachweisen](docs/VALIDATION.md) zusammengefasst.
- Der Abschluss der Validierung auf einem physischen Gerät garantiert weder den Betrieb auf jedem Hersteller oder jeder OS-Version noch eine ETA-Fehlerquote. Genauigkeitswerte, die nicht veröffentlicht wurden, werden nicht willkürlich behauptet.
- Dieses Repository ist eine Quellcode-Veröffentlichung und stellt keine installierbare APK mit persönlichen Schlüsseln bereit.

Umfang der aktuellen öffentlichen Veröffentlichung und bekannte Einschränkungen finden Sie unter [Projektstatus](docs/PROJECT_STATUS.md).

## Dokumentation

- [Projektstatus und öffentlicher Umfang](docs/PROJECT_STATUS.md)
- [Ausführliche technische Dokumentation](docs/TECHNICAL.md)
- [Validierungsnachweise](docs/VALIDATION.md)
- [Hinweise zur Veröffentlichung](docs/RELEASE.md)
- [Sicherheitsrichtlinie](SECURITY.md)
- [MIT-Lizenz](LICENSE)

<p align="center"><sub>Fahrten zwischen Andong und Yecheon etwas leichter machen · Open-Source-Portfolio</sub></p>
