# Grupo Tenno

Sitio web corporativo e informativo de **Grupo Tenno** — *Diferentes marcas, una misma visión.*

Grupo Tenno centraliza la dirección, administración y crecimiento de las marcas **Vidriería Misti Glass**, **Reserva Aqueris**, **Kantu Floral**, **Bocatto**, **Coliseo Stickman** (juego interactivo en TikTok LIVE), **EmTri Store** (figuras de anime y merch) y **Architecture Design** (editor de láminas de arquitectura), integrando gestión, supervisión, logística, ventas, finanzas, marketing, innovación y soporte.

Con **Grupo Tenno Soluciones** también vende servicios: dashboards en Power BI, sistemas en Excel, páginas web, tiendas online, aplicaciones a medida, automatización, juegos para TikTok LIVE, VTubers, prototipos de videojuegos, logos, renders 3D, modelado de terrenos, asesoría universitaria y guías digitales.

Publicado en GitHub Pages: https://chemsito.github.io/GRUPO-TENNO/

## Estructura

| Archivo | Contenido |
| --- | --- |
| `index.html` | Página única: hero con núcleo 3D, qué es (explicado en 20 segundos), panel interactivo de 8 áreas, ciclo de trabajo, marcas, soluciones (lo que vende el grupo), principios, fundador, cómo asociarse, preguntas frecuentes y contacto. Incluye meta SEO, Open Graph y datos estructurados (JSON-LD, con FAQPage). |
| `styles.css` | Sistema visual "centro de mando" (oscuro, paneles HUD, retícula técnica; Geist y Geist Mono), responsive y con soporte de `prefers-reduced-motion`. |
| `script.js` | Núcleo 3D en canvas (esfera de nodos con las marcas en órbita, se puede girar arrastrando), pestañas accesibles de las 8 áreas, línea del ciclo ligada al scroll, revelados, menú móvil accesible y microinteracciones. Sin dependencias. |
| `404.html` | Página de error personalizada. |
| `sitemap.xml`, `robots.txt` | Indexación. |
| `assets/` | Logos, foto del fundador, imagen Open Graph e iconos. `assets/soluciones/` tiene las imágenes de cada servicio. |

El sitio es estático: no requiere compilación. Para verlo en local basta con servir la carpeta, por ejemplo, `npx serve .`.
