# FAQ

## Does `install.sh` replace my existing dotfiles?

Yes, for the targets in the selected profile, but it first moves existing files/directories to a timestamped backup. Check `--dry-run` before running the installer. No automatic merge is attempted.

## Do I have to replace my Hyprland config?

No. Use the default `shell` profile to install just Quickshell. The integrated `desktop` and `all` profiles do replace the user Hyprland configuration.

## Does it work on other Linux distributions?

The configuration may be ported manually. Automatic package installation requires `pacman`, so it targets Arch/CachyOS.

## Will it break on a different screen or GPU?

The installer normalizes the two author-specific monitor rules and hard-coded DRM ordering **in copied files** by default for `desktop`/`all`. Other machine-specific assumptions remain; review them before starting the new session.

## Does a complete desktop installation include HyprGlass?

No. HyprGlass is an optional, version-sensitive external plugin and must be installed and configured deliberately.

## Are SDDM login screens installed?

No. The SDDM theme is present as source in `.config/sddm/`, but system installation requires privileged changes that the script intentionally does not perform.

## Does it enable Bluetooth, Wi-Fi or other services?

No. The package option can install associated tools, but systemd service setup remains your responsibility.

## Can I update the live desktop with `git pull`?

Not directly. The installer copies files rather than symlinking them. Pull the checkout changes, inspect differences, and rerun the installer.

## Why isn't the Wiki tab automatically updated by the `wiki/` folder?

GitHub Wiki content is stored in a **separate Git repository** ending with `.wiki.git`. See [[Publishing-the-Wiki]].

## Can I use the code in another project?

Review applicable licenses first. This draft does not establish a top-level license or change the licenses of third-party modules.
