# Deploying an Existing Local Website to Talizen

Use this guide when the user already has a website built locally (Vite + React,
Next.js, Create React App, or plain HTML/CSS/JS) and wants to publish it on
Talizen with the CLI.

## 1. Pre-flight: CLI, Auth, and Clean Target Directory

1. Check that the CLI is installed (`talizen version`). If missing, install it:

```bash
npm install -g talizen-cli
```

2. Check auth (`talizen projects`). If not signed in, run `talizen login` and
   wait for the user to finish signing in in their browser.
3. Create a project and record both `<project_id>/<site_id>` and the Editor URL
   printed by the command:

```bash
talizen project create --name="My Site"
```

4. Pull the fresh Talizen skeleton into a **separate subdirectory** (e.g.
   `./talizen-site`) so the user's original repo stays untouched unless they
   explicitly ask to convert in place:

```bash
talizen pull --site_id=<project_id>/<site_id> --dir=./talizen-site
```

## 2. Convert the Source Stack

### Vite + React (+ Tailwind)

- Map `src/App.tsx` to `/pages/Index.tsx`. If the app uses multiple routes,
  split each route into `/pages/<PageName>.tsx` (e.g. `/pages/About.tsx` ->
  `/about`).
- Move reusable UI into `/components/` and rewrite all `@/` path aliases to
  relative imports (`../components/Hero`, `./utils`).
- Remove `react-router-dom` (`<BrowserRouter>`, `<Routes>`, `<Link to>`). Use
  native `<a href="/about">` links (or `import { Link } from "talizen"` on
  multilingual sites).
- Merge custom styles from `src/index.css` into root `/index.css`, keeping
  Tailwind v4 conventions (`references/css.md`). Move external font `<link>`
  tags from `index.html` into `talizen.config.ts` `customCode.head`.

### Next.js (App Router or Pages Router)

- Map `app/page.tsx` or `pages/index.tsx` to `/pages/Index.tsx`; map nested
  routes such as `app/pricing/page.tsx` to `/pages/Pricing.tsx`, and dynamic
  routes `[slug]` to `/pages/<section>/[slug].tsx` using
  `getServerSideProps(context)`.
- Replace `next/link` with `<a href>`, `next/image` with `<img>`, and
  `next/font` with Google Fonts `<link>` in `talizen.config.ts` plus Tailwind
  font utilities.
- Remove `next/navigation`, `next/router`, `getStaticProps`, and
  `getStaticPaths`.
- Keep structured `export const metadata` (see `references/seo.md`).

### Plain HTML / CSS / JS

- Convert `index.html` `<body>` markup into JSX inside `/pages/Index.tsx`
  (`class` -> `className`, self-close void tags, move DOM scripts into
  `useEffect`).
- Move `<title>` and `<meta name="description">` into `export const metadata` or
  `talizen.config.ts` `metadata`. Move font/stylesheet links into
  `customCode.head`.
- Put custom CSS rules in root `/index.css`.

## 3. Fix the 5 Most Common Deployment Traps

1. **Local images & media (`public/`, `./assets/`)**: Do not push local binary
   files or rely on relative image paths. Upload every referenced local image
   and replace the path with the returned CDN URL:

```bash
talizen upload --site_id=<project_id>/<site_id> --file=./public/hero.jpg --json
```

   Read `file_url` from the JSON output and use that absolute URL in `<img src>`.

2. **Third-party packages (`importMap`)**: `react`, `react-dom`, and `talizen`
   are provided by the platform — do not add them. Add every other imported
   package from `package.json` to `talizen.config.ts` under `importMap.imports`
   with an explicit pinned version and `?external=react` for React libraries:

```ts
export default {
  importMap: {
    imports: {
      "lucide-react": "https://esm.sh/lucide-react@0.511.0?external=react",
      "framer-motion": "https://esm.sh/framer-motion@12.12.1?external=react",
    },
  },
}
```

3. **SSR safety for browser-only code**: Guard `window`, `document`,
   `localStorage`, `ResizeObserver`, and WebGL/Canvas setup inside `useEffect`
   or `typeof window !== "undefined"` checks so server-side rendering succeeds.
4. **No relative dynamic `import()`**: Replace `import("./heavy")` with static
   imports. Also avoid filenames that differ only by letter case.
5. **No `*.canvas.tsx` files**: Never generate canvas files manually.

## 4. Push, Verify, and Publish

1. Push the converted directory:

```bash
talizen push --site_id=<project_id>/<site_id> --dir=./talizen-site
```

2. Open or check preview (`talizen preview --site_id=<project_id>/<site_id>`)
   when verifying complex interactions or SSR. If an error occurs, read
   `references/error-handling.md` before guessing fixes.
3. Publish to make the site live:

```bash
talizen publish --site_id=<project_id>/<site_id>
```

4. Always return both URLs to the user:
   - **Live URL**: `https://<site_id>.site.talizen.com` (printed by `publish`)
   - **Visual Editor URL**: `https://talizen.com/editor/project/<project_id>/site/<site_id>`

## 5. Optional Post-Deploy Upgrades

If the original site has a non-functional contact form or hardcoded blog/product
arrays, offer to wire them to Talizen's built-in `talizen/form` (with submission
inbox) or `talizen/cms` (`references/forms.md`, `references/cms.md`) so the user
can manage leads and content visually after launch.
