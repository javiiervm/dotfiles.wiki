# Dependencies

## Compatibility baseline

- **Arch/CachyOS** is the targeted package-management environment.
- **Hyprland 0.55 or newer** is required for the checked-in `hyprland.lua` configuration.
- **Quickshell** and Qt/QML are required to run the custom UI.
- **Wayland** is mandatory for the screen capture, layer-shell and compositor integrations.

The installer offers an **opt-in** `--packages` flag. It uses `pacman` for known, common dependencies, not an AUR helper. Package names and availability may differ outside Arch/CachyOS.

## Packages installed by `--packages`

| Group | Packages | Purpose |
| --- | --- | --- |
| QML and Python | `quickshell`, `python`, `python-dbus`, `python-gobject`, `python-pillow` | Main UI and notification service |
| Hardware/services | `networkmanager`, `bluez`, `bluez-utils`, `power-profiles-daemon`, `pipewire`, `wireplumber`, `libpulse` | Network, Bluetooth, power and audio state |
| Desktop utilities | `wl-clipboard`, `cliphist`, `playerctl`, `brightnessctl`, `grim`, `slurp` | Clipboard, media, brightness and screenshots |
| Theme and helpers | `awww`, `python-pywal`, `cava`, `inotify-tools`, `jq` | Wallpapers, colors, visualizer and helper scripts |
| Desktop profiles only | `hyprland`, `kitty`, `hyprshot`, `xdg-user-dirs`, `nautilus`, `hypridle`, `polkit-gnome` | Compositor and default external apps |

Installed packages **do not guarantee enabled services**. Confirm NetworkManager, bluetoothd and power-profiles-daemon are running as appropriate for your system and power-management setup. Do not enable conflicting power managers without checking your current configuration.

## Extra functionality not automatically provisioned

| Feature | Requirement / limitation |
| --- | --- |
| HyprGlass | Compatible Hyprland plugin; must be installed/enabled separately and version-matched |
| Xavion | External assistant backend and any API credentials; code in this repository is only part of the integration |
| Blip sharing | Blip application and its local state/CLI; may change across Blip releases |
| Recording | `wf-recorder` and/or any additional tools invoked by `screen_record.sh` |
| Night Light | `hyprsunset` compatible with the installed compositor |
| Notifications sound | Existing audio configuration and any sound-file paths used by the daemon |
| Symbols/icons | `CaskaydiaCove Nerd Font Propo` and other configured fonts; install fonts independently from a trusted source |
| External apps | Firefox, VS Code, Warp and personal helper programs are user-dependent |
| Login manager theme | Separate SDDM theme installation with system administration |

## Detect installed tools

```bash
for cmd in hyprland quickshell qs hyprctl nmcli bluetoothctl \
           powerprofilesctl wpctl pactl wl-paste cliphist \
           playerctl brightnessctl awww wal grim slurp \
           cava wf-recorder hyprsunset; do
  command -v "$cmd" >/dev/null || printf 'Missing: %s\n' "$cmd"
done
```

Check Python modules independently:

```bash
python3 - <<'PY'
from importlib.util import find_spec
for module in ('dbus', 'gi', 'PIL'):
    print(f'{module}: {"OK" if find_spec(module) else "MISSING"}')
PY
```

## Version compatibility

Hyprland, Quickshell and HyprGlass evolve quickly. Before reporting an issue, record `hyprland --version`, `quickshell --version` (if supported by your installed build), plugin versions and the git revision of this repository.

See also: [[Installation]] · [[Troubleshooting]]
