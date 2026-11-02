# Architecture

## Overview

This repository defines a **user-space desktop shell layered on a Wayland compositor**. It is not a replacement for a kernel, login manager or session manager.

```mermaid
flowchart TD
  L[Login / Hyprland session] --> H[hyprland.lua]
  H --> Q[Main Quickshell shell.qml]
  H --> A[AI Selection instance]
  H --> O[Overview instance]
  Q --> UI[Dynamic Island / Launcher / Dock / Control Center]
  Q --> X[XavionService]
  Q --> B[backend_daemon.sh]
  Q --> N[notif_daemon.py]
  B --> S[NetworkManager / PipeWire / BlueZ / udev]
  N --> D[Desktop notifications via D-Bus]
  H --> C[Hyprland blur / plugin rules]
  C --> UI
  W[awww + Pywal] --> C
  W --> UI
```

## Source layout

```text
.config/hypr/
  hyprland.lua               # compositor configuration / startup
  hyprland-gui.lua           # GUI-related Hyprland configuration
  quickshell_glass_test.lua  # liquid/classic experimental material behavior
  scripts/                   # power, lid, wallpaper, toggles and WM helpers

.config/quickshell/
  shell.qml                  # main ShellRoot and shared state
  Theme.qml, Glass.qml       # shared visual tokens
  DockConfig.qml             # dock options
  components/                # independent QML pieces
  scripts/                   # Bash/Python service helpers
  ai-selection/              # persistent independent shell
  overview/                  # independent workspace browser
  lock/                      # dedicated lock screen shell
  settings/                  # settings window and transactional editor
  state/                     # persisted user-facing selection values
  assets/                    # icons, emoji data and UI images

.config/wal/templates/       # Pywal output templates
.config/sddm/                # user-tracked login theme source (manual install)
.config/{rofi,kitty,gtk-3.0,waybar,swaync,...}/
```

## Ownership and state

The `ShellRoot` in `.config/quickshell/shell.qml` holds properties such as `batCap`, `vol`, `wifiSsid`, `btStat`, `perfMode`, `onAcPower`, notification state and panel visibility. Child components access shared properties, or receive explicit references (for example, to XavionService).

Main components render via `PanelWindow`, `GlassSurface` and standard QML items. Native Hyprland/Quickshell protocols manage blur regions, global shortcuts and window management.

## Multiple processes are intentional

- The **main shell** is launched through `quickshell` and loads `.config/quickshell/shell.qml`.
- **AI Selection** is launched separately with `qs -p ~/.config/quickshell/ai-selection` and stays resident to avoid click-to-start latency.
- **Overview** is launched separately with `qs -p ~/.config/quickshell/overview`.
- Lock and settings shells have separate entry points. They are not assumed to start on every login.

The repository also contains utility daemons and helpers. Do not blindly kill all `quickshell` processes when trying to reload a single component.

## Data flows

### System state

1. `backend_daemon.sh` subscribes to native event sources and uses a FIFO as its internal fan-in.
2. It emits a delimited snapshot only when the snapshot changes.
3. `shell.qml` starts/reads a `Process` with `SplitParser`, decodes fields and updates reactive properties.
4. QML bindings update the corresponding indicators.

### Notifications

1. `notif_daemon.py` implements a D-Bus notification server.
2. It emits `STATE|{...}` and `POPUP|{...}` messages to the shell's process stream.
3. The shell updates a shared notification model and forwards relevant state to the Dynamic Island.
4. The daemon and shell deliberately separate notification arrival from transient popup visibility.

### Wallpaper

`set_wallpaper.sh` → `awww` background change → Pywal color generation → Hyprland border color application → cache locations consumed by QML and lock screens.

## Known coupling risks

- The main QML file is large and coordinates many unrelated UI operations. Refactoring must preserve process lifetime and IPC targets.
- The current Hyprland startup list also launches `backend_daemon.sh`, although `shell.qml` starts one itself. Review this duplication before introducing new lifetime-management code; the FIFO path is shared and duplicate daemons can conflict. The portable `desktop` installer comments out the redundant Hyprland launch in its installed copy; the source file remains unchanged.
- The Quickshell IPC process names and global shortcut identifiers are part of the public integration surface: changing them requires updating Hyprland bindings.
- The project uses absolute local paths in many QML and script calls; installation replaces the original author's home path in the copied text but does not remove every possible machine-specific assumption.

See [[Backends-and-IPC]] · [[Components]] · [[Development]].
