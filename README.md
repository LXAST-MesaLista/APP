# MesaLista · app para Android (Firebase)

App de MesaLista para **clientes**, nativa de Android, con **Kotlin y Jetpack
Compose** (Material 3). No guarda reservas: todo lo pide al servidor por su API
`/api/v1`. **Firebase** se usa solo para los **avisos push** (FCM).

| Parte | Repositorio |
|---|---|
| API REST, base de datos y nginx | [Servidor](https://github.com/LXAST-MesaLista/Servidor) |
| Web de clientes y panel del restaurante | [WEB](https://github.com/LXAST-MesaLista/WEB) |
| App Android de los clientes | [APP](https://github.com/LXAST-MesaLista/APP) |
| Despliegue automático | [despliegue-mesalista-ansible](https://github.com/LXAST-MesaLista/despliegue-mesalista-ansible) |

```
App (Kotlin) ──HTTPS, token Bearer──> Servidor /api/v1 ──aviso──> Firebase (FCM) ──> móvil
```

El token de la sesión se guarda **cifrado** (AES-GCM, Android Keystore), sin copias en
la nube, y la versión `release` solo habla por **HTTPS**.

## Descargar e instalar (versión 1.1)

Descarga [`release/MesaLista-1.1.apk`](release/MesaLista-1.1.apk) en un móvil con
Android 8.0 o posterior, ábrelo y permite «Instalar apps desconocidas». Las versiones
siguientes se instalan encima. La 1.0 sigue en
[`release/MesaLista-1.0.apk`](release/MesaLista-1.0.apk).

| Dato | Valor |
|---|---|
| Paquete | `com.mesalista.cliente` · versión 1.1 (versionCode 2) |
| API | `https://mesalista.spaincentral.cloudapp.azure.com/api/v1` |
| SHA-256 del APK | `86891376bc1904de2f45069685a6ada62b2d64681eebcbb829f8dfdc3abff4df` |
| SHA-256 del certificado de firma | `4c533e022a7c4965e1ec45f46012c6e0c0b8110bc0eedeb249a4f27ba856c442` |

## Compilar

Con Android Studio, abrir esta carpeta y pulsar ▶ (Run). Por línea de órdenes (JDK 17),
`./gradlew assembleDebug`: el APK queda en `app/build/outputs/apk/debug/app-debug.apk`.

### Versión para los móviles (release)

Llama a `mesalista.api` de `gradle.properties` y tiene que ir **firmada**. La clave se
crea una vez y no se sube a Git:

```bash
mkdir keystore
keytool -genkeypair -v -keystore keystore/mesalista.jks -alias mesalista -keyalg RSA -keysize 2048 -validity 10000
```

Con sus contraseñas se crea `keystore.properties` en la raíz del proyecto:

```
storeFile=keystore/mesalista.jks
storePassword=<contraseña del almacén>
keyAlias=mesalista
keyPassword=<contraseña de la clave>
```

`./gradlew assembleRelease` deja el APK en `app/build/outputs/apk/release/app-release.apk`.
**Guarda la clave y sus contraseñas:** sin ellas, las versiones nuevas no se instalan
encima de las anteriores.

### Desarrollo con el emulador

La versión `debug` llama a `http://10.0.2.2:8091/api/v1` (este ordenador visto desde el
emulador). Hace falta la API del [Servidor](https://github.com/LXAST-MesaLista/Servidor) arrancada (`npm install`,
`npm start`), con PostgreSQL, un `qr_secret` y `"require_https": false` en su
`config/config.json`.

## Firebase (avisos push)

1. En la [consola de Firebase](https://console.firebase.google.com), añadir una app
   Android con el paquete `com.mesalista.cliente`.
2. Guardar `google-services.json` en `app/` (no se sube a Git). Sin él la app funciona,
   pero sin avisos.
3. La clave de la cuenta de servicio es **secreta** y va en el servidor:
   `sudo mesalista push <archivo.json>`.

Con sesión, la app registra el móvil en el servidor; al cerrarla, lo da de baja. Los
avisos solo traen la fecha, la hora y los comensales. Más detalle en el
[manual de desarrollo](docs/manual-desarrollo.md), apartado 12.

## Carpetas

| Carpeta o archivo | Qué hay |
|---|---|
| `gradle.properties` | Dirección de la API: `mesalista.api` (release) y `mesalista.api.debug` |
| `app/build.gradle.kts` | Versión, librerías, firma y Firebase |
| `app/src/main/java/com/mesalista/cliente/datos/` | Llamadas a la API, sesión cifrada, avisos y enlaces |
| `app/src/main/java/com/mesalista/cliente/ui/` | Pantallas de Compose, navegación y colores (`tema/Tema.kt`) |
| `app/src/main/res/` | Icono, textos y seguridad de red |

## Documentación

| Documento | Qué explica |
|---|---|
| [pantallas.md](docs/pantallas.md) | Qué archivo cambiar para cada pantalla |
| [manual-estilo.md](docs/manual-estilo.md) | Cambiar colores, letra, formas, textos e icono |
| [manual-desarrollo.md](docs/manual-desarrollo.md) | Estructura, API, datos, Firebase y publicación |
| [integracion-tecnologias.md](docs/integracion-tecnologias.md) | Todas las tecnologías del proyecto, con diagramas |
