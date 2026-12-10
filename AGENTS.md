# AGENTS.md — how the Talizen / Creght skills relate

`skills/talizen-motion/` is a separate skill for standalone Motion template
customization and effect integration. It is not a platform-skill variant and
does not participate in the three-way synchronization below. Its installation
guide is `docs/install-motion.md`; keep its public package free of Pro source.
It holds the catalog and free-template recipes (Sphere) only. Single techniques
belong in the separate public repository talizen/motion-skills; recipes for Pro
templates ship inside each template's own source, not here.

There are **three sibling agent-skills** for the same platform. They share most
guidance but target different audiences and must be kept consistent. Read this
before editing any skill file.

## The three skills

| Skill | Location | Audience | Tooling model |
| --- | --- | --- | --- |
| **talizen-system** | `talizen-system/` (this repo) | The **in-platform agent** that runs inside the Talizen / Creght editor | Has platform tools: `lint`, `create_version`, `diff_patch_file`, `fetch_module_types`, import-map, preview. **No CLI workflow.** |
| **talizen** (external) | `skills/talizen/` (this repo) | End users / general-purpose agents working **locally via the Talizen CLI** | CLI workflow (pull / push / watch / preview). Platform tools only *"if the environment exposes them, otherwise use the CLI"*. |
| **creght** (external) | `skills/creght/` in the separate **`creght-dev/skills`** repo | End users of **Creght** | Same as external `talizen`, but Creght-branded. |

- **Creght integrates Talizen's capabilities**, and Talizen is also operated as
  an independent platform. Creght and Talizen therefore share the same code
  model and SDK — the only differences are the platform name and branding.
- **Keep `talizen-system`'s frontmatter `name: talizen-system` and
  `metadata.internal: true`.** `npx skills add talizen/skills --skill talizen`
  matches by frontmatter name, so if it were also named `talizen` external users
  would get the in-platform version. The platform loads it by its directory
  path (`update_from_git/talizen-system`), not by this name.
- **`talizen-system` is the source of truth.** It is the newest and most
  complete. The two external skills are downstream and are kept in sync with its
  *audience-neutral* content.

## Syncing content from `talizen-system` → the external skills

Do **not** blind-copy. When porting guidance from `talizen-system`:

1. **Filenames** — all three skills use lowercase kebab-case under `references/`
   (`cms.md`, `forms.md`, `error-handling.md`, `site-code.md`); `SKILL.md` links
   files by name, so keep this consistent across the three.
2. **Keep external-only files** — `cli.md`, `site-code.md`, and
   `deploy-existing-site.md` exist only in the external skills (they document
   the CLI / local workflow). `talizen-system` has no equivalent; never delete
   them during a sync.
3. **Filter platform-only content** — strip or rewrite anything that assumes the
   in-platform agent: the `lint` / `create_version` / `diff_patch_file` /
   `fetch_module_types` / `create_collection` / import-map tools, and the
   `LINT_ERROR` / `BROWSER_ERROR_RENDER` events plus preview-runtime specifics.
   Those events are delivered **only** to the in-platform agent — a local CLI
   agent never receives them, so external docs must not wait for or trigger on
   them. Re-express as CLI / general guidance, or drop it.
4. **`error-handling` is intentionally two documents** — `talizen-system` keeps
   the platform/preview version (`BROWSER_ERROR_RENDER`, preview-runtime, the
   built-in React runtime). The external skills carry a **CLI-oriented** version.
   Keep them separate; do not merge them back into one.

## Creght rebranding (external `creght` only)

Creght runs on Talizen, so only **prose brand words** change:

- Prose: `Talizen` → `Creght`; `talizen.com` → `creght.cn`.
- **Unchanged**: package imports stay `talizen`, `talizen/cms`, `talizen/form`;
  the config file stays `talizen.config.ts`; the locale cookie stays
  `CREGHT_LOCALE` (it is already Creght-named upstream).
