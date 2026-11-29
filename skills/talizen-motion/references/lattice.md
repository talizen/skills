# Lattice — particle morph landing

- Slug: `lattice-particle-morph-landing`; inspected export: 1.0.1, Pro.
- [Preview](https://qe083zm5is1u.site.talizen.com/)
- [Product / source access](https://templates.talizen.com/templates/lattice-particle-morph-landing)

## Edit a complete site

| Concern | Actual source |
|---|---|
| Main sections, FAQ, social links and CTA copy | `src/component/landing/sections.tsx` |
| Logo and shared presentation | `src/component/landing/parts.tsx` |
| Navigation, chapter index, section-to-shape mapping and theme state | `src/page/Index.tsx` |
| Particle palette and theme types | `src/lib/themes.ts` |
| Page accent, fonts and global presentation | `src/index.css` |
| Waitlist delivery | `src/lib/waitlist.ts` |
| Particle engine | `src/component/ParticleField.tsx` |
| Text animation | `src/component/ScrambleText.tsx` |

Keep `SCENES`, `CHAPTERS`, `NAV` and each section's `id`/`data-section` consistent when adding or renaming sections. `useActiveSection` measures the section at the viewport midpoint. A renamed or missing key silently falls back to the top scene.

Theme changes span `ThemeId`, `THEMES`, CSS accent rules and `SWATCH` in Index.tsx. The page sets `data-theme`; the engine receives the corresponding Theme object. Theme selection uses `?theme=`, then localStorage `lattice-theme`. Use a project-specific storage key for an independent brand if appropriate. Palette tuples contain hex color, share and optional brightness gain; retain the intended distribution and check the rendered result against the page accent.

`WAITLIST_ENDPOINT` is empty by default. Both forms appear to submit but store nothing. Connect a JSON POST endpoint accepting `{ email }`, or make the demo behavior explicit. A real waitlist also needs real error handling and a verified destination.

## Extract the particle background

Minimum runtime files: `src/component/ParticleField.tsx` and `src/lib/themes.ts`, plus React and `three` (export uses `^0.167.1`; TypeScript uses `@types/three`). No image or model assets are required. Copy from the authorized export, keeping its license terms.

`ParticleField` accepts `shape`, `shift`, `dim`, `theme` and `className`:

- Shapes: `enneper`, `knot`, `lorenz`, `galaxy`.
- `shift`: horizontal offset in scene units, applied at viewport widths >=768px.
- `dim`: 0 full brightness to 1 heavily dimmed, with stronger dimming on phones.
- `className`: must provide a sized host, such as an absolutely positioned layer inside a positioned hero with an explicit height.

The engine has an opaque black clear color and additive particles. Match a dark section initially; transparent/light-background integration requires deliberate renderer/material changes and a visual check. Its canvas uses Tailwind `block h-full w-full`; translate these if the host lacks Tailwind.

Particle count (`COUNT = 20000`), spin (`SPIN`), per-shape view (`VIEW`) and morph settings are internal constants, not existing props. Expose them only if the request needs runtime controls, keeping buffers/generators consistent with particle count. Changing `shape` already triggers a morph without recreating the renderer.

For a section-only effect, do not copy the page's fixed background class or scroll observer by default. The renderer resizes to its host; inspect the viewport-based pointer and breakpoint logic when embedding. For scroll morphing, provide a host-specific active-section mapping.

## Verify

Check all four shape changes, theme changes, copy contrast, navigation anchors, narrow-screen centering and both waitlist states. Check unmount cleanup and return navigation. Reduced motion slows this engine; it does not fully stop it. Add a static/paused option if the required experience calls for one.
