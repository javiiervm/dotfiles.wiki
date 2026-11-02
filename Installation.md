# Installation

## Installation philosophy

The installer is a **safe copy-and-adapt tool**, not a distro image or a complete system bootstrapper. It does not use symlinks, overwrite files without backups, require root for user-level configuration, reboot, modify SDDM system files or install external plugins/AUR packages.

> **Important:** Backups do not protect unsaved changes made in a running application. Stop or finish editing settings before installation. A live Hyprland session may automatically reload configuration files when they change; for a new machine, install from a TTY or review the desktop profile before activating it.

## Standard workflow

```bash
git clone https://github.com/javiiervm/dotfiles.git
cd dotfiles
bash install.sh --dry-run
bash install.sh --profile shell
```

Available profiles:

| Profile | User-level content | Risk |
| --- | --- | --- |
| `shell` (default) | `.config/quickshell` | Low to medium; might replace an existing shell config |
| `desktop` | Shell + `hypr`, `wal`, `kitty`, `rofi`, `fastfetch`, `starship.toml` | **High**; replaces compositor configuration |
| `all` | Desktop + GTK3, SwayNC, SwayOSD, Waybar and `.zshrc` | **High**; also replaces your terminal shell startup file |

All destinations are under the current user's home. The repository's `.config/sddm/` is deliberately excluded, because copying it into `~/.config` does not install a system-wide login theme.

## CLI options

```bash
bash install.sh --help
bash install.sh --profile desktop --dry-run
bash install.sh --profile desktop --packages
bash install.sh --profile all --yes
bash install.sh --profile desktop --keep-hardware
```

- `--packages`: inspect installed pacman packages and install missing packages from configured repositories using `sudo pacman -S --needed`. This is opt-in and occurs before config installation. No AUR helper is invoked.
- `--dry-run`: inspect intended operations without writing to disk or installing anything.
- `--yes` / `-y`: skip confirmation; use carefully in scripts.
- `--keep-hardware`: preserve exact configured outputs and `/dev/dri/card*` ordering. Intended only for matching hardware.

## Portability adjustments

For copied text files, installation substitutes `/home/javier` with the installing user's actual `$HOME`. It does not rewrite the source checkout, installed binaries or third-party source repositories.

For the `desktop` and `all` profiles, unless `--keep-hardware` is passed, the installed `hyprland.lua` will have the author's `eDP-1`, `HDMI-A-1` and graphics-card ordering rules commented out, plus a fallback:

```lua
hl.monitor({ output = "", mode = "preferred", position = "auto", scale = 1 })
```

In portable mode the installer also comments out the duplicate `backend_daemon.sh` startup in the copied Hyprland config, because `shell.qml` already owns that process. This rule is compatible with Hyprland's Lua configuration, but it does not automatically port other assumptions such as lid-event handling, optional tools, device paths or personalized shortcuts.

If no Pywal Lua cache exists, the installer creates a small default cache file so `dofile(...)` can work on first start. Choose a wallpaper later to regenerate the palette.

## Backups and repeat runs

Existing destinations are **moved** into a timestamped directory rather than deleted:

```text
~/.local/state/dotfiles-installer/backups/YYYYMMDD-HHMMSS-PID/
  .config/quickshell/
  .config/hypr/
  .zshrc
```

Only replaced targets appear in a given backup. Files that already match the staged output are skipped. If a configuration copy fails, the installer attempts to roll back the destinations it touched during that run. Package installation is a separate system transaction and cannot be rolled back by this script.

**Manual restore** (example):

```bash
# Stop affected applications first. Substitute the real timestamped backup.
BACKUP="$HOME/.local/state/dotfiles-installer/backups/REPLACE_WITH_DIRECTORY"
# Move the newly installed copy out of the way; do not just rm it.
mv "$HOME/.config/quickshell" "$HOME/.config/quickshell.post-install"
mv "$BACKUP/.config/quickshell" "$HOME/.config/quickshell"
```

If the backup entry does not exist, that file/dir did not exist before the installation. Do not blindly delete anything. For further recovery, see [[Troubleshooting]].

## External services and system files

The installer does **not** run `systemctl enable`, update the system's SDDM theme, install HyprGlass, select GPU drivers, modify polkit, set login shell or change the display manager. Those actions must be performed separately and verified for your machine.

## First-run validation

```bash
command -v quickshell
command -v hyprctl
python3 -c 'import dbus, gi, PIL; print("Python notification dependencies OK")'
test -f ~/.cache/wal/colors-hyprland.lua && echo 'Pywal Lua data found'
```

Before entering a new Hyprland session, review monitor and GPU settings. Use a TTY (`Ctrl+Alt+F3` on many systems) to recover if the graphical session cannot start.

Next: [[Dependencies]] · [[Troubleshooting]]
