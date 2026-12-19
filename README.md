# Agenda de Formación — sitio

Sitio estático (GitHub Pages) de Agenda de Formación: presentación de la herramienta y manual de usuario.

- `index.html`: inicio.
- `manual/`: el manual página por página (`manual/paginas/NN.webp`, sacadas del PDF) con índice de secciones.
- `documentos/`: el PDF del manual para descargar.

Para publicar una versión nueva del manual: reemplazar el PDF, regenerar las páginas
(`pdftoppm -r 120 -png manual.pdf p` y `cwebp -q 78 -resize 1100 0`) y ajustar las páginas del índice en `manual/index.html`.
