# NORMATECH v0.2.0 — OTN Santiago de Cuba - Guantánamo

Aplicación web offline-first, mobile-first y sin dependencias externas.

## Archivos del sitio
- `index.html`: interfaz y lógica principal.
- `manifest.webmanifest`: identidad PWA, rutas e iconos.
- `sw.js`: caché offline de la interfaz.
- `icons/`: iconos PWA de 192 y 512 px.

## Publicar desde Android (sin PC)
1. Descarga y descomprime `NORMATECH_v0.2.0_GitHub_PWA.zip` con el gestor de archivos de Android.
2. Abre `https://github.com` en Chrome e inicia sesión o crea una cuenta.
3. Crea un repositorio llamado `normatech-otn`. Para GitHub Free, déjalo **Public**. No subas datos institucionales reales: solo el código de la aplicación.
4. Entra en el repositorio y pulsa **Add file → Upload files**. En el selector de Android entra en la carpeta `NORMATECH_v2` y selecciona el CONTENIDO de esa carpeta (index.html, manifest.webmanifest, sw.js, README.md, VERSION.txt e `icons/`). No subas la carpeta contenedora `NORMATECH_v2` como un nivel adicional: `index.html` debe quedar en la raíz del repositorio.
5. Confirma con **Commit changes** en la rama `main`.
6. En el repositorio entra en **Settings → Pages**.
7. En **Build and deployment**, selecciona **Deploy from a branch**. En Branch elige `main` y carpeta `/(root)`. Pulsa **Save**.
8. Espera a que GitHub publique el sitio. En **Settings → Pages** aparecerá **Visit site**. La dirección tendrá esta forma: `https://TU-USUARIO.github.io/normatech-otn/`.

## Generar APK desde Android
1. Abre la URL publicada en Chrome Android y confirma que NORMATECH carga correctamente por HTTPS.
2. Abre `https://www.pwabuilder.com/` en otra pestaña y pega la URL de NORMATECH. Ejecuta el análisis.
3. Selecciona **Package for stores → Android → Generate Package → Other Android**.
4. Para la primera compilación selecciona una clave de firma nueva (**New**). Guarda el archivo de clave y las contraseñas en un lugar seguro. Perder la clave puede impedir instalar actualizaciones sobre esa misma app.
5. Pulsa **Download Package**. Descarga el ZIP, extráelo con el gestor de archivos Android y localiza el archivo `.apk`.
6. Toca el APK e instala. Android puede pedir autorización temporal para que Chrome o el gestor de archivos instale aplicaciones desconocidas.
7. Para que la TWA se abra sin la barra del navegador, configura Digital Asset Links. PWABuilder proporciona los datos de la aplicación y la huella de la clave. Crea en GitHub el archivo `.well-known/assetlinks.json` con el contenido exacto generado y publícalo en el mismo dominio. No inventes la huella SHA-256.

## Actualizar NORMATECH
- Modifica los archivos del repositorio desde GitHub en Android y confirma los cambios en `main`.
- GitHub Pages vuelve a publicar los archivos estáticos.
- El service worker comprueba recursos actualizados cuando hay conexión y conserva una copia en caché para el uso offline.
- Si cambia la clave de firma o el identificador de paquete, puede dejar de ser una actualización compatible con la instalación anterior. Conserva siempre la misma clave para futuras versiones.

## Datos y sincronización futura
- Los registros se guardan localmente en IndexedDB de cada dispositivo. GitHub Pages publica archivos estáticos: **no** es una base de datos ni un servidor API.
- La sincronización multi-dispositivo todavía no está activa. Requerirá un backend HTTPS, autenticación por usuario/rol, auditoría, resolución de conflictos y copias en servidor.
- No incluyas datos personales reales, contraseñas, claves de licencias ni inventario sensible en GitHub. Un repositorio público y su sitio publicado son visibles en Internet.
- Exporta periódicamente la copia JSON desde NORMATECH y guárdala en un lugar seguro.

## Limitaciones de v0.2.0
- Se necesita una primera carga con Internet para instalar y llenar la caché del service worker. Después, la aplicación puede abrirse offline si los recursos ya quedaron cacheados.
- IndexedDB está aislado por navegador/instalación y no sincroniza entre teléfonos.
- El PIN actual no cifra toda la base de datos. La bóveda AES-GCM, el programador automático de antivirus y la sincronización real quedan para etapas posteriores.
- El APK TWA abre el sitio publicado; no incorpora una copia autónoma de todos los archivos. Debe haber cargado y cacheado NORMATECH al menos una vez para poder continuar offline.
