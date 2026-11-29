# Stillwater — water-caustics hospitality site

- Slug: `stillwater-pool-hotel-landing`; inspected export: 1.0.0, Pro.
- [Preview](https://qe17vrecn8eq.site.talizen.com/)
- [Product / source access](https://templates.talizen.com/templates/stillwater-pool-hotel-landing)

## Edit a complete site

| Concern | Actual source |
|---|---|
| Houses, slugs, room data, prices, water facts and photo assignments | `src/lib/houses.ts` |
| Image URL map | `src/lib/images.ts`, files in `public/assets/` |
| Home sections and time-of-day story | `src/component/home.tsx` |
| House-detail sections | `src/component/house.tsx` |
| Navigation, footer and shared UI | `src/component/parts.tsx` |
| Booking UI and delivery | `src/component/Booking.tsx`, `src/lib/booking.ts` |
| Routes | `src/page/Index.tsx`, `src/page/houses/[slug].tsx`, `src/main.tsx` |
| Water implementation | `src/component/WaterCanvas.tsx`, `src/lib/water.ts`, `src/lib/caustics.ts` |
| Theme and shared utility classes | `src/index.css` |

Keep room-to-house references, booking options and house links consistent with changed slugs. `House.look` is an index into `LOOKS` in caustics.ts; changing house order alone does not change the preset. Replace sample prices, availability implications and property claims with supplied facts or explicit placeholders.

`BOOKING_ENDPOINT` is empty by default: the form only simulates success. Its payload has `house` and `email`, plus optional `checkIn`, `checkOut`, `guests`, `name` and `note`. It is a booking inquiry, not an inventory/payment/confirmed-reservation system. Connect the intended inquiry endpoint and adjust confirmation copy to what that endpoint actually does.

The standalone router uses `/houses/:slug` and ordinary page links. Preserve the host's fallback routing (export includes `public/_redirects` and `vercel.json` examples). Test a direct visit and refresh of a house URL as well as an unknown slug.

## Extract the water effect

The smallest engine is `src/lib/caustics.ts`. It is raw WebGL, with no Three.js, texture, model or React dependency. Create a scene from a sized canvas in a browser lifecycle:

- `createCausticsScene(canvas, initialLook, initialFrame)` returns a scene or null.
- Controls: `setLook(index, ripple?, at?)`, `setFrame(frame)`, `ripple(at?)`, `setPaused(boolean)`.
- Call `destroy()` on unmount. Handle null with a visible background fallback.
- `frame = 0` gives the shaded hero layout; `frame = 1` gives even light.
- `LOOKS` indices 0–3 are the house pools; 4–7 are dawn, noon, dusk and night. Presets expose `deep`, `light`, `scale`, `speed`, `bright` and `glow`.

For the original full-page scrolling behavior, also copy `WaterCanvas.tsx` and `water.ts`. The module-level `water` store controls a single attached scene. Do not mount multiple WaterCanvas instances expecting independent controls; use independent scene refs for separate effects.

`WaterCanvas` is fixed, pointer-transparent and uses negative z-index. Preserve the original isolated stacking relationship for the full site, or change it to a contained layer for a hero. Its `look`/`frame` props initialize the scene only; later changes use the store, not prop updates. In a reusable component, wire later prop changes to scene methods explicitly.

The engine measures canvas dimensions with ResizeObserver and caps DPR at 1 on narrow canvases / 1.5 otherwise. Preserve these limits initially. `uvOf` in water.ts uses viewport coordinates; replace it with canvas-relative normalized coordinates when embedding, with y measured downward. `useWaterZone` and `useWaterCover` are designed for full-page sections; a simple background does not need those observers.

## Verify

Check house switches, ripple origin, time-of-day transitions, room/detail links and booking validation. Confirm the canvas is visible behind the chosen stacking context and pauses when covered if using the original store. Check resize, reduced motion, null WebGL fallback and navigation cleanup.
