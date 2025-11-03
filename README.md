# Mi tesis web (GitHub Pages)

Este repositorio contiene una versión HTML de la tesis, en una sola página con menú lateral fijo.

## Estructura
- `index.html` — Página principal
- `style.css` — Estilos (azul UNAM)
- `tesis_unam/` — Carpeta **que debes subir tú** con todas las imágenes usadas en `\includegraphics{}`

## Publicar en GitHub Pages
1. Crea un repositorio nuevo en GitHub (por ejemplo `mi-tesis-web`).
2. Sube `index.html` y `style.css` a la rama `main` (o `master`).
3. Crea y sube la carpeta `tesis_unam/` con tus imágenes (mismos nombres que en LaTeX).
4. En el repo: **Settings → Pages → Branch** selecciona `main` y (root) `/` y guarda.
5. Tu sitio quedará disponible en `https://<tu-usuario>.github.io/mi-tesis-web/`.

> Si una imagen no aparece, verifica que el nombre del archivo en `tesis_unam/` coincida con el que tenías en `\includegraphics{{...}}`.