# Talizen Skills

> Agent skills for **[Talizen](https://www.talizen.com)** — the AI website builder that gives you the code.

[Talizen](https://www.talizen.com) lets you build a website with AI or from a Figma design, edit it visually, and publish it — or export the React + Tailwind source and host it anywhere. Sites come with a built-in CMS, forms and backend (database, server functions, user sign-in, Stripe payments). Pricing: free plan, or Pro at $12/month for custom domains on up to 3 sites.

The skills in this repository let coding agents such as Claude Code, Codex and Cursor deploy existing local websites to Talizen, build new sites from scratch, and customize Motion templates from your own editor.

| Skill | What it does |
| --- | --- |
| [talizen](skills/talizen/SKILL.md) | Deploy existing local websites (Vite, React, Next.js, HTML) to Talizen, or create, pull, edit, preview and publish Talizen sites via CLI. |
| [talizen-motion](skills/talizen-motion/SKILL.md) | Customize Motion templates or integrate their effects into existing projects. Includes the template catalog and the Sphere portfolio recipe. Single techniques (pool caustics, scroll scenes…) are in [talizen/motion-skills](https://github.com/talizen/motion-skills). |

## Deploy a local website with your AI agent

Already built a site locally with Claude Code, Cursor or Codex? Paste this into your coding agent inside the project folder:

```text
Deploy this local website to Talizen.
1. Install the Talizen CLI (npm install -g talizen-cli) and the talizen skill (npx --yes skills add talizen/skills --skill talizen -g -y).
2. Run `talizen login` and wait until I finish signing in in the browser.
3. Create a Talizen project (`talizen project create`) and adapt my existing pages, styles, imports and local assets to Talizen's React + Tailwind format (upload local images with `talizen upload`).
4. Push the code (`talizen push`), publish the site (`talizen publish`), then give me the live URL and the editor URL.
```

Or to build and publish a new site from scratch:

```text
Build and publish a website for me on Talizen.
1. Install the Talizen CLI (npm install -g talizen-cli) and the talizen skill (npx --yes skills add talizen/skills --skill talizen -g -y).
2. Run `talizen login` and wait until I finish signing in in the browser.
3. Create a new project and build: <describe your site>.
4. Push the code, publish the site, then give me the live URL and the editor URL.
```

See the [AI Agents guide](https://www.talizen.com/ai-agents) for the full workflow.

## Install Talizen Motion with your AI agent

Paste this into your coding agent:

```text
Install the talizen-motion skill from https://github.com/talizen/skills.
Follow https://github.com/talizen/skills/blob/main/docs/install-motion.md
and install only talizen-motion for the coding agent I am using.
```

Or run the non-interactive installer (requires Node.js 22.20+):

```bash
npx --yes skills add talizen/skills --skill talizen-motion -g -y
```

To explicitly target one agent, add `-a codex`, `-a claude-code` or `-a cursor`. Omit `-g` to install for the current project only. See the [AI installation guide](docs/install-motion.md) for verification and the Codex installer alternative.

After installation, try:

```text
Use talizen-motion to adapt Sphere into my photography portfolio.
```

```text
Use talizen-motion to add Sphere's spinning work gallery to my existing React homepage.
```

The skill contains instructions and integration recipes. It does not include template source: free templates such as Sphere need only a free account; Pro templates require the appropriate source-code entitlement. Installing the skill does not sign in, buy a template or deploy a website.

**Links:** [Website](https://www.talizen.com) · [Pricing](https://www.talizen.com/pricing) · [Help Center](https://www.talizen.com/docs/start) · [Talizen Skill guide](https://www.talizen.com/docs/talizen-skill) · [API for AI agents](https://www.talizen.com/api)

## About this repository

This repository provides Codex/agent skills for Talizen. They help agents understand Talizen project structure, CLI workflows, page development conventions, CMS/Form/SEO features, and other platform capabilities.

## What This Skill Does

- Guides agents through Talizen CLI workflows for creating projects, pulling, pushing, syncing, previewing, and publishing sites.
- Enforces Talizen page development conventions, such as `/page` routes, the `/component` directory, native `<a>` navigation, and `getServerSideProps` for data loading.
- Helps write React + Tailwind v4 pages and components that follow Talizen platform requirements.
- Provides implementation references for common platform capabilities such as CMS, form submissions, SEO metadata, sitemaps, and carousel components.
- Helps debug local-to-platform sync, preview, and publishing issues.

## Examples

```text
Add an About page to this Talizen project, following the existing page and component structure. {YOUR_TALIZEN_PROJECT_EDIT_URL like https://talizen.com/editor/project/pveao61akhoy/site/pveao646es1u}
```

```text
Connect the homepage to Talizen CMS data, using the schema and types that already exist in the project. {YOUR_TALIZEN_PROJECT_EDIT_URL like https://talizen.com/editor/project/pveao61akhoy/site/pveao646es1u}
```

```text
Optimize the project's SEO configuration, including title, description, keywords, Open Graph, and related metadata. {YOUR_TALIZEN_PROJECT_EDIT_URL like https://talizen.com/editor/project/pveao61akhoy/site/pveao646es1u}
```

## Install the Talizen platform skill

Install with `npx`:

```bash
npx --yes skills add talizen/skills --skill talizen -g -y
```

Or use `bunx`:

```bash
bunx skills add talizen/skills --skill talizen -g -y
```

After installation, supported Codex/agent environments will automatically load the corresponding skill guidance when working with Talizen projects.

## Update

Update to the latest version with `npx`:

```bash
npx skills update talizen
```

Or use `bunx`:

```bash
bunx skills update talizen
```

Re-running the add command above also works — it is idempotent and pulls the latest.
