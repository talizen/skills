# Install Talizen Motion for your coding agent

Give this page's URL to your AI coding agent and ask it to install the skill.

The source is the public repository `https://github.com/talizen/skills`, directory
`skills/talizen-motion`. The skill consists of `SKILL.md`, `agents/openai.yaml`
and three documents under `references/`. No template purchase, account sign-in
or website deployment is part of installation.

## Instructions for the installing agent

1. Use your environment's existing skill installer if it supports GitHub
   repositories. Specify repo `talizen/skills`, path `skills/talizen-motion`,
   ref `main`. Read the skill before installing; preserve its supporting files.
2. Otherwise check `node --version` and use the Skills CLI below. It requires
   Node.js 22.20 or later. Target the current coding agent explicitly when its
   identity is known; do not install into every agent using `--all`.
3. Default to user-level installation as shown below, unless the user requested
   project-only installation (omit `-g` for that). Inspect an existing
   `talizen-motion` installation before replacing local changes.
4. Verify that the installed skill contains `SKILL.md` and all three referenced
   Markdown files. Report the installation location and how to invoke the skill.
   If it is not visible in the current session, start a new agent session or use
   the client's skill reload action.

### Non-interactive Skills CLI

Codex:

```bash
npx --yes skills add talizen/skills --skill talizen-motion -a codex -g -y
```

Claude Code:

```bash
npx --yes skills add talizen/skills --skill talizen-motion -a claude-code -g -y
```

Cursor:

```bash
npx --yes skills add talizen/skills --skill talizen-motion -a cursor -g -y
```

For another supported agent, use its Skills CLI identifier. To let the installer
detect agents, omit `-a`. The first `--yes` is for npm; the final `-y` makes skill
installation non-interactive. Do not invent npm packages named `talizen-motion`.

Verify a global install:

```bash
npx --yes skills list -g
```

### Codex built-in installer alternative

When the `skill-installer` skill is available, follow its instructions and use
its `scripts/install-skill-from-github.py` helper with these arguments:

```text
--repo talizen/skills --path skills/talizen-motion --ref main
```

Resolve the helper from the installed skill location; do not assume a particular
user's absolute filesystem path. This route does not require Node.js. The helper
normally refuses to overwrite an existing skill; handle local changes explicitly.

## Try it

```text
Use talizen-motion to customize Sphere for my photography portfolio.
```

```text
Use talizen-motion to integrate Stillwater's water effect into my existing hero.
```

The skill will inspect the target project, acquire source when needed, and follow
the selected template's recipe. Free/Pro template access is separate from skill
installation. Source downloads may require the user to authenticate through the
existing `@talizen/templates` CLI.

## Technique skills

Single techniques taken apart from Motion sites (pool caustics, scroll-driven
scenes and more) are separate skills in `https://github.com/talizen/motion-skills`.
Install them only when the user asks:

```bash
npx --yes skills add talizen/motion-skills -g -y
```

## Update

For an installation managed by the Skills CLI:

```bash
npx --yes skills update talizen-motion -g -y
```

Review local modifications before updating. For other installers, use their
update process with the same repository and skill path.
