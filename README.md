# Apps Android: landing de descargas

Página (GitHub Pages) con las últimas versiones de SurfSpot, Playas, PescaSub y CostaQuebrada.
Los APK no se guardan en este repositorio: se publican como **Releases** de este mismo repositorio, una
por versión, con la etiqueta `<id>-v<versión>` (por ejemplo `surfspot-v2.0.1`). La página las lee de la
API de GitHub, así que al publicar una versión nueva no hay que tocar la página.

```
ffpipe.github.io/          ← este repositorio (público)
├── index.html             página (HTML, CSS y JS en un solo fichero)
├── apps.json              qué apps se muestran: nombre, descripción, colores, capturas…
└── logos/                 logo de cada app en SVG y como icono de 512 px (PNG)

<repo de cada app>/        ← privado o público, da igual
└── .github/workflows/publicar-apk.yml   compila, firma y publica la Release aquí
```

## 1. Crear el repositorio de la página

1. En GitHub, crea un repositorio **público** llamado exactamente `ffpipe.github.io` y sube estos
   ficheros a la raíz (el nombre tiene que coincidir con tu usuario para que la página quede en la raíz).
2. Settings → Pages → *Build and deployment*: **Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. En un par de minutos la página está en `https://ffpipe.github.io/`.

Mientras una app no tenga ninguna versión publicada, su tarjeta pone «Próximamente».

## 2. Preparar cada app (una sola vez)

### Keystore de firma
Todas las versiones de una app deben firmarse **siempre con la misma clave**; si no, Android no deja
actualizar encima. Guarda el keystore y sus contraseñas en un sitio seguro (fuera de los repositorios).

```bash
keytool -genkeypair -v -keystore surfspot.jks -alias surfspot -keyalg RSA -keysize 4096 -validity 10000
```

Pásalo a base64 para el secret:

```bash
# Linux / macOS
base64 -w0 surfspot.jks > surfspot.jks.b64
# Windows (PowerShell)
[Convert]::ToBase64String([IO.File]::ReadAllBytes("surfspot.jks")) > surfspot.jks.b64
```

### Token para publicar en este repositorio
GitHub → Settings → Developer settings → *Fine-grained tokens* → Generate new token:
- Repository access: solo `ffpipe/ffpipe.github.io`.
- Permissions → Repository → **Contents: Read and write**.

### Secrets del repositorio de la app
Settings → Secrets and variables → Actions → *New repository secret*:

| Secret | Valor |
|---|---|
| `KEYSTORE_BASE64` | contenido de `surfspot.jks.b64` |
| `KEYSTORE_PASSWORD` | contraseña del keystore |
| `KEY_ALIAS` | alias (en el ejemplo, `surfspot`) |
| `KEY_PASSWORD` | contraseña de la clave |
| `APPS_TOKEN` | el token del paso anterior |
| `MAPS_API_KEY` | solo si la app usa Google Maps (SurfSpot sí) |

### Workflow
Copia `publicar-apk.yml` en `.github/workflows/` del repositorio de la app y cambia arriba
`APP_ID` (el `id` de `apps.json`: `surfspot`, `playas`, `pescasub`, `costaquebrada`) y `NOMBRE_APK`.

## 3. Publicar una versión

Sube `versionCode` y `versionName` en `app/build.gradle`, haz commit y crea una etiqueta con las novedades:

```bash
git tag -a v2.0.1 -m "- Pestaña de estaciones AEMET
- Decisión con colores graduales"
git push origin v2.0.1
```

La Action compila, firma y crea la Release `surfspot-v2.0.1` con `SurfSpot-2.0.1.apk`. La página la
muestra sola (con el mensaje de la etiqueta como «Novedades»). Una Release marcada como *pre-release*
sale en «Versiones anteriores» como beta y no sustituye a la versión estable.

## 4. Completar `apps.json`

- `descripcion`: una o dos frases por app (vacía no se muestra).
- `capturas`: rutas a imágenes, p. ej. `["capturas/surfspot-1.png", "capturas/surfspot-2.png"]`.
- `privacidad`: enlace a la política de privacidad (recomendable; obligatorio si la app usa ubicación).
- `huellaCertificado`: huella SHA-256 del certificado de firma, para que quien quiera compruebe el APK.
  Sale en el log del paso «Firmar el APK» (`apksigner verify --print-certs`) o con
  `keytool -list -v -keystore surfspot.jks`.
- `colores`: los tres colores del logo (centro, medio y borde). El medio es también el de los botones.
