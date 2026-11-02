# Getting Started

## 1. Supported environment

A running **Wayland session using Hyprland** is the intended target. The repository uses `hyprland.lua`, which requires **Hyprland 0.55+**. Quickshell is the QML application framework powering the main UI.

This is developed against an Arch-family environment (especially CachyOS). Other distributions are manual-porting targets, not verified installer targets.

## 2. Inspect before making changes

```bash
git clone https://github.com/javiiervm/dotfiles.git
cd dotfiles
bash install.sh --help
bash install.sh --dry-run
```

The `shell` profile installs only `~/.config/quickshell/`. It is the best starting point if you already have a working Hyprland configuration.

## 3. Start with the least invasive profile

```bash
bash install.sh --profile shell
```

The installer copies configs and preserves any existing configuration as a timestamped backup. It rewrites hard-coded `/home/javier` strings in the *installed copy*, not in the cloned repository.

After installing all required packages (see [[Dependencies]]), launch the main shell **from within your working Hyprland session**:

```bash
quickshell
```

If a previous Quickshell instance is already running, stop or reload it carefully before starting another. Avoid the repository's broad `kill.sh` until you understand its effects.

## 4. Full desktop integration

```bash
bash install.sh --profile desktop --dry-run
bash install.sh --profile desktop --packages
```

The `desktop` profile additionally installs Hyprland, wallpaper/theme helpers, Kitty, Rofi, Fastfetch and Starship. It changes the copied Hyprland config to use a generic monitor fallback and disables the author's hard-coded DRM device ordering. Even with this normalization, carefully inspect the other laptop-specific logic before you next log in.

The optional `--keep-hardware` flag skips those normalizations for cloning the author's exact environment. **Do not use it on different hardware.**

## 5. First-login checklist

- [ ] Confirm `hyprland --version` is 0.55 or newer.
- [ ] Run `hyprctl monitors all` and verify that displays are configured appropriately.
- [ ] Confirm required executables and Python modules are present.
- [ ] Review `~/.config/hypr/hyprland.lua` for application paths, autostart and GPU rules.
- [ ] Confirm `~/.cache/wal/colors-hyprland.lua` exists for the Lua theme import.
- [ ] Check the notification D-Bus service is not already owned by another daemon.
- [ ] Test `quickshell` manually before relying on automatic startup.
- [ ] Keep a working TTY and existing desktop session available for rollback.

Next: [[Installation]] · [[Troubleshooting]]
