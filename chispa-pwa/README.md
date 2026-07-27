# Chispa · Cálculo mental

App web (PWA) instalable y **offline** para entrenar cálculo mental: niveles,
operaciones personalizables, contrarreloj, repaso de fallos, dificultad
adaptativa y panel de progreso. Todo el código va dentro de `index.html`; no
usa servidores ni llamadas externas.

## Archivos
- `index.html` — la app completa.
- `manifest.webmanifest` — metadatos (nombre, icono, pantalla completa).
- `sw.js` — service worker (hace que funcione sin conexión).
- `icon-192.png`, `icon-512.png` — iconos.
- `.nojekyll` — evita que GitHub Pages procese/oculte archivos.

> Para "instalar" y usar offline hay que servir estos archivos por **HTTPS**
> (Vercel o GitHub Pages ya lo hacen). Abrir `index.html` con doble clic
> (`file://`) muestra la app pero no activa el modo instalable.

---

## Opción 1 · GitHub Pages (gratis y permanente)

1. Crea un repositorio nuevo en <https://github.com/new> (por ejemplo `chispa`),
   público, sin README.
2. Sube **todos** estos archivos a la raíz del repo
   (botón **Add file → Upload files**, arrastra y **Commit**).
3. Ve a **Settings → Pages**. En *Source* elige **Deploy from a branch**,
   rama `main` y carpeta `/ (root)`. Pulsa **Save**.
4. Espera ~1 minuto. Te dará una URL:
   `https://TU-USUARIO.github.io/chispa/`
5. Ábrela en Chrome en el móvil → menú **⋮** → **Instalar aplicación**.

## Opción 2 · Vercel (la más rápida, arrastrar y soltar)

1. Entra en <https://vercel.com/new> (inicia sesión con Google).
2. Arrastra **esta carpeta** al área de subida (o importa el repo de GitHub).
3. Te da una URL `https://chispa-xxxx.vercel.app`.
4. Ábrela en Chrome en el móvil → **Instalar aplicación**.

---

## Instalar en Android
Abre la URL en Chrome → menú **⋮** → **Instalar aplicación** /
**Añadir a pantalla de inicio**. Tendrás icono propio, pantalla completa y
funcionamiento sin conexión. El historial se guarda en el propio móvil.

## Actualizar la app
Sustituye los archivos (re-sube a GitHub/Vercel) y **sube la versión de la
caché** en `sw.js`: cambia `chispa-v1` por `chispa-v2`. Así la copia offline
del móvil se renueva en la siguiente apertura con conexión.

## (Opcional) APK para Google Play
No hace falta para usarla como app. Si algún día la quieres empaquetar:
<https://www.pwabuilder.com> → pega tu URL → *Package For Stores → Android*.
