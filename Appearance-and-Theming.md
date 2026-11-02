# Appearance and Theming

## Three layers of visual styling

1. **Palette and typography** — `.config/quickshell/Theme.qml`: neutral surfaces, foregrounds, accent colors and font families.
2. **QML material** — `.config/quickshell/Glass.qml` and `components/GlassSurface.qml`: tint, opacity, border, highlight, shadow tokens and radii.
3. **Compositor effects** — Hyprland blur regions, layer rules and optional HyprGlass integration. These operate on the pixels behind the panels.

These responsibilities overlap visually but are not interchangeable: changing a QML color does not automatically change compositor backdrop saturation or blur.

## Central QML material

`Glass.qml` is a QML singleton. Its defaults at the reviewed revision include a dark tint, approximately **0.38 base opacity**, configurable border/highlight tokens, and small/normal/large corner radii. `Theme.bgGlass` refers to `Glass.background`.

`GlassSurface.qml` consumes these values and computes an `effectiveGlassOpacity` to preserve the relative appearance of surfaces that already override their local opacity.

Example use in a QML component:

```qml
import ".."

GlassSurface {
    glassRadius: Glass.radius
    glassTint: Glass.tint
    showBorder: true
    showHighlight: true
}
```

Adjust locally only if that component needs a deliberate exception; avoid hard-coded off-palette colors without a clear reason.

## Classic blur vs HyprGlass

The repository contains `.config/hypr/quickshell_glass_test.lua`, which reads the persisted `~/.config/quickshell/state/glass-mode` value:

| Value | Behavior |
| --- | --- |
| `liquid` | Enables the configured HyprGlass layer path when the compatible plugin is present |
| `classic` | Uses standard Hyprland layer blur rules for the configured test namespace |

The rule shown in the current file targets **`liquid-glass-test`**. It is not proof that every surface in the desktop is using the plugin. Inspect actual `BackgroundEffect.blurRegion` consumers in `shell.qml` and the namespace-specific layer rules before changing either mode.

HyprGlass is optional, version-sensitive and not installed by `install.sh`. If a plugin or shader is unavailable, some materials may fall back visually or render differently.

## Wallpaper color flow

```text
WallpaperCarousel / Launcher
    ↓
hypr/scripts/set_wallpaper.sh
    ↓
awww image transition
    ↓
Pywal palette generation
    ↓
~/.cache/wal/colors-hyprland.lua
    ↓
Hyprland window border colors
```

The same wallpaper script writes cache paths used by Quickshell and lock-screen assets. `provider.sh --wallpaper` can cache extracted image colors for the launcher. The UI's base `Theme.qml` palette remains distinct from wallpaper-derived colors.

If colors fail to update, verify the wallpaper exists, `awww-daemon` and `wal` are available, and the generated Lua palette file is valid.

## Battery and GPU cost

Blur and shadow are not free, especially on battery and high-resolution screens. HyprGlass' live resampling and animated backdrop effects can increase GPU activity. Test with and without glass effects under matching conditions and note your compositor/plugin versions. For mobile hardware, the fallback classic blur mode is a reasonable starting point.

## Fonts

`Theme.qml` currently references **Adwaita Sans** and **CaskaydiaCove Nerd Font Propo**. Install these fonts via your distro or another trusted provider if glyphs show as empty boxes. Fonts are not bundled with this draft installer.

See [[Configuration]] · [[Troubleshooting]].
