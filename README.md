# mullvad-waybar-relay

Lightweight Mullvad VPN integration for Wayland setups:
- a Waybar module with live VPN status
- a relay picker for `wofi`, `rofi`, `dmenu`, `fuzzel`, and similar launchers
- a simple connect/disconnect toggle

This avoids running the Mullvad GUI (Electron) just for tray/status usage.

## Features

- Waybar status icon with tooltip from `mullvad status -v`
- Live updates via `mullvad status listen`
- Relay picker to choose country/city relay quickly
- Toggle script for keybinds

## Requirements

- `mullvad` CLI
- `waybar`
- one launcher with dmenu mode (`wofi`, `rofi`, `dmenu`, `fuzzel`, etc.)
- `jq`
- `notify-send` (from `libnotify`)

## Files

- `scripts/mullvad-waybar`: Waybar JSON output with live updates
- `scripts/mullvad-toggle`: connect/disconnect toggle
- `scripts/mullvad-relay`: relay picker and connect flow
- `examples/waybar-module.jsonc`: ready module snippet
- `examples/niri-config-snippet.kdl`: optional Niri keybind snippet

## Install

```bash
mkdir -p ~/.local/bin
cp scripts/mullvad-* ~/.local/bin/
chmod +x ~/.local/bin/mullvad-*
```

## Launcher-agnostic relay picker

`scripts/mullvad-relay` is not tied to `wofi`. It sends relay entries to stdin and expects one selected line back on stdout, so any dmenu-style launcher works.

Default selection line in the script:

```bash
selected=$(echo "$list" | wofi -S dmenu -i -p "Mullvad Relay")
```

Replace only that command for your launcher of choice.

Quick flag reference:

| Launcher | Dmenu mode flag | Case-insensitive flag | Prompt flag | Example prompt value |
| --- | --- | --- | --- | --- |
| `wofi` | `-S dmenu` | `-i` | `-p` | `"Mullvad Relay"` |
| `rofi` | `-dmenu` | `-i` | `-p` | `"Mullvad Relay"` |
| `dmenu` | (default) | `-i` | `-p` | `"Mullvad Relay"` |
| `fuzzel` | `--dmenu` | (default behavior) | `--prompt` | `"Mullvad Relay> "` |
| `bemenu` | (default) | `-i` | `-p` | `"Mullvad Relay"` |

Examples:

```bash
# rofi
selected=$(printf '%s\n' "$list" | rofi -dmenu -i -p "Mullvad Relay")

# dmenu
selected=$(printf '%s\n' "$list" | dmenu -i -p "Mullvad Relay")

# fuzzel
selected=$(printf '%s\n' "$list" | fuzzel --dmenu --prompt "Mullvad Relay> ")

# bemenu
selected=$(printf '%s\n' "$list" | bemenu -i -p "Mullvad Relay")
```

If you want separate launcher-specific scripts:

```bash
cp ~/.local/bin/mullvad-relay ~/.local/bin/mullvad-relay-rofi
sed -i 's|wofi -S dmenu -i -p "Mullvad Relay"|rofi -dmenu -i -p "Mullvad Relay"|' ~/.local/bin/mullvad-relay-rofi
chmod +x ~/.local/bin/mullvad-relay-rofi
```

## Waybar example

```jsonc
"custom/mullvad": {
  "exec": "~/.local/bin/mullvad-waybar",
  "return-type": "json",
  "interval": 0,
  "on-click": "~/.local/bin/mullvad-toggle",
  "on-click-right": "~/.local/bin/mullvad-relay"
}
```

Example style:

```css
#custom-mullvad.connected { color: #a6e3a1; }
#custom-mullvad.disconnected { color: #f38ba8; }
```

## Niri keybind example

```kdl
binds {
    Mod+M { spawn "sh" "-lc" "~/.local/bin/mullvad-relay"; }
}
```

## Notes

- Community script set, not an official Mullvad project
- Script behavior depends on Mullvad CLI output format
- Contributions and fixes welcome
