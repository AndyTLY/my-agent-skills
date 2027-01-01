# my-agent-skills

Curated, agent-optimized skills for AI coding assistants.

## Included Skills

### [`agent-desktop`](agent-desktop/SKILL.md)

Operate desktop GUIs on macOS, Windows, and Linux through native accessibility trees using the [`agent-desktop`](https://agent-browser.dev/desktop) CLI.

**What changed in this optimized version:**
- **Tighter trigger description** — cuts always-loaded context cost while keeping one clear trigger per distinct capability.
- **Progressive disclosure** — moved cold-path macOS VM sandbox documentation out of `SKILL.md` into [`agent-desktop/references/sandboxes.md`](agent-desktop/references/sandboxes.md).
- **Scannable error table** — turned dense ref-error bullets into a quick-reference lookup table.
- **Relative local links** — reference docs work both directly in GitHub/offline and via `agent-desktop skills get desktop <name>`.

## Structure

```text
my-agent-skills/
├── README.md
└── agent-desktop/
    ├── SKILL.md
    └── references/
        ├── commands-interaction.md
        ├── commands-observation.md
        ├── commands-system.md
        ├── sandboxes.md
        └── workflows.md
```

## Install

Clone this repo and symlink (or copy) `agent-desktop` into your agent's skills directory:

```sh
git clone https://github.com/AndyTLY/my-agent-skills.git
ln -s "$(pwd)/my-agent-skills/agent-desktop" ~/.gemini/config/skills/agent-desktop
```

Requires the `agent-desktop` CLI installed and on your `PATH`.
