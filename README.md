# Universal Console — versión inicial 0.1

## Archivos
- `index.html`: pantalla principal y biblioteca.
- `manifest.webmanifest`: datos para instalar la PWA.
- `sw.js`: caché básica para abrir la app sin conexión después de visitarla.
- `assets/`: logo e iconos de la app.

## Publicarla gratis con GitHub Pages
1. Crea un repositorio nuevo en GitHub.
2. Sube TODO el contenido de esta carpeta (no solo el ZIP).
3. En el repositorio entra en Settings → Pages.
4. En Build and deployment, elige Deploy from a branch.
5. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
6. Abre la dirección `https://TU-USUARIO.github.io/NOMBRE-DEL-REPOSITORIO/` en Chrome Android.
7. En el menú ⋮ elige **Instalar app** o **Añadir a pantalla principal**.

## Qué hace esta versión
- Instalable como PWA desde un sitio HTTPS como GitHub Pages.
- Permite seleccionar archivos y mostrarlos en la biblioteca durante la sesión.
- Puede abrir archivos de juego HTML/HTM en el reproductor integrado.

## Límites importantes
No ejecuta por sí misma archivos ISO/PKG/EXE ni juegos de PlayStation/Xbox/PC. Esos formatos necesitan un emulador o un equipo/servidor compatible. La selección de archivos no sube tus juegos a GitHub ni los guarda permanentemente en la app.
