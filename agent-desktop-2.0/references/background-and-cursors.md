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

## 4. Three-tier zero-hijack rescue ladder

When a headless action fails (`ACTION_NOT_SUPPORTED`, `POLICY_DENIED`, `postcondition_mismatch`), **never** fall back to `--headed` or `focus-window`. Escalate through these three zero-hijack tiers in order:

### Tier 1: Alternative headless paths (native macOS apps)
1. **Text entry:** `set-value` ignored → try headless `type --stdin`, then verify with `get`.
2. **Off-screen control:** `click` failed because element is scrolled away → run `scroll-to @ref` (or `scroll` on the parent container), then retry `click`.
3. **Stubborn button / submit:** try `press return --window-id w-<id>` (or the app's documented shortcut with `--window-id`), or trigger the equivalent action through the app's native menu bar (`snapshot --app "<App>" --surface menubar`, which supports headless `AXPress` on macOS).

### Tier 2: Browser-native background channel (web apps in Safari or Chrome)
Complex web apps (React/Next.js editors such as Google Flow, Canva, web dashboards) often ignore macOS Accessibility clicks/values. Switch to a browser-native channel instead of stealing the mouse:

- **Safari (user's existing logged-in tab, zero focus stealing):**
  - **One-time user setup in Safari:** `Safari → Settings → Advanced → Show features for web developers`, then `Develop → Allow JavaScript from Apple Events`.
  - **Never** call `activate` on Safari in AppleScript (that steals focus). Target the exact background tab by URL substring:
    ```sh
    # Inspect matching background Safari tabs (read-only, no focus change)
    osascript -e '
      tell application "Safari"
        set out to ""
        repeat with w in windows
          repeat with t in tabs of w
            if URL of t contains "labs.google" then
              set out to out & (id of w) & ":" & (index of t) & " " & (name of t) & " | " & (URL of t) & linefeed
            end if
          end repeat
        end repeat
        return out
      end tell
    '
    ```
  - **React-safe background input & click** (JSON-encode selector and text first so quotes, newlines, and Unicode never break JS, and dispatch `input`/`change` events so React state updates):
    ```sh
    SEL_JSON=$(python3 -c 'import json,sys; print(json.dumps(sys.argv[1]))' "textarea")
    TXT_JSON=$(python3 -c 'import json,sys; print(json.dumps(sys.argv[1]))' "A cinematic sunrise over Tokyo")
    osascript - "labs.google" "$SEL_JSON" "$TXT_JSON" <<'APPLESCRIPT'
    on run argv
      set urlMatch to item 1 of argv
      set selJson to item 2 of argv
      set txtJson to item 3 of argv
      set jsCode to "(() => {
        const el = document.querySelector(" & selJson & ");
        if (!el) return 'ERR:NOT_FOUND';
        const val = " & txtJson & ";
        const proto = el.tagName === 'TEXTAREA' ? HTMLTextAreaElement.prototype : HTMLInputElement.prototype;
        const setter = Object.getOwnPropertyDescriptor(proto, 'value')?.set;
        if (setter) { setter.call(el, val); }
        else if (el.isContentEditable) { el.textContent = val; }
        else { el.value = val; }
        el.dispatchEvent(new Event('input', { bubbles: true }));
        el.dispatchEvent(new Event('change', { bubbles: true }));
        return 'OK:' + (el.value ?? el.textContent).length;
      })()"
      tell application "Safari"
        repeat with w in windows
          repeat with t in tabs of w
            if URL of t contains urlMatch then
              return do JavaScript jsCode in t
            end if
          end repeat
        end repeat
        return "ERR:TAB_NOT_FOUND"
      end tell
    end run
    APPLESCRIPT
    ```
  - Note: if `osascript` returns a permission error mentioning Apple Events JavaScript, stop and remind the user to enable `Develop → Allow JavaScript from Apple Events` in Safari.
- **Chrome / Chromium:** use `chrome-devtools` MCP or `agent-desktop launch "Google Chrome" --cdp` to drive the page DOM directly in the background.

### Tier 3: Isolated macOS Sandbox (canvases, games, or apps requiring a real pointer)
When a target truly requires physical mouse gestures (drag-and-drop, canvas drawing, or custom controls that reject both Accessibility and JS DOM clicks), run it inside an isolated **macOS Sandbox** (see [sandboxes.md](sandboxes.md)):
- **Single-screen invisible background:** `agent-desktop sandbox start <name>` (headless VM with its own independent mouse & keyboard).
- **Secondary-monitor visible view:** `agent-desktop sandbox start <name> --window` (park the VM window on the secondary monitor).
