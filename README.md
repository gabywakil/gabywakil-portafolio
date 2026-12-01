# Gabriella Wakil · Portafolio

<p align="center">
  <img src="docs/preview.jpg" alt="Vista previa de Gabriella Wakil · Portafolio" width="900">
</p>

Mi portafolio de UX/UI y Product Design: proyectos de branding, web y producto (Tepuy Race, EM-PÁTICAS, Foodik, LumoBot, MoveSmart, By Alexandra Fernández y más).

My UX/UI & Product Design portfolio: branding, web and product work.

**[Ver en vivo / Live demo →](https://gabywakil.github.io/gabywakil-portafolio/)**

**Tecnologías / Tech stack:** `React` · `Vite` · `CSS`

## Desarrollo / Development

npm install
    npm run dev       # desarrollo
    npm run build     # genera /dist
    npm run deploy    # publica en GitHub Pages

## Estructura
- `src/pages/` → Home y NotFound (rutas en `App.jsx`)
- `src/components/Layout.jsx` → menú + contenido + footer
- `src/components/sections/` → una sección por archivo; `projects/` → un proyecto por archivo
- `src/components/ui/` → `Ph` (marco de imagen) y `Sticker`
- `src/styles/styles.css` → todo el diseño

## Poner tus imágenes
Copia la foto a `public/img/` y en el componente cambia `src=""`:

    <Ph label="CAPTURA: home de Tepuy Race" src="/gabywakil-portafolio/img/tepuy-home.jpg" alt="Home de Tepuy Race" />

Si cambias el nombre del repo, edita `base` en `vite.config.js`.

---

Diseño y desarrollo: **Gabriella Wakil** · [GW Studios](https://www.instagram.com/gw.studios_/)  
Design & development: **Gabriella Wakil** · [GW Studios](https://www.instagram.com/gw.studios_/)
