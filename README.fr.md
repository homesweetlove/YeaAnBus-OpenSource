<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <a href="./README.es.md">Español</a> |
  <a href="./README.de.md">Deutsch</a> |
  <strong>Français</strong>
</p>

<p align="center">
  <img src="docs/media/hero.svg" width="100%" alt="예안버스 — illustration Android des arrivées de bus en bleu marine et ambre" />
</p>

<p align="center">
  <a href="https://github.com/homesweetlove/YeaAnBus-OpenSource/actions/workflows/android.yml"><img alt="Android CI" src="https://github.com/homesweetlove/YeaAnBus-OpenSource/actions/workflows/android.yml/badge.svg?branch=main" /></a>
  <img alt="Kotlin 2.0" src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" />
  <img alt="Android 8.0+ (API 26)" src="https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-3DDC84?style=flat-square&logo=android&logoColor=white" />
  <img alt="NAVER Maps SDK" src="https://img.shields.io/badge/NAVER%20Maps-SDK%203.23.3-03C75A?style=flat-square" />
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-E5A642?style=flat-square" /></a>
</p>

# 예안버스 (YeaAnBus) — application Android d’arrivées de bus à Andong et Yecheon

**YeaAnBus (예안버스)** est une application Android de bus open source permettant de consulter, dans une seule application, la recherche d’arrêts, les informations d’arrivée et la position en temps réel des bus dans la zone d’Andong et de Yecheon. Elle est réalisée avec Kotlin et Jetpack Compose, et utilise Andong BIS, les API bus TAGO du portail de données publiques et le NAVER Maps Android SDK.

Une application Android open source d’arrivées de bus pour Andong et Yecheon, en Corée du Sud : recherche d’arrêts et de lignes, horaires d’arrivée, positions des bus en direct sur une carte NAVER, favoris et widgets de l’écran d’accueil.

> **Avis sur le code source public :** ce dépôt est la publication open source dont les clés API personnelles et les identifiants de carte ont été retirés. Le développeur a mené à bien le fonctionnement de l’application sur un appareil Android physique ainsi que des interrogations réelles de l’API TAGO et des expériences de données. Toutefois, cet enregistrement ne constitue ni une certification pour toutes les combinaisons d’appareil et de système d’exploitation, ni une garantie de la précision de la prédiction d’arrivée. Les images SVG du dépôt sont des illustrations des fonctionnalités, et non des captures réelles de l’application ; les APK contenant des clés personnelles ne sont pas publiés.

## Features

- **Recherche combinée Andong et Yecheon** — Les arrêts et les lignes des deux régions sont recherchés ensemble, sans sélectionner une région séparément. Les arrêts proches sont également affichés par distance en combinant les deux régions, et le nom de la région apparaît sur chaque ligne de résultat.
- **Consultation des arrivées de bus** — Andong interroge d’abord Andong BIS et bascule vers TAGO si la requête échoue. Yecheon est interrogé avec votre propre clé TAGO.
- **Position des bus en temps réel** — La vitesse est stabilisée par un filtre de Kalman unidimensionnel à partir du GPS du véhicule ; si la géométrie de la route est disponible, la position est interpolée le long de la route et affichée sur la carte.
- **Aide à la prédiction d’arrivée** — Si un ETA d’API est disponible, il est appliqué tel quel à 70%, et une estimation fondée sur la distance routière restante, la vitesse récente et le temps d’arrêt à la station est mélangée à 30%. Les coefficients sont des heuristiques antérieures à un calibrage sur le terrain.
- **Carte NAVER** — L’onglet carte affiche les marqueurs d’arrêts dans la zone visible, et un appui sur un arrêt permet de choisir un bus qui va arriver. Le choix d’un bus affiche la position du véhicule et le tracé de la ligne.
- **Tableau de bord trajets avec favoris** — Les bus à l’arrivée pour au plus 3 arrêts favoris sont affichés sur l’accueil. Les 12 consultations les plus récentes sont également enregistrées.
- **3 widgets d’écran d’accueil** — Des widgets petit (1 arrêt), moyen (2 arrêts) et grand (3 arrêts) à fond transparent sont fournis, et l’arrêt favori affiché par chaque widget se configure séparément.
- **Vue en direct du trajet** — Lorsque l’utilisateur la démarre, les informations d’arrivée des favoris sont mises à jour pendant au plus 1 heure via une notification de service au premier plan. Les notifications sont configurées pour s’afficher publiquement sur l’écran de verrouillage, et l’affichage réel suit les réglages de notification du téléphone.
- **Réglages personnels** — Thèmes Ocean Blue, Forest, Lavender et Sunset Orange, mode clair/sombre, taille de police (par défaut, 115%, 130%), économie de données et maintien de l’écran de la carte allumé.
- **Distinction des états d’erreur** — Les erreurs d’API, les régions non couvertes et les listes d’arrivées vides en raison de la fin de service sont expliquées séparément.

<p align="center">
  <img src="docs/media/arrival.svg" width="32%" alt="Illustration de l’écran d’informations d’arrivée des bus" />
  <img src="docs/media/map.svg" width="32%" alt="Illustration de la position des bus sur la carte NAVER" />
  <img src="docs/media/favorites.svg" width="32%" alt="Illustration des favoris et des widgets" />
</p>
<p align="center"><sub>Il s’agit d’illustrations des fonctionnalités, et non de captures des écrans réels de l’application.</sub></p>

## Architecture

```mermaid
flowchart LR
    UI["Compose UI<br/>Accueil · Recherche · Arrivée · Carte · Utilisateur"] --> VM["BusViewModel<br/>StateFlow"]
    VM --> REPO["BusRepository<br/>cache · fallback"]
    REPO --> BIS["Andong BIS<br/>(clé non requise)"]
    REPO --> TAGO["API bus TAGO<br/>(clé personnelle)"]
    REPO --> DB[("Room<br/>favoris · cache")]
    REPO --> ALG["algorithm<br/>Kalman · ETA · intervalle de rafraîchissement"]
    ALG --> MAP["NAVER Maps SDK"]
    REPO --> W["Widgets d’écran d’accueil<br/>WorkManager"]
    REPO --> C["Service au premier plan du trajet"]
```

- Andong : BIS d’abord, puis TAGO en repli en cas d’échec. Yecheon : TAGO.
- Si la consultation d’une région échoue ou s’il n’y a pas de clé TAGO, les résultats de l’autre région sont conservés, et la région qui n’a pas pu être interrogée est indiquée.
- L’intervalle de consultation en direct varie entre 3 et 30 secondes selon la distance du bus et l’ETA, et les consultations n’ont lieu que sur l’écran actif.

## Quickstart / Build

Prérequis : Android Studio, Android SDK Platform 35, JDK 17 ou 21, et un appareil ou un émulateur sous Android 8.0 (API 26) ou version ultérieure.

```sh
git clone https://github.com/homesweetlove/YeaAnBus-OpenSource.git
cd YeaAnBus-OpenSource
```

### Configuration de la clé API TAGO

La compilation et la consultation d’Andong BIS sont possibles sans clé TAGO. Les consultations de Yecheon et les consultations de repli TAGO nécessitent votre propre clé approuvée sur le portail de données publiques.

1. Copiez `app/src/keyTemplate/java/kr/yeaan/bus/config/ApiKeys.kt` vers `app/src/main/java/kr/yeaan/bus/config/ApiKeys.kt`.
2. Saisissez votre propre clé TAGO **Decoding** dans `TAGO_API_KEY` du fichier copié.
3. Compilez l’application en local.

Services associés : [informations sur les arrêts de bus TAGO](https://www.data.go.kr/data/15098534/openapi.do) · [informations sur les lignes de bus TAGO](https://www.data.go.kr/data/15098529/openapi.do) · [informations d’arrivée des bus TAGO](https://www.data.go.kr/data/15098530/openapi.do) · [informations de position des bus TAGO](https://www.data.go.kr/data/15098533/openapi.do)

### Configuration de la carte NAVER

Pour utiliser les fonctions de carte, indiquez votre propre NAVER Maps Client ID dans `local.properties`, et enregistrez le package Android `kr.yeaan.bus` dans la console NAVER Cloud.

```properties
NAVER_MAP_CLIENT_ID=YOUR_NCP_KEY_ID_HERE
```

### Compilation et tests

macOS/Linux :

```sh
chmod +x gradlew
./gradlew assembleDebug testDebugUnitTest lintDebug
```

Windows :

```powershell
.\gradlew.bat assembleDebug testDebugUnitTest lintDebug
```

- APK : `app/build/outputs/apk/debug/app-debug.apk`
- Résultats des tests unitaires : `app/build/reports/tests/testDebugUnitTest/index.html`
- Résultats Lint : `app/build/reports/lint-results-debug.html`

Tests d’interface sur émulateur et tests de consultation réelle d’Andong BIS :

```powershell
.\gradlew.bat connectedDebugAndroidTest
.\gradlew.bat connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.liveBis=true"
```

## Clés API et confidentialité

- Les clés API personnelles du développeur ne figurent pas dans le dépôt public. Le `main` public actuel utilise la méthode consistant à placer les clés dans des fichiers locaux avant la compilation, et non un écran de réglages pour saisir les clés pendant l’exécution de l’application.
- Le fichier personnel `ApiKeys.kt`, `local.properties`, les clés de signature (`.signing/`) et les artefacts de compilation sont exclus par `.gitignore`.
- L’application interroge l’API TAGO directement depuis l’appareil de l’utilisateur. Les clés ne sont ni envoyées ni collectées par un serveur exploité par ce projet.
- **Les clés API incluses dans un APK peuvent être extraites avec des outils d’analyse.** Ne publiez pas et ne distribuez pas un APK compilé avec des clés personnelles.
- Si une fuite de clé est suspectée, ne vous contentez pas de supprimer le fichier : révoquez ou réémettez la clé auprès de l’organisme émetteur.
- La position de l’appareil n’est demandée qu’une seule fois lorsque l’utilisateur appuie sur le bouton, et n’est ni envoyée séparément à un serveur ni enregistrée dans une base de données.

Pour plus de détails, consultez la [politique de sécurité](SECURITY.md) et la [documentation technique](docs/TECHNICAL.md).

## Tech Stack

| Domaine | Technologies utilisées |
|---|---|
| Langage | Kotlin 2.0.21 |
| UI | Jetpack Compose (BOM 2024.12.01), Material 3 |
| Architecture | MVVM, ViewModel, Coroutines / Flow |
| Réseau | Retrofit 2.11.0, OkHttp 4.12.0, Gson |
| Stockage local | Room 2.6.1 (KSP), SharedPreferences |
| Arrière-plan | WorkManager 2.10.0, Foreground Service |
| Carte | NAVER Maps Android SDK 3.23.3 |
| Données | Andong BIS, API bus TAGO du portail de données publiques |
| Compilation | Gradle Kotlin DSL, AGP 8.7.3, compileSdk/targetSdk 35, minSdk 26 |
| Tests | JUnit 4, MockWebServer, Compose UI Test, Espresso |

## Repository Structure

```text
.
├── app/src/main/java/kr/yeaan/bus/
│   ├── algorithm/          GPS, filtre de vitesse, projection cartographique, ETA, politique de rafraîchissement
│   ├── data/
│   │   ├── local/          Entités Room, DAO, Database
│   │   ├── model/          Modèles de domaine indépendants du fournisseur
│   │   ├── remote/         Retrofit, interprétation des réponses BIS/TAGO
│   │   └── repository/     Consultation prioritaire, fallback, cache, stockage
│   ├── location/           Acquisition de position ponctuelle
│   ├── notification/       Service au premier plan du trajet, WorkManager
│   ├── ui/                 ViewModel, écrans (Home/Search/Arrival/Map/User), réglages, thème
│   ├── widget/             3 widgets d’écran d’accueil, réglages des widgets
│   └── MainActivity.kt     Entrée Compose, autorisations, navigation
├── app/src/keyTemplate/    Modèle ApiKeys.kt sans clés
├── app/src/test/           Tests unitaires d’algorithme, d’API et de Repository
├── app/src/androidTest/    Tests d’écran sur émulateur
├── app/schemas/            Schéma Room
├── docs/                   Documentation technique, relevés de validation, état du projet, illustrations
└── .github/workflows/      Android CI (assembleDebug, testDebugUnitTest, lintDebug)
```

## État de validation et de publication

- Le développeur a vérifié le fonctionnement de l’application sur un appareil Android physique.
- Le développeur a mené à bien des interrogations réelles de l’API et des expériences de données avec sa propre clé TAGO approuvée.
- Les tests automatisés et les relevés de validation antérieurs sont récapitulés dans les [relevés de validation](docs/VALIDATION.md).
- Le fait d’avoir terminé la validation sur appareil physique ne garantit ni le fonctionnement sur tous les fabricants ou toutes les versions du système d’exploitation, ni un taux d’erreur de l’ETA. Aucune précision dont les chiffres n’ont pas été publiés n’est affirmée de manière arbitraire.
- Ce dépôt est une publication du code source et ne fournit pas d’APK installable contenant des clés personnelles.

Consultez l’[état du projet](docs/PROJECT_STATUS.md) pour le périmètre de la publication publique actuelle et les limites connues.

## Documentation

- [État du projet et périmètre public](docs/PROJECT_STATUS.md)
- [Documentation technique détaillée](docs/TECHNICAL.md)
- [Relevés de validation](docs/VALIDATION.md)
- [Guide de publication](docs/RELEASE.md)
- [Politique de sécurité](SECURITY.md)
- [Licence MIT](LICENSE)

<p align="center"><sub>Rendre un peu plus simple le trajet entre Andong et Yecheon · Portfolio open source</sub></p>
