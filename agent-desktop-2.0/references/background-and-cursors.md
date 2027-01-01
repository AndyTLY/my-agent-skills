# Non-Intrusive Background, Multi-Monitor & Multi-Agent Virtual Cursors

Use this playbook whenever the user keeps working on their Mac while one or more AI agents operate other desktop apps—whether on a **single screen (background mode)** or across **multiple monitors (secondary-display mode)**—without stealing the real mouse, keyboard focus, or foreground window.

## 1. Detect display mode and lock target windows

Check connected displays and find the target app's window ID first:

```sh
agent-desktop list-displays
agent-desktop list-windows --app "Notes"
```

- **1 display (Single-Screen Background Mode):**
  - Keep the AI's target app **open behind the user's foreground window**—never minimized to the Dock and never hidden (`Cmd+H`), because macOS marks minimized/hidden windows inaccessible (`WINDOW_NOT_FOUND` or `accessible: false`).
  - Do **not** call `restore` silently if a window is minimized (it pops forward); ask the user to unminimize it behind their active window.
  - Always pass `--window-id w-<id>` on `snapshot`, `press`, and actions so commands hit only the background window.
- **2+ displays (Secondary-Monitor Mode):**
  - Pick the display where `is_primary` is `false` and lock a target window whose `bounds` fall on that secondary display with `--window-id w-<id>`.
  - If the user asks you to park an app on the secondary display first:
    ```sh
    agent-desktop move-window --window-id w-<id> --x <secondary_x> --y <secondary_y>
    ```

## 2. Start a multi-agent session with the "Snappy & Clean" cursor preset

Start one shared session with per-agent virtual cursors (`--size 1.0`, straight path, zero tremor, zero overshoot, fast travel, click ripple kept on):

```sh
export AGENT_DESKTOP_SESSION="$(agent-desktop session start --name "bg-agents" --cursor --multi-agent | jq -r '.data.session_id')"

agent-desktop --session "$AGENT_DESKTOP_SESSION" --agent-id "agent-1" cursor-overlay enable \
  --accent "#3B82F6" --label "Agent 1" --size 1.0 \
  --travel-ms 30,120 --bow 0 --overshoot 0 --tremor 0 --dwell-ms 0

agent-desktop --session "$AGENT_DESKTOP_SESSION" --agent-id "agent-2" cursor-overlay enable \
  --accent "#10B981" --label "Agent 2" --size 1.0 \
  --travel-ms 30,120 --bow 0 --overshoot 0 --tremor 0 --dwell-ms 0
```

### Recommended multi-agent palette & isolation

| Subagent | `--agent-id` | `--accent` | Purpose hint (`--label`, <= 6 words) |
|----------|--------------|------------|--------------------------------------|
| Agent 1 | `agent-1` | `#3B82F6` (Blue) | e.g. `"Drafting note"` |
| Agent 2 | `agent-2` | `#10B981` (Green) | e.g. `"Checking status"` |
| Agent 3 | `agent-3` | `#F59E0B` (Amber) | e.g. `"Exporting file"` |
| Agent 4 | `agent-4` | `#A855F7` (Purple) | e.g. `"Verifying UI"` |

- **One window per agent:** when running multiple background subagents in parallel, assign each `--agent-id` a distinct `--window-id` (or distinct app) so concurrent UI mutations do not trigger `STALE_REF` on another agent's refs.
- **Single-screen visual note:** on 1 display, virtual cursors draw on top of the screen at the background window's coordinates without moving the user's real mouse. If the user asks for quiet/invisible background mode, run `agent-desktop --session "$AGENT_DESKTOP_SESSION" cursor-overlay disable` (or add `--no-ripple --no-highlight`).
- **Always clean up** when done so overlays do not linger:
  ```sh
  agent-desktop session end "$AGENT_DESKTOP_SESSION"
  ```

## 3. Background-safe command matrix (anti-hijack guardrails)

macOS shares **one** hardware mouse pointer, **one** keyboard focus, and **one** system clipboard across all monitors. Virtual cursors are visual overlays for **headless** accessibility calls—they do not create a second hardware mouse.

| Safe in background (default) | Forbidden without explicit user permission | Why |
|------------------------------|--------------------------------------------|-----|
| `snapshot --window-id`, `find`, `get`, `is` | `focus-window`, `focus`, `restore` | Brings background window forward and steals keyboard focus |
| `set-value` (preferred for text), `clear`, `type --stdin` | `clipboard-set` | Overwrites the user's foreground copy/paste clipboard |
| `click`, `select`, `check`, `uncheck`, `expand`, `collapse`, `scroll` | `--headed`, `--xy`, `drag`, `hover`, `double-click`, `triple-click` | Moves the user's real hardware mouse cursor |
| `press <combo> --window-id w-<id>` (headless) | Bare `press <combo>` (no `--window-id` / `--app`) | Sends keystrokes into the user's foreground work window |
| `launch "<App>"` (without `--activate`) | `launch "<App>" --activate` | Pops the launched app in front of the user's window |

- **Text entry order:** prefer `set-value` first (fastest, purely semantic, zero focus conflict) and verify with `get`; fall back to headless `type` only if the app ignores `set-value`.

## 4. Fail-fast fallback for non-semantic apps

Never fall back to `--headed` to mask a headless failure. If an app—especially a complex web app such as Safari + Google Flow—returns `ACTION_NOT_SUPPORTED`, `POLICY_DENIED`, or `postcondition_mismatch`, stop immediately, report the blocked control, and recommend a true zero-hijack alternative:

1. **Browser-native automation** (Chrome DevTools / Playwright / CDP) — controls the webpage DOM directly inside the tab with zero mouse or focus stealing.
2. **Headless macOS Sandbox** (see [sandboxes.md](sandboxes.md)) — runs an isolated macOS VM with its own cursor and focus completely invisible in the background (`agent-desktop sandbox start <name>`), or visible on a secondary monitor with `--window`.
