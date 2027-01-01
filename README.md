# my-agent-skills

Curated, agent-optimized skills for AI coding assistants.

## Included Skills

### [`agent-desktop-2.0`](agent-desktop-2.0/SKILL.md)

Operate desktop GUIs on macOS, Windows, and Linux through native accessibility trees using the [`agent-desktop`](https://agent-browser.dev/desktop) CLI — enhanced with **single-screen background mode**, **multi-monitor non-hijack guardrails**, and **snappy multi-agent virtual cursors**.

**What changed in 2.0 (modifications from upstream `vercel-labs/agent-desktop`):**
- **Single-screen background & multi-monitor workflow** — added [`references/background-and-cursors.md`](agent-desktop-2.0/references/background-and-cursors.md) that auto-adapts to 1 display (operating unminimized apps behind the user's foreground window) or 2+ displays (locking secondary-display windows via `--window-id`), blocking focus/mouse/clipboard hijacks (`focus-window`, `--headed`, bare `press`, `launch --activate`, `clipboard-set`).
- **3-tier zero-hijack rescue ladder** — automatically escalates from alternative headless paths (`type --stdin`, `scroll-to`, `--surface menubar`, `press --window-id`) → browser-native background channels (including **Safari background `do JavaScript` via Apple Events** with React-safe input dispatch, plus Chrome CDP) → isolated headless macOS Sandbox.
- **Snappy & Clean multi-agent virtual cursor preset** — standardized `--cursor --multi-agent` with straight, zero-tremor, zero-overshoot fast travel (`--size 1.0 --travel-ms 30,120 --bow 0 --overshoot 0 --tremor 0 --dwell-ms 0`), color-coded per-agent IDs, live intent labels (`--label`), and one-window-per-agent isolation.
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
        ├── background-and-cursors.md
        ├── commands-interaction.md
        ├── commands-observation.md
        ├── commands-system.md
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
