# Development and Contribution Guide

## Project structure and languages

- **Lua** in `.config/hypr/` for Hyprland 0.55+ configuration.
- **QML/JavaScript** in `.config/quickshell/` for UI, process wiring, system state and animations.
- **Bash** in `scripts/` for session helpers, dependency bridges and external commands.
- **Python** for notification service, app usage, Blip integration, settings management and related helpers.

## Recommended workflow

1. Create a branch for the feature/fix.
2. Identify the true entry point and all consumers; trace IPC names and state dependencies.
3. Make changes in the smallest set of files possible.
4. Run static checks and an installer dry-run.
5. Test the component in a separate session or disposable user account when changing compositor startup.
6. Include screenshots and a test plan in the PR/issue description.

Do not commit private state, cached notifications, API keys, local credentials or user-specific contents. Use explicit environment files excluded by `.gitignore` for secrets.

## Shell and Python checks

```bash
bash -n install.sh
find .config -type f -name '*.sh' -print0 | xargs -0 -r -n1 bash -n
python3 -m compileall -q .config/quickshell/scripts
bash install.sh --dry-run
```

`compileall` creates `__pycache__` files; keep them out of version control. `shellcheck` is recommended if available (some existing scripts may already have warnings).

## QML and runtime validation

- Start the target Quickshell configuration with visible terminal output.
- Use dedicated Quickshell instances for AI Selection and Overview; do not conflate their process lifetimes.
- Check QML parser errors and target imports before changing the compositor config.
- Test keyboard and pointer interactions, focus, hover and multi-monitor behavior.
- Measure any blur or persistent timer changes for CPU/GPU/battery impact.

## Protocol and compatibility contracts

- `backend_daemon.sh` output fields must match `shell.qml` indexes.
- `notif_daemon.py` JSON event schema must match its QML parser.
- `provider.sh` delimited output must match Launcher parsing.
- IPC targets (`alttab`, `aiselection`, `overview`) and global shortcut names must match Hyprland.
- `Theme` and `Glass` token changes can affect many components at once.
- Third-party plugins may require precise Hyprland version matching.

## Installer changes

Any changes to `install.sh` should preserve:

- Dry-run with zero writes.
- Source checkout immutability.
- Backup of existing files and rollback of failed copy phases.
- Clear profile boundaries and confirmation for changed files.
- No hidden system modifications or blind AUR commands.
- Repeated runs handling unchanged files without destroying local data.

Test with a throwaway `$HOME` and a minimal synthetic source fixture before release. Avoid testing full Hyprland configuration changes directly in your primary login session.

## Contribution notes

There is no verified repository-wide license declaration in this draft. The project owner should choose an appropriate license **after** reviewing the provenance and licensing of borrowed code, including the embedded overview module. Until then, do not infer blanket permission to redistribute third-party components under a different license.

See [[Security-and-Limitations]] · [[Architecture]].
