# Web sorpresa (estilo Wrapped)

Página de 3 pantallas con scroll. La última muestra la playlist de Spotify y el número de canciones.

- `index.html`: la página.
- `fotos/`: las 8 fotos.
- `songs.json`: número de canciones. Lo actualiza solo el workflow de `.github/workflows/` cada 3 horas
  (también se puede correr a mano en la pestaña Actions → "Actualizar número de canciones" → Run workflow).

## Publicar en GitHub Pages
1. Crea un repositorio y sube todo el contenido de esta carpeta (incluida la carpeta oculta `.github`).
2. Settings → Pages → Source: "Deploy from a branch" → rama `main`, carpeta `/ (root)`.
3. El link queda como `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.
