# my-agent-skills

Curated, agent-optimized skills for AI coding assistants.

## Included Skills

### [`agent-desktop-2.0`](agent-desktop-2.0/SKILL.md)

Operate desktop GUIs on macOS, Windows, and Linux through native accessibility trees using the [`agent-desktop`](https://agent-browser.dev/desktop) CLI — enhanced with **multi-monitor non-hijack guardrails** and **snappy multi-agent virtual cursors**.

**What changed in 2.0 (modifications from upstream `vercel-labs/agent-desktop`):**
- **Multi-monitor non-hijack workflow** — added [`references/multi-monitor-cursors.md`](agent-desktop-2.0/references/multi-monitor-cursors.md) to lock target windows on secondary displays via `--window-id`, forbid silent fallback to `focus-window` or `--headed`, and fail fast with browser/sandbox guidance on complex web apps.
- **Snappy & Clean multi-agent virtual cursor preset** — standardized `--cursor --multi-agent` with straight, zero-tremor, zero-overshoot fast travel (`--travel-ms 30,120 --bow 0 --overshoot 0 --tremor 0 --dwell-ms 0`), color-coded per-agent IDs, and live intent labels (`--label`).
- **Tighter trigger description** — cuts always-loaded context cost while keeping one clear trigger per distinct capability.
- **Progressive disclosure** — moved cold-path macOS VM sandbox documentation out of `SKILL.md` into [`references/sandboxes.md`](agent-desktop-2.0/references/sandboxes.md).
- **Scannable error table** — turned dense ref-error bullets into a quick-reference lookup table.
- **Relative local links** — reference docs work directly on GitHub/offline as well as via `agent-desktop skills get desktop <name>`.

## Structure

```text
my-agent-skills/
├── LICENSE
├── README.md
└── agent-desktop-2.0/
    ├── SKILL.md
    └── references/
        ├── commands-interaction.md
        ├── commands-observation.md
        ├── commands-system.md
        ├── multi-monitor-cursors.md
        ├── sandboxes.md
        └── workflows.md
```

## Install

Clone this repo and symlink (or copy) `agent-desktop-2.0` into your agent's skills directory:

```sh
git clone https://github.com/AndyTLY/my-agent-skills.git
ln -s "$(pwd)/my-agent-skills/agent-desktop-2.0" ~/.gemini/config/skills/agent-desktop-2.0
```

Requires the `agent-desktop` CLI installed and on your `PATH`.

## Attribution & License

`agent-desktop-2.0` is adapted from the official `agent-desktop` skill published by **Vercel Labs** ([`vercel-labs/agent-desktop`](https://github.com/vercel-labs/agent-desktop), `agent-browser.dev/desktop`), licensed under the **Apache License 2.0**.

See [LICENSE](LICENSE) for the full license text. All modifications in this repository are documented in the list above and distributed under the same Apache License 2.0.
