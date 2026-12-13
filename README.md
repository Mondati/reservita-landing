# reservita · landing

Lista de interesados para el piloto gratis. Es un sitio estático, sin paso de build: se abre con doble clic en `index.html` y se publica tal cual.

## Archivos

- `index.html`: la página (contenido, estilos y metadatos).
- `_runtime/`: lo que dibuja la página en el navegador (export de la herramienta de diseño). No editar.
- `assets/`: capturas del panel en WebP, favicons y la imagen para compartir (`og.jpg`, 1200×630).
- `netlify.toml`: publica la raíz del repo, sin comando de build.

## Poner el formulario de Tally

En `index.html`, buscá `MARCADOR TALLY`. Reemplazá el `<div>` punteado que está debajo del comentario por el `<iframe>` que trae el comentario, cambiando `XXXXXX` por el ID del formulario (lo que va después de `tally.so/r/`).

## Si cambia el dominio

Las etiquetas Open Graph usan `https://reservita-landing.netlify.app`. WhatsApp e Instagram exigen URLs absolutas, así que hay que reemplazar ese dominio en el `<head>` de `index.html`.
