# Sandboxes

A sandbox is a desktop managed on your machine by a provider. The supported provider is `macos`: a macOS VM on an Apple Silicon Mac running macOS 13 or later. Linux and Windows have no built-in provider; for container setups there, see `agent-browser.dev/desktop/guides/docker-container`.

## Provider check and install

```sh
agent-desktop sandbox install           # report the provider's state
agent-desktop sandbox install macos     # compile and sign the VM host and guest agent, then report ready
```

## Lifecycle commands

```sh
agent-desktop sandbox create demo --provider macos --set from=base   # clone a configured sandbox; or --set ipsw=latest to install
agent-desktop sandbox start demo                                   # start headless; add --window to show its desktop
agent-desktop sandbox status demo                                  # state, message, and next command
agent-desktop sandbox list                                         # every sandbox and its state
agent-desktop sandbox exec demo -- status                          # run a command in the guest
agent-desktop sandbox stop demo                                    # stop the sandbox
agent-desktop sandbox rm demo                                      # remove a stopped sandbox
```

## Naming and rules

- Names: 1–32 lowercase letters, digits, or hyphens, starting with a letter or digit.
- `create` requires exactly one source: `--set from=<sandbox>`, `--set ipsw=latest`, or `--set ipsw=<path>`.
- `start` returns `working`, or `needs_setup` when the guest agent is not answering; wait until `status` reports `running` before calling `exec`.
- `exec` returns the guest's JSON envelope and exit status; a provider failure returns a host error.
- `rm` refuses a sandbox reported as `running`; stop it first.

## States

Read `state`, `message`, and optional `next` (`ok: true` alone does not mean the sandbox is ready).

| State | Action |
|-------|--------|
| `unavailable` | Satisfy the host requirements in `message` and `next`. |
| `missing` | Install the provider (`agent-desktop sandbox install macos`). |
| `ready` | Create a sandbox. |
| `working` | Repeat the command in `next` until it finishes. |
| `needs_setup` | Have a person complete guest setup, then re-check `status`. |
| `running` | Run guest commands via `exec`, or `stop` before removal. |
| `stopped` | `start` to use it, or `rm` to delete it. |
| `broken` | Follow `next`; a broken sandbox may need removal. |

## Security boundary and limits

- A sandbox separates the **desktop**, not the network or the host. Sandboxes on one host share a virtual network and can reach the host's network services; keep one trust level per host.
- The host communicates with the guest over the VM's own socket device: only the process running the VM can open it, and `agent-desktop-guest` rejects any caller other than the host.
- The host sends commands only to the agent whose key it recorded at setup, and the guest executes `agent-desktop` directly with the arguments after `--` (never a shell).
- Inside the guest, Accessibility permission belongs to `agent-desktop-guest`.
- Cloning a configured macOS VM has been tested end to end; installing the first VM from a macOS image is experimental. See `agent-browser.dev/desktop/sandboxes/macos` for provider setup steps and limits.
