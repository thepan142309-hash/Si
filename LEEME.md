# Último en pie — compilación APK con GitHub

## Cómo generar el APK
1. Entra a https://github.com y crea una cuenta o inicia sesión.
2. Pulsa **New repository**. Nombre sugerido: `ultimo-en-pie`. Déjalo como **Public** o **Private** y crea el repositorio.
3. En el repositorio, pulsa **Add file → Upload files**.
4. Descomprime este ZIP y sube TODO lo que contiene, incluida la carpeta oculta `.github`.
   - Si no aparece `.github`, activa mostrar archivos ocultos o crea esa carpeta manualmente en GitHub y dentro `workflows/android.yml`.
5. Pulsa **Commit changes**.
6. Abre la pestaña **Actions** del repositorio. Espera a que termine el flujo **Compilar APK Android** (puede tardar unos minutos).
7. Entra en la ejecución completada, baja a **Artifacts** y descarga `ultimo-en-pie-apk`.
8. Descomprime ese ZIP: dentro estará `app-debug.apk`. Ábrelo en tu Android para instalarlo. Android podría pedir permiso para instalar desde esa fuente.

## Si Actions no aparece
En el repositorio abre **Settings → Actions → General** y permite las acciones. Luego vuelve a **Actions** y ejecuta el flujo manualmente con **Run workflow**.

## Nota
GitHub compila el APK en sus servidores. Este paquete contiene el juego web y la configuración que genera el proyecto Android durante la compilación; no contiene todavía un APK ya compilado.
