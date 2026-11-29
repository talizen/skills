---
name: talizen-motion
description: Build and customize websites from Talizen Motion templates, or integrate their particle, water-caustics and spherical-gallery effects into existing projects. Use for Motion template selection, brand/content changes and effect extraction; includes detailed recipes for Lattice, Stillwater and Sphere.
---

# Talizen Motion

Turn a Motion template into a working branded website, or reuse its actual effect implementation in an existing project. This skill supplies selection and integration knowledge; template source is acquired separately through the existing CLI or an authorized local copy.

## Choose the scope and template

Infer full-site customization versus effect integration from the request. Inspect the target project's instructions, framework and existing changes before editing. Honor a named template. When the choice is open, use this shortlist and explain the fit in one sentence:

| Template | Best fit | Effect and source access | Recipe |
|---|---|---|---|
| Lattice | Dark AI, infrastructure or product landing page | Three.js particle morph; Pro | [Lattice](references/lattice.md) |
| Stillwater | Boutique hotel, retreat, pool or hospitality site | Raw WebGL water caustics; Pro | [Stillwater](references/stillwater.md) |
| Sphere | Photographer, designer or illustrator portfolio | React + DOM projected gallery; MIT | [Sphere](references/sphere.md) |

These are the first three documented templates, not the entire live catalog. For another Motion template, list current availability and inspect its downloaded source rather than applying these recipes by analogy. Preview links are in each recipe.

Read [source and integration workflow](references/workflow.md), then only the selected recipe. File maps describe standalone exports inspected on 2026-11-28; verify paths and interfaces against the downloaded version.

## Deliver the requested result

For a complete site, preserve its defining interactions while changing relevant copy, content, images, typography, colors, navigation and metadata. Keep unknown business facts as explicit placeholders. Forms need a working destination before their success state can represent a real submission.

For an effect, take the smallest complete dependency set from the source. Retain the host project's framework, routing and styles. Adapt canvas/container sizing, event coordinates and cleanup rather than copying the template's app entrypoint or global CSS wholesale. Do not replace the actual animated effect with an approximation unless requested or necessary for an agreed fallback.

Build the result, run the project's relevant type checks, and inspect the changed experience in a browser on desktop and mobile. Verify the recipe's interactions, readable content, working asset URLs, and animation cleanup after navigation/unmount. Check reduced-motion behavior; do not assume the original implementation fully stops motion. Report what was verified and any remaining integration dependency.

Publishing and deployment follow the user's requested scope. A request to customize a local site is not a request to publish it.
