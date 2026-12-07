# URRAAAK FITNESS — Rair Mathews

Sitio estático (HTML, CSS, JS). Para publicar: copiar el contenido de esta carpeta al repositorio de GitHub.
El archivo `_headers` aplica los encabezados de seguridad si se publica con Cloudflare.

## Pendiente por completar
- Fotos: ya están la portada, la de "Sobre mí", 6 en la galería y 5 videos. Faltan fotos con clientes y antes y después.
- Testimonios reales: arreglo `TESTIMONIOS` en `js/main.js`.
- Nivel del curso "Acondicionamiento físico aplicado al entrenamiento contra resistencia".
- Modalidad (presencial / virtual), horarios, precios y ubicación exacta.
- Redes: solo WhatsApp (7243 1311) e Instagram (@urraaaak). Si agrega TikTok o Facebook, se suman.
- Logo de C4 Energy y de otros patrocinadores.

## Dominio propio
Cuando se compre el dominio (por ejemplo urraaakfitness.com): crear un archivo `CNAME` con el dominio, apuntar el DNS a GitHub Pages
y actualizar `og:url` y `og:image` en `index.html`. No crear el `CNAME` antes de tener el dominio, porque la página dejaría de abrirse.

## Página en pausa (desde 2026-12-07)
El sitio está apagado a petición del dueño. La versión completa está guardada en el tag `pagina-activa`.
Para reactivarla: `git revert <commit de la pausa>` (o `git checkout pagina-activa -- .`) y subir a `main`.
