# MegaMarket — Picker & Delivery

Aplicación Android de **MegaMarket** destinada a dos roles operativos: **PICKER** (preparación de pedidos) y **REPARTIDOR** (entregas). Desarrollada en **Kotlin con Jetpack Compose**, consume la API REST de MegaMarket y mantiene información operativa local para apoyar los flujos de preparación y sincronización.

**Repositorio de destino:** [antonydelacruz199/app_picker_delivery](https://github.com/antonydelacruz199/app_picker_delivery).

> **Ubicación de este README:** `picker/README.md`, junto a `picker/build.gradle.kts`. Este directorio es un **módulo Android**, no un proyecto Gradle independiente por sí solo: depende de `:modelo` y de la configuración Gradle de la raíz.

## Funcionalidades

### Picker

- Consultar pedidos disponibles y asignados para preparación.
- Visualizar el detalle del pedido y las líneas por preparar.
- Escanear códigos de barras y registrar confirmaciones de productos.
- Marcar productos faltantes o gestionar líneas según las reglas del backend.
- Consultar y proponer sustituciones, o emitir avisos por falta de stock.
- Guardar información operativa local y sincronizar operaciones pendientes cuando corresponda.

### Repartidor

- Consultar pedidos asignados para reparto y su detalle.
- Registrar la entrega con fotografía de evidencia y ubicación.
- Enviar imágenes mediante la API REST.
- Consultar y confirmar operaciones de cobro cuando el servidor lo permita.

Los permisos, las asignaciones y las transiciones de estado se validan en el **servidor**, no únicamente en la interfaz.

## Tecnologías

| Componente | Tecnología |
| --- | --- |
| Lenguaje | Kotlin |
| Interfaz | Jetpack Compose / Material 3 |
| Presentación | MVVM, `ViewModel`, `StateFlow` |
| API remota | Retrofit y OkHttp |
| Persistencia local | Room |
| Sincronización | WorkManager |
| Cámara y escaneo | CameraX y ML Kit Barcode Scanning |
| QR | ZXing |
| Compilación | Gradle Kotlin DSL |
| Backend | API Node.js/Express alojada en Render |
| Base central | PostgreSQL en Neon, accesible solo desde la API |

Configuración declarada en `build.gradle.kts`: **minSdk 24**, **targetSdk 37**, **compileSdk 37**, `applicationId = "com.megamarket.picker"`.

## Estructura del módulo `picker/`

```text
picker/
├── src/
│   ├── main/
│   │   ├── AndroidManifest.xml
│   │   ├── java/com/megamarket/picker/
│   │   │   ├── MainActivity.kt
│   │   │   ├── MegaMarketPickerApplication.kt
│   │   │   ├── data/
│   │   │   │   ├── local/         # Room, DAO y almacenamiento local
│   │   │   │   ├── remote/        # Retrofit, ApiService y DTO
│   │   │   │   └── repository/    # Acceso a datos y sincronización
│   │   │   ├── di/                # AppContainer
│   │   │   ├── model/
│   │   │   ├── state/             # Estados de la interfaz
│   │   │   ├── viewmodel/
│   │   │   ├── ui/
│   │   │   │   ├── navigation/
│   │   │   │   ├── screens/
│   │   │   │   │   ├── picker/
│   │   │   │   │   ├── repartidor/
│   │   │   │   │   └── sesion/
│   │   │   │   ├── components/
│   │   │   │   └── theme/
│   │   │   └── worker/
│   │   └── res/
│   └── test/
├── build.gradle.kts
├── proguard-rules.pro
├── .gitignore
└── README.md
```

**Flujo MVVM:** pantalla Compose → ViewModel → repositorio → Room o Retrofit → API REST. La aplicación **no se conecta directamente a Neon**.

## Dependencia del módulo `modelo`

El módulo `picker` declara en su `build.gradle.kts`:

```kotlin
implementation(project(":modelo"))
```

Por eso, **si vas a separar el proyecto para subirlo a `app_picker_delivery`, no basta con subir únicamente el contenido de `picker/`**. Para que el repositorio pueda compilar por sí solo, conserva esta estructura en la raíz del nuevo repositorio:

```text
app_picker_delivery/
├── picker/             # Este módulo, con sus fuentes y recursos
├── modelo/             # Biblioteca Android compartida
├── gradle/             # Catálogo de versiones y Gradle Wrapper
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradlew
└── gradlew.bat
```

En el archivo `settings.gradle.kts` de la raíz, conserva los bloques originales `pluginManagement` y `dependencyResolutionManagement`, y declara solo los módulos correspondientes:

```kotlin
rootProject.name = "MegaMarketPickerDelivery"
include(":picker")
include(":modelo")
```

Puedes dejar este README en `picker/` y agregar otro README general en la raíz si lo necesitas.

## Configuración de la API

En el **archivo `local.properties` de la raíz del proyecto Gradle**, configura:

```properties
MEGAMARKET_API_BASE_URL=https://megamarket-api.onrender.com/
```

Para una API local en el emulador Android, puedes utilizar `http://10.0.2.2:8020/`, siempre que el backend esté activo en ese puerto. `local.properties` es local y **no debe subirse a GitHub**.

## Compilar y probar

Desde la **raíz del proyecto Gradle**, no desde `picker/`:

```powershell
.\gradlew.bat :picker:assembleDebug
.\gradlew.bat :picker:testDebugUnitTest
```

Para instalar la versión de desarrollo en un emulador o dispositivo conectado:

```powershell
.\gradlew.bat :picker:installDebug
```

La instalación requiere el SDK Android y un JDK compatibles con el Gradle Wrapper y las versiones configuradas.

## Conexión y sincronización

- Las solicitudes de red se realizan mediante Retrofit, siguiendo los contratos de `data/remote/ApiService.kt`.
- La base local `megamarket_picker.db` utiliza Room para almacenar información de preparación.
- `SincronizacionPickingWorker` usa WorkManager para reintentar operaciones pendientes cuando hay conexión.
- Los cambios de estado, escaneos y entregas deben respetar los identificadores de operación y reglas de idempotencia del backend.

## Seguridad

- Las llamadas remotas deben utilizar autenticación y autorización por rol en la API.
- No publicar claves privadas, archivos de firma, contraseñas, tokens de sesión ni `local.properties`.
- Cámara y ubicación se utilizan para las funciones de escaneo y evidencia de entrega.
- Antes de distribuir una versión de producción, configurar adecuadamente la firma de publicación: la configuración actual de Gradle utiliza firma de depuración para `release`.

## Repositorios relacionados

- [App Picker & Delivery](https://github.com/antonydelacruz199/app_picker_delivery)
- [App Cliente](https://github.com/antonydelacruz199/app_cliente)
- [MegaMarket — API operativa en Render](https://github.com/antonydelacruz199/MegaMarket)
- [Repositorio previsto de API independiente](https://github.com/antonydelacruz199/api_rest_supermarket)

**Nota:** este documento describe el módulo Picker/Delivery tal como está estructurado; la compilación independiente debe verificarse después de copiar los módulos compartidos y los archivos Gradle al nuevo repositorio.
