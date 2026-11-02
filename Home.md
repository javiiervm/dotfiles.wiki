# Dotfiles Wiki

Welcome to the technical documentation for **[javiiervm/dotfiles](https://github.com/javiiervm/dotfiles)** — a personal, macOS-inspired Wayland environment built with **Hyprland, Quickshell, Bash, Python and Qt/QML**.

This project is primarily built and tested on **CachyOS**. It is **not a plug-and-play desktop environment on every machine**. The installer provides a safe route for copying and adapting user-level files, while hardware-specific integrations and plugins may need manual configuration.

## Choose your path

| Goal | Start here |
| --- | --- |
| See the prerequisites and try the UI | [[Getting-Started]] |
| Install configs safely on an Arch/CachyOS system | [[Installation]] |
| Understand the required and optional software | [[Dependencies]] |
| Learn how the compositor, shell and services fit together | [[Architecture]] |
| Find a particular feature and its source file | [[Components]] |
| Follow system events, notifications and IPC | [[Backends-and-IPC]] |
| Change colors, glass or wallpaper behavior | [[Appearance-and-Theming]] |
| Change keybindings, monitors and modules | [[Configuration]] |
| Fix a startup or UI issue | [[Troubleshooting]] |
| Work on the code or contribute | [[Development]] |
| Understand risks, privacy and supported scope | [[Security-and-Limitations]] |

## Core design

- **Hyprland:** compositor, monitor and window rules, shortcuts, blur and session startup.
- **Quickshell:** main desktop UI and several separate feature processes.
- **System bridge:** event-aware Bash/Python services feeding reactive QML state.
- **Visual materials:** centralized palette and Glass tokens, rendered through QML and Hyprland.
- **Wallpaper integration:** awww renders backgrounds, Pywal generates system color data.

## Version / documentation scope

This guide reflects the public repository **default branch as reviewed on 2 November 2026**. Source paths are relative to the repository root, and installed paths normally resolve beneath `~/.config/`.

Features may evolve faster than documentation; inspect the source and open a focused issue when a detail becomes outdated.

## Before you install

Run `./install.sh --dry-run` and read [[Installation]] first. The full desktop changes compositor configuration, not just appearance. The script does not write to GitHub or modify its own source checkout.
