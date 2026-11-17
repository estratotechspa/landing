# EstratoTech — Portal Corporativo (estratotech.cl)

Sitio web corporativo de **EstratoTech SpA**: Consultoría en Transformación Digital, Automatización de Procesos de Negocio, Arquitectura Cloud/SRE y plataforma operacional **Bitácora**.

Desarrollado sobre Cloudflare Pages / Workers con renderizado estático de alto rendimiento y API serverless para el formulario de contacto B2B y base de datos de leads en D1.

## Estructura del Proyecto
- `site/` — **Fuente de plantillas y páginas**:
  - `pages/` páginas (`index`, `asesorias`, `terminos`, `privacidad`) y la plantilla `rubro.html`.
  - `data/rubros.json` contenido de `/transporte`, `/mantencion` y `/agenda`.
  - `partials/` cabecera, formulario de contacto, pie, casos de éxito, tarjetas de asesorías.
  - `static/` estilos (`styles.css`), script (`site.js`), fuentes autoalojadas (`fonts/`), imágenes (`images/` y `og/`).
- `public/` — **Salida generada** (lo que publica Cloudflare): Portal principal, Bento Grid de capacidades, showcase de Bitácora Platform, páginas legales y sitemap.
- `build.mjs` — Generador estático sin dependencias que compila `site/` hacia `public/`.
- `src/worker.js` — Cloudflare Worker (formulario con Resend, almacenamiento en D1 `estratotech-leads`, valor UF).
- `wrangler.jsonc` — Configuración de despliegue en Cloudflare (con D1 binding y assets).

## Flujo de Trabajo
1. Editar archivos en `site/` o `public/`.
2. Para reconstruir el sitio completo: `npm run build` (o `node build.mjs`).
3. Commitear y hacer push a `main`. Cloudflare Pages/Worker despliega automáticamente en `estratotech.cl`.

## Formulario de contacto: variables y bindings (Cloudflare Dashboard > Workers & Pages)
- `RESEND_API_KEY` (secreto): API key de Resend con permiso de envío para el dominio `estratotech.cl`.
- `TURNSTILE_SECRET` (secreto, opcional): Clave secreta para validación de Cloudflare Turnstile.
- `MAIL_TO` y `MAIL_FROM` (opcionales): Por defecto `contacto@estratotech.cl` y `EstratoTech <no-responder@estratotech.cl>`.
- `DB` (D1 binding): Base de datos `estratotech-leads` para respaldar contactos recibidos.
