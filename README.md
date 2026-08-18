# walltone

Pick a wallpaper and restyle [Kitty](https://sw.kovidgoyal.net/kitty/) from the same image.

It grew out of a pair of personal scripts that used to talk to Plasma over `qdbus`.
Those hooks are gone. This version is compositor-agnostic and works on Hyprland
(DankMaterialShell, swww, or hyprpaper).

## What it does

1. Chooses a random image from a directory (default `~/Pictures/Slideshow`).
2. Optionally sets it as the wallpaper.
3. Runs [matugen](https://github.com/InioX/matugen) and writes a Kitty theme.
4. Reloads existing Kitty windows.

A static fallback palette is included if you do not want the wallpaper colours.

## Install

```bash
git clone https://github.com/VykosMolt/walltone.git
cd walltone
install -Dm755 walltone ~/.local/bin/walltone
install -Dm644 share/palettes/breeze-dark.conf ~/.config/kitty/palettes/breeze-dark.conf
```

Point Kitty at the generated theme:

```text
# ~/.config/kitty/kitty.conf
allow_remote_control yes
include dynamic-theme.conf
```

Needs `matugen` on `PATH`. Wallpaper backends are optional.

## Usage

```bash
walltone next                  # random image + palette
walltone apply ~/Pictures/x.png
walltone static                # fallback palette
walltone toggle                # flip dynamic / static
walltone status
```

Environment:

| Variable | Default |
|---|---|
| `WALLTONE_DIR` | `~/Pictures/Slideshow` |
| `WALLTONE_BACKEND` | first of `dms`, `swww`, `hyprpaper`, else `none` |
| `WALLTONE_THEME_FILE` | `~/.config/kitty/dynamic-theme.conf` |
| `WALLTONE_STATIC` | `share/palettes/breeze-dark.conf` next to the script |

```bash
WALLTONE_BACKEND=none walltone next   # palette only
```

## Timer

```bash
install -Dm644 contrib/walltone.service ~/.config/systemd/user/walltone.service
install -Dm644 contrib/walltone.timer ~/.config/systemd/user/walltone.timer
systemctl --user daemon-reload
systemctl --user enable --now walltone.timer
```

Default interval is 10 minutes.

## License

MIT.
