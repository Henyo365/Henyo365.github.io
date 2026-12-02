# Portafolio Web y Currículum Bilingüe — Hendry José Yovera Rojas

Sitio web de portafolio profesional bilingüe (**Español / Inglés**) y currículums en formato **ATS** (HTML imprimible, PDF compilado y Markdown) para **Hendry José Yovera Rojas**.

## Estructura de archivos

- `index.html`, `styles.css`, `app.js` — Portafolio web bilingüe (ES/EN), 7 proyectos destacados con filtros por especialidad, fichas de arquitectura en `<dialog>` nativo y descarga directa de ambos CVs.
- `assets/` — Retrato profesional (`hendry-portrait.webp`/`.jpg`), capturas reales de producción (`stamply-3d.webp`/`.jpg`, `totalstore-web.webp`/`.jpg`), portada Open Graph (`og-cover.png`), favicon SVG y logos optimizados (`hystore-logo.png`, `mirestaurante-icon.png`, `streamplay-logo.png`).
- `cv/cv-es.html` y `cv/cv-en.html` — Currículums bilingües listos para abrir en el navegador o imprimir a PDF.
- `cv/CV-Hendry-Yovera-ES.pdf` y `cv/CV-Hendry-Yovera-EN.pdf` — PDFs compilados de 2 páginas listos para enviar por LinkedIn, correo o portales de empleo.
- `cv/CV-Hendry-Yovera-ES.md` y `cv/CV-Hendry-Yovera-EN.md` — Versiones en texto plano / Markdown listas para copiar en formularios ATS y perfil de LinkedIn.
- `cv/carta-presentacion-infojobs.md` — Plantillas de carta de presentación (completa y corta) para InfoJobs y LinkedIn.
- `cv/linkedin-banner.png` — Banner de portada para LinkedIn (`1584×396 px`) con la estética del portafolio.

## Vista previa local

No requiere compilación ni instalación de dependencias:

```powershell
npx serve .
```

O abre directamente `index.html` en tu navegador.

## Despliegue gratuito recomendado

- **GitHub Pages:** sube esta carpeta a un repositorio (por ejemplo `Henyo365.github.io`) y activa Pages desde `main`.
- **Vercel / Netlify / Firebase Hosting:** conecta el repositorio y publica la carpeta raíz directamente (sin comando de build).
