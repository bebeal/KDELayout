# layouts

Window layout presets for KDE Wayland.

## Dependencies

```bash
pacman -S kdotool
```

## Usage

```bash
./layout <preset_name>
./layout dev
```

## Create a preset

Add a file to `presets/`:

```
# cmd | window_class | position
ghostty -e btop | com.mitchellh.ghostty | left
brave --new-window | brave-browser | 50% 0% 50% 40%
ghostty | com.mitchellh.ghostty | 50% 40% 50% 60%
```

Format: `command | window_class | position`

Find window class: `kdotool search "" | while read w; do kdotool getwindowclassname "$w"; done`

### Positions

Keywords: `left`, `right`, `top`, `bottom`, `top-left`, `top-right`, `bottom-left`, `bottom-right`, `full`

Percentages: `x% y% w% h%` (e.g., `50% 0% 50% 40%`)

Raw pixels: `1920 0 1920 1080`

## Shortcuts

System Settings → Shortcuts → Custom Shortcuts:
- Trigger: `Meta+Numpad1`
- Action: `/home/bebeal/Programs/layouts/layout dev`
