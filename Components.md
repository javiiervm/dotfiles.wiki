# Components

This page maps user-facing features to their implementation. All paths are relative to `.config/quickshell/` unless otherwise stated.

## Main shell and desktop widgets

| Feature | Primary source | Notes |
| --- | --- | --- |
| Main entry point | `shell.qml` | `ShellRoot`, state bindings, process management and panel instances |
| Dynamic Island | `components/DynamicIsland.qml` | Media, notifications, timers, activity and contextual events |
| Notification card | `components/IslandNotification.qml` | Island-integrated notification UI |
| Launcher | `components/Launcher.qml` | Application search, command handling, clipboard and entry to Xavion |
| Control Center | `components/ControlCenter.qml` | System controls, connectivity, calendar and status |
| Dock | `components/DockItem.qml`, `DockConfig.qml`, `shell.qml` | Item rendering, dock settings and edge trigger |
| Alt+Tab | `components/AltTabOverlay.qml`, `scripts/alttab_fetch.sh` | Window switcher fed by Hyprland data |
| Workspaces | `components/Workspaces.qml` | Workspace indicator |
| Wallpaper chooser | `components/WallpaperCarousel.qml` | Related to `scripts/provider.sh` and `hypr/scripts/set_wallpaper.sh` |
| App tray | `components/AppTray.qml` | System tray integration |
| Battery / audio / network | `components/Battery.qml`, `Audio.qml`, `Network.qml` | Status indicators |
| Emoji picker | `components/EmojiPicker.qml`, `EmojiService.qml` | Includes emoji dataset under `assets/emoji/` |
| Settings panel | `components/SettingsPanel.qml` | Uses QML and Python settings editing |
| Xavion | `components/XavionPanel.qml`, `XavionEmbedded.qml`, `XavionService.qml` | One shared service coordinating the UI and backend |
| Glass material | `Glass.qml`, `components/GlassSurface.qml` | Shared tint, opacity, border and radius behavior |

## Independent QML modules

### AI Selection

- `ai-selection/shell.qml`: persistent controller with global shortcut and IPC (`aiselection.open` / `aiselection.close`).
- `ai-selection/AISelectionOverlay.qml`: per-monitor capture, region selection and action UI.
- Started from the Hyprland config using `qs -p ~/.config/quickshell/ai-selection`.

### Workspace Overview

- `overview/shell.qml`: lightweight entry point.
- `overview/modules/overview/`: window, grid and preview components.
- `overview/services/HyprlandData.qml`: compositor data.
- `overview/common/`: appearance, config and shared helpers.
- `overview/README.md`: upstream/component-specific documentation. Note some examples there use the older `qs -c overview`; this repository starts the module using `qs -p` instead.

### Lock and settings

- `lock/shell.qml`: Quickshell lock-screen implementation with modules in `lock/modules/`.
- `settings/shell.qml`: standalone settings UI.
- `settings/settings_backend.py`: bounded, one-shot config-editor backend with revision checks.
- `.config/sddm/themes/quickshell-lock/`: **separate** SDDM login screen source, not equivalent to the session lock UI.

## How to find the right edit

- **Style only:** check `Theme.qml`, `Glass.qml` and the relevant `GlassSurface` consumer.
- **Panel size/position:** look for `PanelWindow` in the feature and in the main shell.
- **Shortcut not working:** check matching `GlobalShortcut` / `IpcHandler` and the Hyprland `hl.bind` line.
- **System state wrong:** follow `backend_daemon.sh` → `SplitParser` → QML property → component.
- **Notification behavior wrong:** follow `notif_daemon.py` → `notifProc` parser → Dynamic Island.
- **Wallpaper colors wrong:** follow wallpaper script → Pywal cache → material or Hyprland border rule.

See [[Architecture]] and [[Backends-and-IPC]].
