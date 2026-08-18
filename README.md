# walltone

I spent way too much time on this, so even though I no longer use Plasma: here it is.

A slideshow picks a wallpaper. Kitty's colours come from **that same file**, not from "whatever happens to be on disk" and not from a theme you clicked in a settings panel. One image, two jobs.

## Why this exists

There was no other way.

Plasma (and later Hyprland / DMS) will happily rotate a folder of pictures. Kitty will happily load a colour scheme. Nobody wires the two together. Matugen can extract a palette from an image, but nothing in the desktop calls it when the wallpaper actually changes. If you want the terminal to match the slide that just came up, you write a script. That is the whole product.

The first version talked to Plasma over `qdbus` and had names like `plasma-noctalia-next`. Plasma is gone from this machine. The idea is not. This is the same pipeline with the KDE duct tape pulled out.

## The deal

```
folder of pictures
        │
        ▼
  walltone next          ← the slideshow
        │
        ├─ set that image as the wallpaper
        └─ matugen that exact file → Kitty theme → reload windows
```

If the palette and the wallpaper ever disagree, the script is wrong. They are not two features. They are one step.

`walltone static` is the coward's hatch: a fixed dark palette when you do not want the room redecorated every ten minutes.

## Install

Needs [matugen](https://github.com/InioX/matugen) on `PATH`. A wallpaper backend is optional (`dms`, `swww`, or `hyprpaper`). Without one it still writes the Kitty theme.

```bash
git clone https://github.com/VykosMolt/walltone.git
cd walltone
install -Dm755 walltone ~/.local/bin/walltone
install -Dm644 share/palettes/breeze-dark.conf ~/.config/kitty/palettes/breeze-dark.conf
```

Kitty has to include the generated file:

```text
# ~/.config/kitty/kitty.conf
allow_remote_control yes
include dynamic-theme.conf
```

## Usage

```bash
walltone next                     # new slide + palette from that slide
walltone apply ~/Pictures/x.png   # this file, both jobs
walltone static                   # stop matching the wallpaper
walltone toggle                   # dynamic ↔ static
walltone status
```

| Variable | Default |
|---|---|
| `WALLTONE_DIR` | `~/Pictures/Slideshow` |
| `WALLTONE_BACKEND` | first of `dms`, `swww`, `hyprpaper`, else `none` |
| `WALLTONE_THEME_FILE` | `~/.config/kitty/dynamic-theme.conf` |
| `WALLTONE_STATIC` | `share/palettes/breeze-dark.conf` next to the script |

```bash
WALLTONE_BACKEND=none walltone next   # palette only, if something else owns the wallpaper
```

`none` is for people who already have a slideshow and only needed the missing half. If you use that, pass the wallpaper that slideshow just set (`walltone apply "$file"`) or the colours will not match.

## Timer

This is the slideshow. Same command, on a clock.

```bash
install -Dm644 contrib/walltone.service ~/.config/systemd/user/walltone.service
install -Dm644 contrib/walltone.timer ~/.config/systemd/user/walltone.timer
systemctl --user daemon-reload
systemctl --user enable --now walltone.timer
```

Default: first run 30s after login, then every 10 minutes. Each tick picks a new image and restyles Kitty from it.

## License

MIT. Take it. I already paid in evenings.
