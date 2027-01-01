# Multi-Monitor Non-Hijack & Multi-Agent Virtual Cursors

Use this playbook when the user is working on their **primary display** while one or more AI agents operate apps on a **secondary display**.

## 1. Lock the target window on the secondary display

Discover connected displays and locate the target window before taking any action:

```sh
# Find displays — look for is_primary: false
agent-desktop list-displays

# Find the target app's windows and pick the one whose bounds fall on the secondary display
agent-desktop list-windows --app "Notes"
```

- Always pass `--window-id w-<id>` on `snapshot` and actions so the agent never touches windows on the primary display.
- If the user asks you to move the AI's app onto the secondary display first, use:
  ```sh
  agent-desktop move-window --window-id w-<id> --x <secondary_x> --y <secondary_y>
  ```
- **Never** call `focus-window` during background work on a secondary display—focus steals keyboard input from the user's primary display.

## 2. Start a multi-agent session with the "Snappy & Clean" cursor preset

Enable visual virtual cursors so the user can see which agent is acting on the secondary display without touching the real hardware mouse:

```sh
export AGENT_DESKTOP_SESSION="$(agent-desktop session start --name "secondary-screen" --cursor --multi-agent | jq -r '.data.session_id')"

# Snappy & Clean preset: straight line, zero tremor, zero overshoot, fast travel, ripple kept on
agent-desktop --session "$AGENT_DESKTOP_SESSION" --agent-id "agent-1" cursor-overlay enable \
  --accent "#3B82F6" --label "Agent 1" \
  --travel-ms 30,120 --bow 0 --overshoot 0 --tremor 0 --dwell-ms 0

agent-desktop --session "$AGENT_DESKTOP_SESSION" --agent-id "agent-2" cursor-overlay enable \
  --accent "#10B981" --label "Agent 2" \
  --travel-ms 30,120 --bow 0 --overshoot 0 --tremor 0 --dwell-ms 0
```

### Recommended multi-agent palette

| Subagent | `--agent-id` | `--accent` | Purpose hint (`--label`, <= 6 words) |
|----------|--------------|------------|--------------------------------------|
| Agent 1 | `agent-1` | `#3B82F6` (Blue) | e.g. `"Drafting note"` |
| Agent 2 | `agent-2` | `#10B981` (Green) | e.g. `"Checking status"` |
| Agent 3 | `agent-3` | `#F59E0B` (Amber) | e.g. `"Exporting file"` |
| Agent 4 | `agent-4` | `#A855F7` (Purple) | e.g. `"Verifying UI"` |

- Pass `--session "$AGENT_DESKTOP_SESSION" --agent-id "<id>"` on every desktop UI action.
- Update `--label` when switching phases so the user can glance at the secondary monitor and immediately see what each agent is doing.
- Always clean up when the workflow finishes so overlays do not linger:
  ```sh
  agent-desktop session end "$AGENT_DESKTOP_SESSION"
  ```

## 3. Strict non-hijack guardrails

macOS shares **one** hardware mouse pointer and **one** keyboard focus across all monitors. Virtual cursors are visual overlays for **headless** accessibility actions—they do not create a second OS hardware cursor.

- **Default to strict headless delivery.** Do **not** pass `--headed`, `--xy`, `focus-window`, `drag`, `hover`, `double-click`, or `triple-click` unless the user explicitly permits taking over their mouse/focus.
- **Never silently fall back to `--headed`** when a headless action fails.
- **Fail fast on complex web apps (e.g. Safari + Google Flow):** if a web app returns `ACTION_NOT_SUPPORTED`, `POLICY_DENIED`, or `postcondition_mismatch`, stop immediately, report the exact control that refused headless delivery, and recommend one of two zero-hijack alternatives:
  1. **Browser-native automation** (Chrome DevTools / Playwright / CDP) — interacts with the DOM inside the browser tab with zero mouse or focus stealing.
  2. **Isolated macOS Sandbox** (see [sandboxes.md](sandboxes.md)) — runs a separate VM desktop with its own independent cursor and focus, which can be displayed in a window on the secondary monitor (`agent-desktop sandbox start <name> --window`).
