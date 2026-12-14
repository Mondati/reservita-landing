# reservita · landing

Lista de interesados para el piloto gratis. Es un sitio estático, sin paso de build: se abre con doble clic en `index.html` y se publica tal cual.

## Archivos

- `index.html`: la página (contenido, estilos y metadatos).
- `_runtime/`: lo que dibuja la página en el navegador (export de la herramienta de diseño). No editar.
- `assets/`: favicons y la imagen para compartir (`og.jpg`, 1200×630).
- `netlify.toml`: publica la raíz del repo, sin comando de build.

## Formulario de inscripción

Es el de Tally `kbYrK1` (https://tally.so/r/kbYrK1), embebido en la sección «Sumate al piloto». Las preguntas y las respuestas se manejan desde Tally.

## Si cambia el dominio

Las etiquetas Open Graph usan `https://reservita-landing.vercel.app`. WhatsApp e Instagram exigen URLs absolutas, así que hay que reemplazar ese dominio en el `<head>` de `index.html`.

También hay que cambiar el dominio en la etiqueta `canonical` y en el JSON-LD (los dos en el `<head>` de `index.html`), en `robots.txt` y en `sitemap.xml`.
