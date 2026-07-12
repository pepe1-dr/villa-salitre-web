# Villa Salitre — sitio web

Web de una página para Villa Salitre, villa en Calle Helmut Siesser, 11207 Algeciras (Cádiz), a 100 metros de la playa de Getares.

## Estructura

```
/
├── index.html        página única, con navegación por anclas (#casa, #galeria, #comodidades, #ubicacion, #contacto)
├── css/style.css      estilos (minificados)
├── js/script.js       menú móvil, scroll y animaciones de aparición (minificado)
├── images/            fotos en .jpg y .webp (se sirve webp con fallback a jpg vía <picture>)
├── favicon.ico
├── robots.txt
├── sitemap.xml
└── README.md
```

No hay dependencias ni build step: HTML, CSS y JS puro. Las únicas peticiones externas son las tipografías de Google Fonts (Fraunces, Public Sans, IBM Plex Mono).

## Antes de publicar

1. **Contacto**: en `index.html`, busca `info@villasalitre.com` (sección `#contacto`) y cámbialo por el email/teléfono real.
2. **Dominio**: el archivo usa `https://www.villasalitre.com` como dominio de referencia en las etiquetas `canonical`, Open Graph, `robots.txt` y `sitemap.xml`. Sustitúyelo por tu dominio real en esos 4 sitios.
3. **Schema.org**: se usa el tipo `LodgingBusiness` (alojamiento), no `Restaurant`, porque Villa Salitre es una villa vacacional, no un restaurante. Si en algún momento la casa ofrece también servicio de restauración, se puede añadir un segundo bloque `Restaurant` o `FoodEstablishment`.

## Publicar

Al ser HTML/CSS/JS estático, puedes subir la carpeta entera tal cual a:

- **GitHub Pages**: sube el contenido a un repositorio y activa Pages apuntando a la raíz (`/`).
- **Vercel**: `vercel deploy` desde esta carpeta, o arrastra la carpeta en el dashboard (framework: "Other" / estático).
- **Hostinger** (o cualquier hosting): sube el contenido por FTP/gestor de archivos a `public_html/`.

Las rutas de imágenes, CSS y JS son relativas, así que funciona igual en cualquiera de los tres sin tocar nada.

## SEO incluido

- `<title>` y meta description únicos, palabras clave locales (Algeciras, Getares).
- Open Graph y Twitter Cards con imagen de portada.
- Schema.org `LodgingBusiness` con dirección real y lista de comodidades.
- `robots.txt` + `sitemap.xml`.
- Encabezados jerárquicos correctos (un solo `<h1>`, `<h2>` por sección).

## Rendimiento

- Imágenes en WebP (con JPG de respaldo vía `<picture>`), redimensionadas a un máximo de 1400px.
- `width`/`height` en cada `<img>` para evitar saltos de layout (CLS).
- Carga diferida (`loading="lazy"`) en todas las imágenes salvo la primera.
- CSS y JS en archivos externos cacheables, minificados.
- Fuentes con `font-display: swap` y `preconnect`.

## Accesibilidad

- Enlace "saltar al contenido principal".
- Menú móvil con `aria-expanded` / `aria-controls`.
- Texto alternativo descriptivo en todas las imágenes.
- Estados de foco visibles, `prefers-reduced-motion` respetado.
