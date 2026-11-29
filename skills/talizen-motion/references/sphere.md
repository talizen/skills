# Sphere — spherical work gallery

- Slug: `sphere-portfolio`; inspected export: 1.0.0, MIT.
- [Preview](https://qep1hdxsis8y.site.talizen.com/)
- [Product](https://templates.talizen.com/templates/sphere-portfolio)
- [Public source](https://github.com/talizen/sphere-portfolio)

## Edit a complete site

| Concern | Actual source |
|---|---|
| Work entries and their display order | `src/content/works.json` |
| Gallery owner name, mark, layouts, filters and motion tuning | `src/component/Gallery.tsx` |
| Biography and social links | `src/component/About.tsx` |
| Work normalization and accent palette | `src/component/works.ts` |
| Loading and initial page props | `src/page/Index.tsx`, `src/lib/talizen/cms.ts` |
| Image files and global style | `public/assets/`, `src/index.css` |

Each JSON entry has `slug`, optional `sort`, and `body` containing `title`, `kind` (`app` or `image`), `date`, `place`, `featured`, `image`, optional `thumbnail` and optional `link`. Keep slugs unique. Use small thumbnails for the gallery and full images for detail views.

The standalone CMS shim reads local JSON using Vite `import.meta.glob`; no Talizen account or live CMS is required at runtime. It slices entries in their JSON array order and ignores `orderBy`, so changing only `sort` does not reorder the standalone gallery. `Index.tsx` loads in pages of 100 with a cap of 600. `toWorks` skips entries without an image/thumbnail and assigns contiguous numeric IDs used by the gallery.

Replace `OWNER` and `Mark` in Gallery.tsx, biography `ENTRIES` and `LINKS` in About.tsx, and metadata/index.html. Avoid filling a small real portfolio with hundreds of fabricated projects merely to reproduce the demo density.

## Extract the gallery

This is React plus projected DOM elements, not a Three.js/WebGL scene. Copy `Gallery.tsx`, `About.tsx`, and `works.ts`. If using the `toWorks` adapter, also carry the type dependency from `src/types/cms.d.ts` or replace it with the host's typed adapter. Images remain separate assets; preserve MIT attribution.

`Gallery` takes `{ works: Work[] }`. Supply data through the host's own loader; there is no need to copy the Vite CMS shim. `Work` includes numeric `id`, `title`, `kind`, `date`, `place`, numeric `accent`, boolean `featured`, `thumb`, `full` and `link`. Use `toWorks` or reproduce its contiguous IDs and valid accent indices.

The component initializes per-card refs and runtime arrays from the initial works list. Load data before mounting it. If replacing the dataset dynamically, deliberately remount with a dataset key or refactor the initialization; changing the prop alone is not enough to guarantee consistent animation state.

The root currently uses `fixed inset-0 overflow-hidden`. For an embedded gallery, change it to a positioned, explicitly sized container and audit stage measurement, wheel handling, pointer coordinates and keyboard listeners. Keep the five modes (`sphere`, `heart`, `smiley`, `star`, `grid`) and their controls unless the user requests a narrower experience.

Transfer required Tailwind classes, font tokens and the `modein` keyframes. Scope the gray background and overscroll rules to the gallery rather than changing the host's html/body styles. The original component is a whole portfolio experience, including About and detail interaction; identify which controls to retain before removing dependencies.

## Verify

Test dragging, zoom/wheel behavior, all five layouts, app/image filtering, detail opening/closing, Escape/arrow keys, external work links and About. Check empty/small datasets, broken-image behavior and narrow screens. Inspect reduced motion explicitly; the gallery has no existing matchMedia-based motion switch. For a requested accessible low-motion mode, use a static/grid presentation and adapt the animation loop rather than only shortening CSS transitions.
