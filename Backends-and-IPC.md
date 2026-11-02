# Backends and IPC

## Why the system uses helper processes

Quickshell/QML handles rendering, state and interactions. Separate Bash/Python processes handle tool-specific logic such as network state, D-Bus notifications, clipboard history, app usage, recording and file search. Native OS events are preferred when possible, but not every subsystem is entirely event-driven.

## System backend: `scripts/backend_daemon.sh`

The daemon merges several event sources through `/tmp/qs_backend_fifo`:

| Signal | Source | Refreshed state |
| --- | --- | --- |
| `VOL` | `pactl subscribe` | default sink, volume, mute |
| `NET` | `nmcli monitor` | Wi-Fi SSID, strength, band |
| `BT` | system D-Bus signals from BlueZ | Bluetooth powered state and connected device |
| `BAT` | `udevadm monitor` | battery and AC status |
| `PERF` | power-profile D-Bus signals | profile |
| `TICK` | 30-second fallback | periodic refresh across those fields |

The daemon emits a **16-field `|`-separated snapshot** on standard output when it differs from the previous one. `.config/quickshell/shell.qml` runs the daemon through `Process` + `SplitParser` and assigns fields by index. **Changing the field order without updating the parser is a breaking change.**

> Known integration issue to investigate: `hyprland.lua` currently launches this daemon at startup, while `shell.qml` independently launches it. Both instances manipulate the same FIFO path. Prefer one clear process owner before shipping an unattended installer or refactoring event handling.

## Notifications: `scripts/notif_daemon.py`

Uses `dbus-python` and GLib to provide a desktop notification endpoint. It sends events such as:

```text
STATE|{"count": ..., "dnd": ..., "notifications": [...]}
POPUP|{"id": ..., ...}
```

The QML process parses the JSON payload and keeps popup/notification-list behavior separate. Competing notification daemons may conflict over the D-Bus well-known notification service name; don't run SwayNC, Dunst and this daemon simultaneously without an explicit strategy.

## Launcher data: `scripts/provider.sh`

The helper emits pipe-delimited records for different modes:

- `--apps`: discovers `.desktop` files and provides names/commands/icons.
- `--wifi` / `--bt`: queries connectivity information and generates action candidates.
- `--wallpaper <folder>`: enumerates wallpapers, caches color categories and supplies selection actions.
- `--system`: publishes semantic system actions.
- `--search-files <query>`: limited home-file discovery.

`Launcher.qml` consumes the records and implements UI behavior, keyboard navigation and actions. Treat this record format as a protocol, not an incidental print statement.

## Xavion

`components/XavionService.qml` owns shared backend state (model, availability, busy/thinking state, settings and message stream). Both the launcher-integrated assistant and the separate Xavion panel should use this service rather than spawn competing instances.

There are local state files under `.config/quickshell/state/`; **do not commit credentials, conversation history or private tokens**. The assistant backend itself has separate dependencies and setup requirements.

## Global shortcuts and Quickshell IPC

Examples from this repository:

```bash
# Overview toggle
qs ipc -p ~/.config/quickshell/overview call overview toggle

# AI Selection manual invocation
qs ipc -p ~/.config/quickshell/ai-selection call aiselection open

# Main shell: advance Alt+Tab
qs ipc -p ~/.config/quickshell call alttab next
```

The shell also exposes `GlobalShortcut` names such as `launcher`, `xavion` and `wallpaper_menu` for bindings in the Hyprland Lua configuration. These identifiers must match exactly.

## Debugging

When a component does not update, distinguish:

1. Does the upstream system service emit events?
2. Does the Bash/Python bridge still run?
3. Does it produce the expected field/JSON payload?
4. Does QML parse it and update its property/model?
5. Does the widget depend on that property correctly?

Avoid adding broad polling loops as a first fix. See [[Troubleshooting]].
