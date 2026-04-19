# OG Estética Integral — Landing page

Sitio estático optimizado para publicar en **Vercel** (o cualquier host de archivos estáticos).

## Contenido de esta carpeta

- `index.html` — Landing page completa (HTML + CSS + JS en un solo archivo) con SEO, Open Graph, favicon y datos estructurados para buscadores.
- `vercel.json` — Configuración de Vercel con headers de seguridad y caché.
- `robots.txt` — Permite la indexación por buscadores.
- `sitemap.xml` — Sitemap para Google / Bing.
- `README.md` — Este archivo.

---

## Opción A — Publicar en Vercel (la más rápida, sin terminal)

1. Entra a https://vercel.com y haz login.
2. Pulsa **Add New... → Project**.
3. En la parte inferior elige **"Deploy without a Git repository"** o arrastra esta carpeta completa a la zona de **"Import"** (drag & drop).
   - Si no ves la opción drag & drop, crea un repositorio en GitHub con estos archivos y conéctalo.
4. En *Framework Preset* selecciona **"Other"** (es un sitio estático puro).
5. Deja *Root Directory* como `./` y pulsa **Deploy**.
6. En 20–40 segundos Vercel te dará una URL tipo `https://og-estetica-web.vercel.app`.
7. Desde **Settings → Domains** puedes:
   - Cambiar el subdominio gratis a algo como `ogestetica.vercel.app`.
   - Conectar un dominio propio (ej. `ogestetica.co`).

> Tip: después del primer despliegue, cada cambio que subas se publica automáticamente.

## Opción B — Publicar desde la terminal con Vercel CLI

```bash
# 1. Instalar Vercel CLI (una sola vez)
npm install -g vercel

# 2. Desde esta carpeta
cd og-estetica-web
vercel login         # iniciar sesión
vercel               # primer despliegue (preview)
vercel --prod        # despliegue a producción
```

## Opción C — Conectar un repositorio de GitHub

1. Crea un repo en GitHub y sube esta carpeta.
2. En Vercel: **Add New → Project → Import Git Repository**.
3. Selecciona el repo y pulsa **Deploy**.

---

## Después de publicar: ajustes recomendados

1. **Actualiza la URL canónica.** En `index.html` hay varias referencias a `https://ogestetica.vercel.app/`. Si tu URL final es diferente (por ejemplo tu propio dominio), reemplaza esas URLs para que el SEO y el sitemap apunten al dominio real.
2. **Dirección física.** El footer muestra `Carrera 00 #00-00`. Cambia esto por la dirección real del consultorio antes de compartir el enlace.
3. **WhatsApp.** El número está configurado en el `<script>` al final: `const WHATSAPP_NUMBER = '573015444506';`. Ya funciona con el número que traía el diseño; cámbialo si quieres usar otro.
4. **Imagen social (opcional).** Para que al compartir el enlace en WhatsApp / Facebook aparezca una imagen bonita, sube una imagen `og-image.jpg` (1200×630 px) a la raíz del sitio y añade este meta dentro de `<head>`:
   ```html
   <meta property="og:image" content="https://ogestetica.vercel.app/og-image.jpg">
   <meta name="twitter:image" content="https://ogestetica.vercel.app/og-image.jpg">
   ```
5. **Google Search Console.** Agrega la propiedad del dominio y envía el `sitemap.xml` para acelerar la indexación.
