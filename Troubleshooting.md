# Troubleshooting

## First: capture the exact failure

Record the command used, actual error output, distro, `hyprland --version`, Quickshell version, and whether the issue happens before or after login.

```bash
hyprland --version
command -v quickshell qs hyprctl
hyprctl monitors all
```

Avoid pasting secrets, access tokens, raw notification contents or personal system paths from logs into public GitHub issues.

## Hyprland will not start after installation

**Likely causes:** incompatible Hyprland version (needs 0.55+ Lua config), machine-specific paths/rules, absent external tools or an invalid Pywal Lua file.

1. Switch to a TTY from the login screen (often `Ctrl+Alt+F3`).
2. Confirm `~/.config/hypr/hyprland.lua` is present and check its first `dofile(...)` target.
3. Check `~/.cache/wal/colors-hyprland.lua` exists.
4. Review monitor rules, DRM overrides and plugin startup.
5. Restore the previous config from a timestamped installer backup if needed.

Example restore (replace the directory name):

```bash
BACKUP="$HOME/.local/state/dotfiles-installer/backups/REPLACE_WITH_DIRECTORY"
mv ~/.config/hypr ~/.config/hypr.failed-install
mv "$BACKUP/.config/hypr" ~/.config/hypr
```

Only run the second `mv` if the backup entry exists. Do not overwrite a working session blindly.

## Quickshell fails to start

```bash
quickshell
```

Read the terminal errors; QML import errors can indicate a missing Quickshell/Qt module, a missing source file or mismatched feature version. Check `.config/quickshell/shell.qml` imports, `qmldir`, and `components/GlassSurface.qml` relative import paths.

Check whether another instance already exists before launching a duplicate. The main shell, AI Selection and Overview are separate instances with different startup paths.

## No notifications / conflicting notification server

The custom `notif_daemon.py` owns a notification server via D-Bus. If SwayNC, Dunst or another notification service already owns the same well-known bus name, the custom service may not initialize correctly. Run the daemon with logs in a test session and check Python imports:

```bash
python3 -c 'import dbus, gi, PIL; print("notification imports OK")'
```

Do not terminate the existing notification server without planning how notifications should be routed.

## Battery, volume, Wi-Fi or Bluetooth state freezes

The backend receives native events via `pactl`, `nmcli`, system D-Bus, udev and a periodic 30-second fallback. Inspect running backend processes and whether `/tmp/qs_backend_fifo` is being replaced by multiple copies:

```bash
pgrep -af 'backend_daemon.sh|notif_daemon.py'
command -v nmcli bluetoothctl wpctl pactl udevadm
```

A current integration hazard is duplicate backend launch paths in `hyprland.lua` and `shell.qml`. Investigate before changing the FIFO consumer.

## Blur/glass missing

- First test standard Hyprland blur without the plugin.
- Check the actual layer namespace and `BackgroundEffect.blurRegion` configuration.
- The plugin's `liquid-glass-test` target is not necessarily the entire desktop.
- Confirm HyprGlass matches your installed Hyprland ABI/version.
- See [[Appearance-and-Theming]].

## Wallpaper not updating

```bash
command -v awww wal
ls -l ~/.cache/wal/colors-hyprland.lua
cat ~/.cache/qs_wall_path 2>/dev/null
```

Check `~/.config/hypr/scripts/set_wallpaper.sh` and `/tmp/set_wallpaper.log`. If changing wallpapers produces a shell error about `--transition-step`, check the multi-line `awww img` command; a comment between backslash-continued arguments can break shell parsing. This is a known source-level point worth reviewing, not something the installer silently rewrites.

## AI Selection too slow / does not open

The process should be **already resident**, launched with `qs -p ~/.config/quickshell/ai-selection`. It uses a native global shortcut and an IPC fallback. Check that the configured global shortcut matches Hyprland and that screenshot/Wayland permissions are available. Manual IPC can help isolate the shortcut from the UI process.

## Stale installation after `git pull`

The installer **copies** files; it does not create symlinks. The repository checkout and the live `~/.config` tree are intentionally independent. Re-run the installer after reviewing a dry-run and differences.

## File a useful bug report

Include: steps to reproduce, expected/actual behavior, relevant logs (redacted), distro and dependency versions, screenshot if visual, and whether the issue reproduces with classic glass and optional modules disabled.
