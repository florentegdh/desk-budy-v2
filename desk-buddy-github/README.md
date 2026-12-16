# Desk Buddy (proyecto para GitHub)

Proyecto de Desk Buddy preparado para generar un APK Android mediante GitHub Actions.

## Qué incluye

- `www/index.html`: aplicación web original con el temporizador de enfoque rediseñado.
- `capacitor.config.ts`: configuración de Capacitor con el identificador `com.deskbuddy.app`.
- `.github/workflows/build-apk.yml`: genera un APK de depuración automáticamente al subir cambios a `main`/`master` o al ejecutar el flujo manualmente.

## Cómo subirlo a GitHub

1. Crea un repositorio nuevo en GitHub.
2. Descomprime este paquete en tu ordenador.
3. Sube **el contenido** de la carpeta (incluidos `.github`, `www`, `package.json` y `capacitor.config.ts`) a la raíz del repositorio.
4. Abre la pestaña **Actions** del repositorio.
5. Espera a que termine **Build Desk Buddy APK**. También puedes iniciarlo con **Run workflow**.
6. En la ejecución completada, baja a **Artifacts** y descarga `desk-buddy-apk`. Dentro estará `app-debug.apk`.

## Compilar localmente (opcional)

Necesitas Node.js 22, Java 21 y Android SDK configurado:

```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

El APK se genera en `android/app/build/outputs/apk/debug/app-debug.apk`.

## Nota importante

Este paquete reconstruye la envoltura Android con Capacitor usando el HTML que has proporcionado. No contiene el proyecto Android Studio original ni sus fuentes nativas; por tanto, no puede garantizar conservar comportamientos nativos que dependieran de código no incluido en el HTML. El APK generado por GitHub Actions será de depuración y estará firmado con una clave de depuración, no con la misma firma que una versión publicada anteriormente.
