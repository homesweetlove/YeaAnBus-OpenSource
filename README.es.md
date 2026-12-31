<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <strong>Español</strong> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

<p align="center">
  <img src="docs/media/hero.svg" width="100%" alt="예안버스 — ilustración de llegadas de autobús en Android, en azul marino y ámbar" />
</p>

<p align="center">
  <a href="https://github.com/homesweetlove/YeaAnBus-OpenSource/actions/workflows/android.yml"><img alt="Android CI" src="https://github.com/homesweetlove/YeaAnBus-OpenSource/actions/workflows/android.yml/badge.svg?branch=main" /></a>
  <img alt="Kotlin 2.0" src="https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" />
  <img alt="Android 8.0+ (API 26)" src="https://img.shields.io/badge/Android-8.0%2B%20(API%2026)-3DDC84?style=flat-square&logo=android&logoColor=white" />
  <img alt="NAVER Maps SDK" src="https://img.shields.io/badge/NAVER%20Maps-SDK%203.23.3-03C75A?style=flat-square" />
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-E5A642?style=flat-square" /></a>
</p>

# 예안버스 (YeaAnBus) — aplicación Android de llegadas de autobús en Andong y Yecheon

**YeaAnBus (예안버스)** es una aplicación Android de autobuses de código abierto para consultar, en una sola app, la búsqueda de paradas, la información de llegada y la ubicación en tiempo real de los autobuses en la zona de Andong y Yecheon. Está hecha con Kotlin y Jetpack Compose, y usa Andong BIS, las API de autobuses TAGO del Portal de Datos Públicos y el NAVER Maps Android SDK.

Una aplicación Android de código abierto de llegadas de autobús para Andong y Yecheon, Corea del Sur: búsqueda de paradas y rutas, horarios de llegada, ubicaciones de autobuses en vivo en un mapa de NAVER, favoritos y widgets de la pantalla de inicio.

> **Aviso sobre el código fuente público:** este repositorio es la publicación de código abierto con las claves API personales y las credenciales del mapa eliminadas. El desarrollador ha completado el funcionamiento de la app en un dispositivo Android físico y las consultas reales a la API TAGO y los experimentos de datos. Sin embargo, este registro no implica una certificación para todas las combinaciones de dispositivo y sistema operativo, ni una garantía de la precisión de la predicción de llegadas. Las imágenes SVG del repositorio son ilustraciones de las funciones, no capturas reales de la app, y no se publican APK que contengan claves personales.

## Features

- **Búsqueda combinada de Andong y Yecheon** — Busca paradas y rutas de ambas regiones juntas, sin seleccionar una región por separado. Las paradas cercanas también se muestran en orden de distancia combinando ambas regiones, y el nombre de la región aparece en cada fila de resultados.
- **Consulta de llegadas de autobús** — Andong consulta primero Andong BIS y, si la solicitud falla, recurre a TAGO. Yecheon se consulta con su propia clave TAGO.
- **Ubicación de autobuses en tiempo real** — La velocidad se estabiliza con un filtro de Kalman unidimensional a partir del GPS del vehículo y, si hay geometría de la vía, la posición se interpola a lo largo de la carretera y se muestra en el mapa.
- **Ayuda a la predicción de llegadas** — Si hay un ETA de la API, se aplica tal cual al 70%, y se mezcla al 30% una estimación basada en la distancia restante por carretera, la velocidad reciente y el tiempo de parada en la estación. Los coeficientes son heurísticas previas a la calibración de campo.
- **Mapa de NAVER** — La pestaña del mapa muestra marcadores de paradas en el área visible, y al pulsar una parada se puede elegir un autobús que va a llegar. Al elegir un autobús se muestran la ubicación del vehículo y la línea de la ruta.
- **Panel de desplazamientos con favoritos** — En el inicio se muestran los autobuses que van a llegar a un máximo de 3 paradas favoritas. También se guardan las 12 consultas más recientes.
- **3 widgets de la pantalla de inicio** — Se ofrecen widgets pequeño (1 parada), mediano (2 paradas) y grande (3 paradas) con fondo transparente, y la parada favorita que muestra cada widget se configura por separado.
- **Vista en vivo del desplazamiento** — Cuando el usuario la inicia, la información de llegada de los favoritos se actualiza durante un máximo de 1 hora mediante una notificación de servicio en primer plano. Las notificaciones están configuradas para mostrarse de forma pública en la pantalla de bloqueo, y la visualización real sigue la configuración de notificaciones del teléfono.
- **Ajustes personales** — Temas Ocean Blue, Forest, Lavender y Sunset Orange, modo claro/oscuro, tamaño de letra (predeterminado, 115%, 130%), ahorro de datos y mantener encendida la pantalla del mapa.
- **Distinción de estados de error** — Los errores de API, las regiones no cubiertas y las listas de llegadas vacías por fin del servicio se explican por separado.

<p align="center">
  <img src="docs/media/arrival.svg" width="32%" alt="Ilustración de la pantalla de información de llegada de autobuses" />
  <img src="docs/media/map.svg" width="32%" alt="Ilustración de la ubicación de autobuses en el mapa de NAVER" />
  <img src="docs/media/favorites.svg" width="32%" alt="Ilustración de favoritos y widgets" />
</p>
<p align="center"><sub>Son ilustraciones de las funciones, no capturas de las pantallas reales de la app.</sub></p>

## Architecture

```mermaid
flowchart LR
    UI["Compose UI<br/>Inicio · Búsqueda · Llegada · Mapa · Usuario"] --> VM["BusViewModel<br/>StateFlow"]
    VM --> REPO["BusRepository<br/>caché · fallback"]
    REPO --> BIS["Andong BIS<br/>(no requiere clave)"]
    REPO --> TAGO["API de autobuses TAGO<br/>(clave propia)"]
    REPO --> DB[("Room<br/>favoritos · caché")]
    REPO --> ALG["algorithm<br/>Kalman · ETA · intervalo de actualización"]
    ALG --> MAP["NAVER Maps SDK"]
    REPO --> W["Widgets de la pantalla de inicio<br/>WorkManager"]
    REPO --> C["Servicio en primer plano del desplazamiento"]
```

- Andong: BIS primero; si falla, consulta de respaldo con TAGO. Yecheon: TAGO.
- Si falla la consulta de una región o no hay clave TAGO, se conservan los resultados de la otra región y se indica la región que no se pudo consultar.
- El intervalo de consulta en vivo cambia entre 3 y 30 segundos según la distancia del autobús y el ETA, y las consultas se realizan solo en la pantalla activa.

## Quickstart / Build

Requisitos: Android Studio, Android SDK Platform 35, JDK 17 o 21, y un dispositivo o emulador con Android 8.0 (API 26) o posterior.

```sh
git clone https://github.com/homesweetlove/YeaAnBus-OpenSource.git
cd YeaAnBus-OpenSource
```

### Configuración de la clave API de TAGO

Se puede compilar y consultar Andong BIS sin una clave TAGO. Las consultas de Yecheon y las consultas de respaldo a TAGO requieren su propia clave aprobada en el Portal de Datos Públicos.

1. Copie `app/src/keyTemplate/java/kr/yeaan/bus/config/ApiKeys.kt` a `app/src/main/java/kr/yeaan/bus/config/ApiKeys.kt`.
2. Introduzca su propia clave TAGO **Decoding** en `TAGO_API_KEY` del archivo copiado.
3. Compile la app en local.

Servicios relacionados: [información de paradas de autobús TAGO](https://www.data.go.kr/data/15098534/openapi.do) · [información de rutas de autobús TAGO](https://www.data.go.kr/data/15098529/openapi.do) · [información de llegadas de autobús TAGO](https://www.data.go.kr/data/15098530/openapi.do) · [información de ubicación de autobuses TAGO](https://www.data.go.kr/data/15098533/openapi.do)

### Configuración del mapa de NAVER

Para usar las funciones del mapa, ponga su propio NAVER Maps Client ID en `local.properties` y registre el paquete Android `kr.yeaan.bus` en la consola de NAVER Cloud.

```properties
NAVER_MAP_CLIENT_ID=YOUR_NCP_KEY_ID_HERE
```

### Compilación y pruebas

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
- Resultados de las pruebas unitarias: `app/build/reports/tests/testDebugUnitTest/index.html`
- Resultados de Lint: `app/build/reports/lint-results-debug.html`

Pruebas de UI en el emulador y pruebas de consulta real a Andong BIS:

```powershell
.\gradlew.bat connectedDebugAndroidTest
.\gradlew.bat connectedDebugAndroidTest "-Pandroid.testInstrumentationRunnerArguments.liveBis=true"
```

## Claves API y privacidad

- Las claves API personales del desarrollador no están incluidas en el repositorio público. El `main` público actual usa el método de poner las claves en archivos locales antes de la compilación, no una pantalla de ajustes para introducir claves mientras la app está en ejecución.
- El `ApiKeys.kt` personal, `local.properties`, las claves de firma (`.signing/`) y los artefactos de compilación se excluyen con `.gitignore`.
- La app solicita la API TAGO directamente desde el dispositivo del usuario. Las claves no se envían ni se recopilan en un servidor operado por este proyecto.
- **Las claves API incluidas en un APK pueden extraerse con herramientas de análisis.** No publique ni distribuya un APK compilado con claves personales.
- Si se sospecha una filtración de la clave, no se limite a borrar el archivo: revoque o vuelva a emitir la clave en la entidad emisora.
- La ubicación del dispositivo se solicita solo una vez cuando el usuario pulsa el botón, y no se envía por separado a un servidor ni se guarda en una base de datos.

Para más detalles, consulte la [política de seguridad](SECURITY.md) y la [documentación técnica](docs/TECHNICAL.md).

## Tech Stack

| Área | Tecnologías usadas |
|---|---|
| Lenguaje | Kotlin 2.0.21 |
| UI | Jetpack Compose (BOM 2024.12.01), Material 3 |
| Arquitectura | MVVM, ViewModel, Coroutines / Flow |
| Red | Retrofit 2.11.0, OkHttp 4.12.0, Gson |
| Almacenamiento local | Room 2.6.1 (KSP), SharedPreferences |
| Segundo plano | WorkManager 2.10.0, Foreground Service |
| Mapa | NAVER Maps Android SDK 3.23.3 |
| Datos | Andong BIS, API de autobuses TAGO del Portal de Datos Públicos |
| Compilación | Gradle Kotlin DSL, AGP 8.7.3, compileSdk/targetSdk 35, minSdk 26 |
| Pruebas | JUnit 4, MockWebServer, Compose UI Test, Espresso |

## Repository Structure

```text
.
├── app/src/main/java/kr/yeaan/bus/
│   ├── algorithm/          GPS, filtro de velocidad, proyección de mapa, ETA, política de actualización
│   ├── data/
│   │   ├── local/          Entidades Room, DAO, Database
│   │   ├── model/          Modelos de dominio independientes del proveedor
│   │   ├── remote/         Retrofit, interpretación de respuestas BIS/TAGO
│   │   └── repository/     Consulta preferente, fallback, caché, almacenamiento
│   ├── location/           Obtención de ubicación de un solo uso
│   ├── notification/       Servicio en primer plano del desplazamiento, WorkManager
│   ├── ui/                 ViewModel, pantallas (Home/Search/Arrival/Map/User), ajustes, tema
│   ├── widget/             3 widgets de la pantalla de inicio, ajustes del widget
│   └── MainActivity.kt     Entrada de Compose, permisos, navegación
├── app/src/keyTemplate/    Plantilla de ApiKeys.kt sin claves
├── app/src/test/           Pruebas unitarias de algoritmo, API y Repository
├── app/src/androidTest/    Pruebas de pantalla en el emulador
├── app/schemas/            Esquema de Room
├── docs/                   Documentación técnica, registros de validación, estado del proyecto, ilustraciones
└── .github/workflows/      Android CI (assembleDebug, testDebugUnitTest, lintDebug)
```

## Estado de validación y publicación

- El desarrollador verificó el funcionamiento de la app en un dispositivo Android físico.
- El desarrollador completó consultas reales a la API y experimentos de datos con su propia clave TAGO aprobada.
- Las pruebas automatizadas y los registros de validación anteriores están resumidos en los [registros de validación](docs/VALIDATION.md).
- Haber completado la validación en un dispositivo físico no garantiza el funcionamiento en todos los fabricantes o versiones del sistema operativo, ni una tasa de error del ETA. No se afirma de forma arbitraria una precisión cuyas cifras no se han publicado.
- Este repositorio es una publicación del código fuente y no proporciona un APK instalable que contenga claves personales.

Consulte el [estado del proyecto](docs/PROJECT_STATUS.md) para el alcance de la publicación pública actual y las limitaciones conocidas.

## Documentación

- [Estado del proyecto y alcance público](docs/PROJECT_STATUS.md)
- [Documentación técnica detallada](docs/TECHNICAL.md)
- [Registros de validación](docs/VALIDATION.md)
- [Guía de publicación](docs/RELEASE.md)
- [Política de seguridad](SECURITY.md)
- [Licencia MIT](LICENSE)

<p align="center"><sub>Hacer un poco más cómodo el desplazamiento entre Andong y Yecheon · Portafolio de código abierto</sub></p>
