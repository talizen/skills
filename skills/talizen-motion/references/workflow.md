# Source acquisition and integration

## Obtain the actual source

If the user already has a licensed local export, inspect and use it. For a new project, copy it into a new destination without build output, node_modules, credentials or unrelated files. Do not modify the source library as a side effect of creating a client site.

Otherwise use the published CLI. Commands below were checked against version 0.1.1; inspect help if a later version changes behavior:

```bash
npx --yes @talizen/templates@0.1.1 list
npx --yes @talizen/templates@0.1.1 whoami
npx --yes @talizen/templates@0.1.1 add <slug> <new-directory>
```

Replace placeholders with the selected slug and destination. List first: availability and access can change. As inspected, the CLI defaults to `https://templates.talizen.com` despite the Motion branding. Do not replace its host speculatively. `TALIZEN_TEMPLATES_URL` overrides the backend only when a working alternate backend is explicitly established; login state is scoped to that host.

When needed, run `npx --yes @talizen/templates@0.1.1 login`. This starts browser sign-in and device-code polling; let the user complete their own authentication. Do not request passwords or print stored tokens. If this environment cannot complete sign-in, provide the command and continue work that does not depend on source access.

Free source requires a free account through the CLI. Pro source uses the user's existing single-template or Lifetime entitlement; use current server responses as authoritative. Do not bundle Pro source inside the public skill or bypass entitlement checks. If access is denied, explain the required entitlement and link the selected template's product page. Do not purchase automatically. Sphere also has a public MIT repository at `https://github.com/talizen/sphere-portfolio`; preserve its LICENSE when using that source.

The CLI's `--force` deletes the target directory before writing. Use a new/empty directory; never use it as an update or merge mechanism. A preview-only or not-ready response can exit successfully without producing a project, so confirm `package.json` and `src/` exist before claiming installation succeeded. If interrupted, inspect any partial destination and retry into a fresh directory.

## Full website

1. Read the export's package.json, README and LICENSE. Install using its package manager and compatible Node version. The CLI supports Node 18+, but the exported Vite project's requirements can be higher; do not confuse these requirements.
2. Follow the selected recipe's file map. Search for residual brand names, dummy links, sample facts and form endpoints after making the intended changes.
3. Run the export's build and typecheck scripts when present. Check the built app, not just JSX compilation.
4. Update `index.html` title, description and social tags as well as page metadata. These Vite exports retain Talizen-style `metadata`/`generateMetadata` functions, but their browser entrypoint does not apply them automatically. Implement route-aware metadata or prerendering if the requested deliverable needs it; do not claim SSR from the presence of `getServerSideProps`.

## Integrating into an existing project

- Download into a separate staging directory; copy only the recipe's dependency set into the target project. Adjust imports to its conventions.
- Keep React/browser effects on the client in an SSR app. Do not transplant Vite-only `import.meta.glob` loaders into another framework; supply the component's data through the host's existing loader.
- Reconcile dependencies against the host package.json. Some templates need Three.js or other WebGL libraries; Sphere does not. Preserve the known working library version unless compatibility requires a change.
- Templates use Tailwind v4. Ensure the host scans imported source and defines the required theme tokens, or translate those classes to scoped CSS. Avoid replacing the host Tailwind configuration or injecting template-wide html/body rules.
- Distinguish viewport backgrounds from embedded sections. Give effects explicit size and stacking; do not let them intercept buttons or cover the rest of the host page. Replace viewport-relative pointer coordinates with container-relative coordinates when embedding.
- Keep requestAnimationFrame cancellation, listener/observer teardown and graphics disposal. Preserve existing pixel-ratio limits. On low-end/mobile devices, reduce quality based on observed performance and compare appearance before/after.

## Completion evidence

Record the source version, destination, key modifications, build/typecheck outcome and browser checks. For forms, verify real receipt only with an authorized destination and test submission; otherwise identify the remaining endpoint setup. If browser tools or authentication are unavailable, state that limitation rather than calling the flow verified.
