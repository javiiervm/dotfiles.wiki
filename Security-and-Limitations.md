# Security and Limitations

## Design boundaries

This repository contains **executable startup configuration**: launching apps, executing shell commands and reading local state. It should be reviewed with the same care as any other program before running it.

The automated installer does **not** require root, except the optional explicit `--packages` path, which invokes `sudo pacman`. It never installs external plugins or AUR code and never modifies system-wide SDDM/boot files.

## Path rewriting

The installer replaces literal `/home/javier` paths in copied UTF-8 text files, leaving the Git checkout unchanged. This does **not** make every personal feature portable. Some paths refer to missing applications, optional helper tools or specific directories that must be configured manually.

Do not rely on an installer to guess GPU device ordering, advanced display scaling or user credentials.

## Data and privacy

- Notification events may contain private message content, titles and application metadata.
- App-usage tracking records application activity locally.
- Clipboard history may contain secrets accidentally copied from other apps.
- Xavion and Blip integrations may interact with external software and sensitive local state.
- Cached files under `/tmp` are not substitutes for secure credential storage.

Do not publish logs or screenshots showing secrets. Do not commit real notification content, tokens, machine-specific keys or other personal data. The installer does not collect or upload telemetry.

## Dependency trust

`--packages` invokes your distro's package manager, but package installation changes the OS and is not reverted by the config backup feature. HyprGlass and other out-of-tree plugins are not installed automatically: use upstream compatibility guidance. Review any external installation commands before executing them.

## Known current limitations

- Closely coupled QML components and a large main `shell.qml` make sweeping refactors risky.
- The desktop includes deliberate author-specific hardware and display assumptions.
- The currently checked-in Hyprland config and main shell both start the system backend, potentially conflicting through a shared FIFO.
- Some optional app and tool integrations are not installed by the script.
- No automated GUI integration test runs on actual CachyOS/Hyprland hardware as part of this package.
- The SDDM theme cannot be safely deployed as a user-only config copy.

## Licensing

No blanket open-source license has been added to this draft. Review third-party provenance and licensing first; include attribution and a clear license policy in the final repository before inviting broad redistribution.

## Lock screen authentication

The custom Quickshell lock screen authenticates the current user through the native Quickshell PAM API (`Quickshell.Services.Pam`).

It uses the system's `login` PAM service and only unlocks the session after successful authentication.

Passwords are not passed as shell arguments or written to temporary files.

- Hyprlock is optional and can be retained as a fallback.
- The system PAM configuration is not modified by the installer.
- Authentication has been tested on CachyOS with Quickshell 0.3.2.
- Compatibility with other PAM configurations must be validated before relying on the lock screen on a different distribution.
