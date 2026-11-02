# Configuration

## Main customization entry points

| Area | File | Typical change |
| --- | --- | --- |
| Compositor | `.config/hypr/hyprland.lua` | monitors, graphics preferences, startup, keys and animation |
| UI layout | `.config/quickshell/shell.qml` | panel placement and shared state |
| Palette | `.config/quickshell/Theme.qml` | colors and fonts |
| Material | `.config/quickshell/Glass.qml` | glass tint, opacity, borders and radii |
| Dock | `.config/quickshell/DockConfig.qml` | dock-specific properties |
| Visual rules | `.config/hypr/quickshell_glass_test.lua` | selected classic/Liquid Glass paths |
| Independent overview | `.config/quickshell/overview/common/Config.qml` | default overview settings |
| Xavion options | `.config/quickshell/state/xavion-*` | persisted UI preferences |
| Settings backend | `.config/quickshell/settings/settings_backend.py` | explicit supported setting edits |

## Hyprland Lua and session startup

The repository uses the Lua configuration introduced by Hyprland 0.55. Earlier `hyprland.conf` examples from other projects may not apply. You can check the loaded compositor configuration with `hyprctl` and consult the [upstream Hyprland wiki](https://wiki.hypr.land/Configuring/Start/).

The upstream file is customized for the author's laptop, using `eDP-1`, `HDMI-A-1` and a `/dev/dri/card*` order. The installer substitutes a general display rule and comments out these particular hardware hints by default for `desktop` and `all`, but other options still need review.

### Monitor configuration

```lua
hl.monitor({ output = "", mode = "preferred", position = "auto", scale = 1 })
```

This wildcard fallback lets connected displays select their preferred resolution. Configure specific scaling/output positions later based on `hyprctl monitors all`. Check lid-close scripts before copying laptop behavior to a desktop PC.

### Useful shortcuts

| Shortcut | Repository action |
| --- | --- |
| `Super + Space` | Quickshell launcher |
| `Super + X` | Xavion |
| `Super + W` | Wallpaper carousel |
| `Super + T` | Terminal helper |
| `Super + E` | File manager |
| `Super + R` | Quickshell reload helper (currently broad process replacement) |
| `Super + L` | `loginctl lock-session` |
| `Alt + Tab` | Custom task switcher |
| Three-finger swipe up | Workspace overview |

Behavior depends on the active Hyprland config and installed external tools.

## Multi-monitor UI placement

The main `shell.qml` chooses `eDP-1` first and `HDMI-A-1` second, then falls back to the first available Wayland screen for singleton UI. This has a laptop/clamshell design origin. For a desktop with differently named outputs, review the `primaryUiScreen` logic rather than assuming the chosen primary display is correct.

## Python settings editor

`settings/settings_backend.py` implements a transactional editor for an allowlist of settings and checks revisions to detect conflicting edits. Treat it as the source of truth for which live-edit operations the Settings UI actually supports. Editing unrelated text through this backend is deliberately unsupported.

## Updating the repository safely

`install.sh` performs copies, not symlinks. A future `git pull` updates the checkout, **not** the already installed files. Re-run `./install.sh --dry-run` and then the selected profile to deploy those changes, keeping backups. The script may replace local edits to the installed files, so review differences first:

```bash
diff -ru ~/.config/quickshell .config/quickshell || true
```

On an active Quickshell session, reload only the relevant module. Avoid a broad `killall -9` unless you explicitly intend to terminate every Quickshell instance.
