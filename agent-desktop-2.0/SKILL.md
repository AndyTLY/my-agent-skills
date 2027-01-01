---
name: agent-desktop-2.0
tags: computer-use, desktop-automation, accessibility, ai-agent, gui-automation, cli, background, multi-monitor, multi-agent
requirements:
  - agent-desktop
description: >
  Operate desktop GUIs on macOS, Windows, and Linux via native accessibility trees using the
  agent-desktop CLI (2.0 optimized workflow). Use when an agent needs to inspect UI state,
  act on controls (click, type, select, toggle, scroll, drag, shortcuts), run non-intrusive
  single-screen background or multi-monitor multi-agent virtual cursor sessions, manage
  apps/windows/clipboard/screenshots/notifications, or run isolated macOS desktop sandboxes.
---

# agent-desktop 2.0

CLI that reads and operates desktop apps via the OS accessibility tree. Every command outputs one JSON envelope (`ok`, `data` or `error`). The observe → act → verify loop runs in you.

## First run

1. Run `agent-desktop status` to check platform, permissions, and `supported_surfaces`.
2. Run `agent-desktop skills get platform` to load OS-specific rules (macOS, Windows, or Linux).
3. Use `agent-desktop <command> --help` for exact flags rather than guessing.

Done when platform, permissions, and OS-specific guidance are known before your first GUI action.

## The loop: observe → act → verify

Use `find` when you know the role or exact name. Otherwise map the app shallowly and drill into one region:

```sh
agent-desktop snapshot --skeleton --app "Notes" -i --compact   # shallow map; children_count on cut branches
agent-desktop snapshot --root @s8f3k2p9:e3 -i --compact        # drill into one region
agent-desktop click @s8f3k2p9:e12                              # act on a qualified ref
agent-desktop snapshot --root @s8f3k2p9:e3 -i --compact        # verify by re-reading the same region
```

- **Small apps:** take a full `snapshot -i` directly (skip `--skeleton`).
- **Repeated buttons across rows:** `-i` drops static-text row labels. Drill the row's container with `--root` and omit `-i` to read context. On Windows/Linux this identifies the row but does not make a repeated twin button actionable by ref (see Refs below).
- **`--root` scope:** drilling adds new refs to the same snapshot ID. Refs outside the subtree and the drilled root itself remain valid; prior refs *inside* the subtree are replaced and return `STALE_REF`.
- **Overlays:** when an action opens a menu, sheet, or alert, `data.surfaces` lists it. Target that surface next, and take it directly without `--skeleton` (surfaces are already focused).
- **Async UI:** use `wait` (see `commands-system.md`) instead of fixed sleeps.

## Refs and errors

Output refs are qualified: `@<snapshot_id>:e<N>` (e.g. `@s8f3k2p9:e1`). Pass them unchanged. Only addressable elements receive refs. Each ref is re-identified before acting:
- **macOS:** refs carry the element's own address, so identical twins each keep a valid ref.
- **Windows / Linux:** a ref resolves only if it is unique in the captured window (role, native id, name, description), counted even beneath skeleton/depth cuts, and still matches one live element. Identical twins have no ref path; use `--headed mouse-click --xy X,Y` only with explicit user permission (unsupported on Linux Wayland).

| Error code | Meaning / `details.kind` | Next step |
|------------|--------------------------|-----------|
| `STALE_REF` | Element gone or replaced (`saved_ref_absent`, `retained_object_stale`) | Take a fresh snapshot and use the new ref. |
| `AMBIGUOUS_TARGET` | Twin appeared (`saved_ref_ambiguous`) or not unique at capture (`identity_not_unique`) | Act on a unique control. If `identity_not_unique` followed a partial read, re-snapshot with a larger `--timeout-ms`. |
| `TIMEOUT` | `resolution_identity_unknown`: live read timed out; nothing was sent | Safe to retry the command. |
| `SNAPSHOT_NOT_FOUND` | Snapshot ID expired | Take a fresh snapshot. |

## Delivery and retry

Action results include `data.disposition` and errors include `error.disposition` (`delivery`, `retry`). Observation commands omit `disposition` on success; their errors and every `INVALID_ARGS` refusal report `not_delivered` with `retry: safe`.

- **Retry or substitute only when `disposition.retry` is `safe`** (i.e. `delivery` is `not_delivered`).
- **Any other delivery state** may have already landed—retrying can double-submit or undo a `toggle`. Read live state (`get`, `is`, or a fresh snapshot) and inspect `details.post_state` before deciding.
- Branch on `error.code` and `error.disposition` (message/suggestion text may change). When `details.retryable` is `false`, switch approaches instead of waiting.

## Headless, background, multi-monitor, and `--headed`

Ref actions are **headless by default**: they use semantic accessibility calls without taking focus, moving the cursor, synthesizing keys, or touching the clipboard. If no semantic path exists, the action fails closed.

- **Single-screen background & multi-monitor non-hijack:** when working alongside the user—whether behind their active window on 1 screen or on a secondary display—follow [references/background-and-cursors.md](references/background-and-cursors.md): lock targets by `--window-id`, enable `--cursor --multi-agent` with the snappy preset, prefer `set-value` for text, and never call bare `press`, `launch --activate`, `clipboard-set`, `focus-window`, or `--headed` without explicit permission. When headless fails, escalate through the 3-tier zero-hijack rescue ladder (alternative headless/menubar paths → Safari Apple-Events JS / Chrome CDP for web apps → headless macOS Sandbox).
- **`--headed` boundary:** pass global `--headed` only when the user explicitly allows physical input (double-click, hover, drag, focus). Never fall back to `--headed` to mask a headless failure. Raw `--xy` coordinates never imply focus.

## Shell syntax

Examples use POSIX shell. In PowerShell, quote every ref (`'@s8f3k2p9:e1'`) so `@` is not parsed as splatting, use `$env:NAME = 'value'` instead of `export`, and parse JSON with `| ConvertFrom-Json`.

## References

Open only the reference needed for the current task (core refs are also available via `agent-desktop skills get desktop <name>`):

| Reference | Read when |
|-----------|-----------|
| [references/background-and-cursors.md](references/background-and-cursors.md) | Working in the background on 1 screen or on a secondary monitor without stealing mouse/focus/clipboard, or configuring snappy multi-agent virtual cursors |
| [references/commands-observation.md](references/commands-observation.md) | `snapshot`, `find`, `get`, `is`, `screenshot`, `list-surfaces`, partial trees, `--root` rules |
| [references/commands-interaction.md](references/commands-interaction.md) | Choosing click, type, set-value, select, toggle, scroll, press, mouse commands, or debugging action errors |
| [references/commands-system.md](references/commands-system.md) | Launching/closing apps, windows, clipboard, `wait`, `batch`, sessions, multi-agent cursors, tracing |
| [references/workflows.md](references/workflows.md) | Worked patterns (forms, menus, dialogs, waiting for a new window, scroll-find, drag) and anti-patterns |
| [references/sandboxes.md](references/sandboxes.md) | Creating, starting, inspecting, or cleaning up isolated macOS desktop VMs |
