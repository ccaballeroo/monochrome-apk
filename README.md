# MONOCHROME — Proyecto Android APK

Proyecto Android nativo (Kotlin + WebViewAssetLoader) que empaqueta tu aplicación completa **MONOCHROME** dentro de `app/src/main/assets/index.html`.

## Características incluidas
- **Origen HTTPS seguro (`https://appassets.androidplatform.net/`)**: permite que `IndexedDB`, `unrar.wasm`, `crypto.randomUUID()` y `crypto.subtle` funcionen sin restricciones.
- **Selector múltiple de archivos Android**: `WebChromeClient.onShowFileChooser` habilitado para importar CBZ, CBR, ZIP, RAR, PDF, imágenes y copias JSON.
- **Botón Atrás inteligente**: cierra modales y el lector de cómics antes de salir de la app.

## Opción 1: Obtener el archivo .apk en la nube (sin instalar Android Studio)
1. Sube esta carpeta a un repositorio nuevo en GitHub.
2. Ve a la pestaña **Actions** y ejecuta **Compilar APK (MONOCHROME)**.
3. Descarga el artefacto `monochrome-debug-apk` con el archivo `app-debug.apk` listo para instalar en tu teléfono Android.

## Opción 2: Compilar localmente con Android Studio o Gradle
1. Abre esta carpeta en **Android Studio**.
2. Selecciona **Build → Build Bundle(s) / APK(s) → Build APK(s)** (o ejecuta `gradle assembleDebug`).
3. El APK compilado quedará en `app/build/outputs/apk/debug/app-debug.apk`.
