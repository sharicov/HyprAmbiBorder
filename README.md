# HyprAmbiBorder

Ambilight-style, animated, **theme-driven window borders for Hyprland**.

HyprAmbiBorder is a small Rust daemon that listens to Hyprland and paints each window's border with
animated gradients: colors pulled from your wallpaper, rain, rainbows, a glow that follows your mouse,
jelly wobble when you move between windows, effects that react to the music you're playing, and ready-made
themes like Matrix, Pac-Man, Nokia Snake and Star Trek. It is a standalone program, not a compositor plugin,
so it keeps working across Hyprland updates.

- **Per-window effects:** the focused window and the others look different; themes can be set per workspace
  or per window (by class or title)
- **Themes as TOML:** 23 included, easy to write, installable from GitHub
- **Wide glow behind windows:** drives Hyprland's native shadow/glow with the same animated colors as the border
- **Mouse glow:** a light on the border follows your cursor, fading out on distant windows
- **Wobble:** a damped-spring ripple runs along the border when the cursor moves between windows
- **Traveling glow:** a highlight hops between windows (reading order, serpentine, clockwise, random, on the beat, or following focus)
- **Music mode:** reacts to audio (cava) and can use the playing track's cover art as its palette (playerctl)
- **Wallpaper-aware:** palettes from swww/awww, hyprpaper or swaybg wallpapers (wallust first, built-in extractor as fallback), cached
- **Smooth colors:** all interpolation in OKLCH with gamut mapping, so there are no muddy mid-tones or abrupt switches
- **Cheap:** event-driven, no polling loops; the frame timer sleeps when nothing is animating
- **Live preview** in the terminal, hot-reloaded config and themes, multi-monitor aware

> **Status: v0.1, early.** It builds, and the Hyprland border calls were verified by hand on 0.57.2 (Lua config).
> Expect rough edges and please open issues.

## Requirements

- Hyprland **0.55+** (Lua config) or an older release with the `setprop` command; the daemon detects which
- Rust toolchain to build (`sudo pacman -S rust`)
- Optional:

| tool | enables |
|---|---|
| `wallust` | wallust palettes (otherwise the built-in extractor is used) |
| `swww` / `awww`, `hyprpaper`, or `swaybg` | wallpaper detection (otherwise a default palette is used) |
| `playerctl` | music detection and album-art palettes |
| `cava` | audio-reactive effects |
| `curl` | theme gallery downloads |
| `rofi`, `wofi`, `fuzzel` or `fzf` | the theme picker script |

## Installation

```bash
git clone https://github.com/sharicov/hyprambiborder
cd hyprambiborder
cargo test                   # optional: unit tests
bash scripts/install.sh      # builds, installs to ~/.local/bin, creates ~/.config/hyprambiborder/
```

In fish, make sure `~/.local/bin` is on your PATH (once):

```fish
fish_add_path ~/.local/bin
```

Manual install, if you prefer:

```bash
cargo build --release
install -Dm755 target/release/hyprambiborder ~/.local/bin/hyprambiborder
```

Check that everything works (run it inside Hyprland, with a window focused; it flashes that window's border for a second):

```bash
hyprambiborder doctor
```

### Autostart

**Lua config (`~/.config/hypr/hyprland.lua`, Hyprland 0.55+):**

```lua
hl.on("hyprland.start", function()
    hl.dispatch(hl.dsp.exec_cmd("hyprambiborder daemon"))
end)

-- Hyprland's own border animations would only add lag on top of the daemon
hl.animation({ leaf = "border", enabled = false })
hl.animation({ leaf = "borderangle", enabled = false })

-- mouse effects feel best when focus follows the cursor
hl.config({ input = { follow_mouse = 1 } })
```
The exact helper names can change between Hyprland versions; `examples/hyprland.lua` has the same snippet plus keybinds.

**hyprlang config (`hyprland.conf`):**

```ini
exec-once = hyprambiborder daemon
animations {
    animation = border, 0
    animation = borderangle, 0
}
input {
    follow_mouse = 1
}
```

**systemd user service** (works with either config):

```bash
systemctl --user enable --now hyprambiborder.service
```

## Quick start

```bash
hyprambiborder preview matrix        # see a theme animate in your terminal first
hyprambiborder theme list
hyprambiborder theme set mouse-light # takes effect immediately
```

The default theme is `wallpaper-flow`: your wallpaper colors flow around a slowly rotating border.

## Usage

### Themes

| command | what it does |
|---|---|
| `hyprambiborder theme list` | list installed themes (`*` marks the active one) |
| `hyprambiborder theme set NAME` | activate a theme globally |
| `hyprambiborder theme set NAME --workspace 2` | activate a theme on one workspace |
| `hyprambiborder theme unset --workspace 2` | make that workspace follow the global theme again |
| `hyprambiborder theme next` / `random` | cycle or shuffle |
| `hyprambiborder theme show NAME` | print a theme's TOML |
| `hyprambiborder theme remove NAME` | delete a user theme |
| `hyprambiborder preview [NAME] [--seconds N]` | animate a theme in the terminal with fake windows, cursor and music |

Included themes:

| theme | look |
|---|---|
| `wallpaper-flow` | several wallpaper colors flowing around the border at once (default) |
| `tv-ambilight` | Philips-Ambilight-style warm yellow, orange, red and green segments |
| `glow-duo` | wide glow behind windows: orange around the focused one, blue around the rest |
| `neon-halo` | flickering neon borders with a matching halo, pink on focus and cyan elsewhere |
| `led-strip` | RGB LED strip: five saturated color segments flowing around |
| `ambient-blue` | car-interior ambient light: a long soft blue glow swelling along the border |
| `wallpaper-flow-mouse` | the same plus a cursor-following glow and wobble |
| `aurora` | northern lights drifting through your wallpaper colors |
| `mouse-light` | a white light on the border follows your cursor |
| `jelly` | rainbow border that wobbles when you cross windows |
| `matrix` | green digital rain falling down the border |
| `macbook-sleep` | clockwise rainbow on the focused window, white-to-grey sleep-LED breathing on the rest |
| `pacman` | blue maze borders with a yellow glow hopping between windows |
| `snake` | Nokia Snake: a bright pixel travels a serpentine path |
| `umbrella` | Umbrella Corporation: white and red scanner |
| `christmas` | twinkling tree lights |
| `traffic-light` | red borders; focus turns a window green through amber |
| `startrek` | LCARS colors with warp streaks |
| `beetlejuice` | sandworm green and purple, glow lurching between windows |
| `fountain` | water jets up the border; the bass makes them taller |
| `knight-rider` | KITT's red scanner |
| `tron` | cyan light cycle, dim orange grid |
| `neon-sign` | flickering pink and cyan neon |

Bind the picker and cycler to keys, for example in `hyprland.lua`:

```lua
hl.bind("SUPER + B", hl.dsp.exec_cmd("hyprambiborder-theme-picker"))
hl.bind("SUPER + SHIFT + B", hl.dsp.exec_cmd("hyprambiborder theme next"))
```

### Theme gallery

Themes are plain TOML data: nothing in a theme is ever executed. Downloads are https-only, limited to 64 KB,
and parsed and validated before anything is saved.

```bash
hyprambiborder gallery list                                   # themes in the configured gallery
hyprambiborder gallery install NAME
hyprambiborder theme install github:USER/REPO/themes/cool.toml
hyprambiborder theme install github:USER/REPO/themes/cool.toml@dev   # a branch
hyprambiborder theme install https://example.com/cool.toml
```

Installed themes land in `~/.config/hyprambiborder/themes/`. A user theme with the same name as a built-in one overrides it.

To publish your own: put `themes/<name>.toml` files in a GitHub repo, run `python3 scripts/build-gallery.py` to generate
`themes/index.json`, and others can use `[gallery] repo = "USER/REPO"` in their config or install by path.

### Other commands

| command | what it does |
|---|---|
| `hyprambiborder doctor` | check Hyprland IPC, border and glow support, cursor position, optional tools, wallpaper (the glow test flashes a glow and reloads your config) |
| `hyprambiborder palette` | print the detected wallpaper palette |
| `hyprambiborder refresh` | re-read the wallpaper (call it from your wallpaper script) |
| `hyprambiborder reset` | remove every border override the daemon set |

Changing wallpapers: swww/awww changes are detected automatically. hyprpaper and swaybg have no change events,
so add `hyprambiborder refresh` after the command that sets your wallpaper.

## Configuration

`~/.config/hyprambiborder/config.toml` (created by the install script; `examples/config.toml` is the full reference).
Edits apply instantly.

```toml
theme = "wallpaper-flow-mouse"     # global default

[workspaces]                       # theme per workspace
"2" = "matrix"
"3" = "pacman"

[[rules]]                          # theme per window; first match wins
class = "kitty"
theme = "matrix"

[[rules]]
class = "firefox"
title_contains = "YouTube"
theme = "fountain"

[render]
fps = 30                # 5..144; 30 looks smooth for gradients
stops = 10              # gradient stops per border (2..10, the Hyprland limit)
angle_offset = 0.0      # calibrate gradient direction (see Troubleshooting)
mouse_smooth = 14.0     # how quickly the glow follows the cursor
dup_first_color = false # workaround if your Hyprland ignores the first gradient color
glow = true             # allow themes to drive Hyprland's shadow/glow

[colors]
saturation_boost = 1.0
brightness_boost = 1.0

[audio]
enabled = true
method = "pulse"        # or "pipewire"

[palette]
wallust = true
allow_run = true        # let the daemon run `wallust run` itself (see Wallpaper colors)
```

Which theme applies to a window, in order: matching `[[rules]]` → workspace theme from `theme set --workspace` →
workspace theme from `config.toml` → global theme from `theme set` → `theme` in `config.toml`.
`theme set` stores its choice in `~/.config/hyprambiborder/state.json`, so it never rewrites your hand-edited config.

## Writing themes

A theme is one TOML file. Minimal example, a MacBook-style sleep LED:

```toml
name = "my-theme"
description = "Rainbow when focused, breathing grey when not"

[active]
effect = "rainbow"
speed = 0.12
dir = "cw"

[inactive]
effect = "breathe"
from = "262626"
to = "e8e8e8"
period = 4.0
```

Mouse glow and wobble can be added to any theme:

```toml
[mouse]
glow = true
glow_color = "f2f7ff"   # omit to use the wallpaper palette color
radius = 500.0

[mouse.wobble]
strength = 1.0
stiffness = 140.0
damping = 6.0
```

Effects: `solid`, `breathe`, `pulse`, `rainbow`, `gradient`, `palette`, `strip`, `rain`, `scanner`, `twinkle`, `wave`, `aurora`, `neon`.
Directions: `right down left up cw ccw bounce random music`. Spotlight routes: `reading serpentine cw ccw up down left right mru random music follow`.
The full reference is in [docs/THEMES.md](docs/THEMES.md), and validation runs with
`python3 scripts/validate_themes.py themes/my-theme.toml`.

## Making the effect more pronounced

Hyprland limits a border gradient to 10 color stops across the window, so a few settings matter a lot:

- **Thicker border:** `general.border_size = 4` (up to 6) makes every effect easier to see. A 1-2 px border makes any effect look like a dot.
- **More color on screen at once:** use the `strip`, `rainbow` or `aurora` effects (themes `led-strip`, `tv-ambilight`, `wallpaper-flow`, `jelly`).
- **Wider, longer effects:** in `rain`, raise `trail`; in `scanner`, raise `width` or `bands`; in `[mouse]`, raise `width` and `radius`.
- **Boost the colors:** in `config.toml`, `saturation_boost = 1.25` and `brightness_boost = 1.1`.
- **Keep `stops = 10`** (the default).

- **A wide glow behind the windows:** themes with a `[glow]` section (`glow-duo`, `tv-ambilight`, `led-strip`,
  `ambient-blue`, `neon-halo`) drive Hyprland's native shadow/glow with the border colors. See below.

## Glow behind the windows

Themes can add a `[glow]` section (see [docs/THEMES.md](docs/THEMES.md)). The daemon then feeds the theme's
colors, gradients included, into Hyprland's own `decoration.shadow` (a soft light behind and around windows) and/or
`decoration.glow` (an inner glow). Try `hyprambiborder theme set glow-duo`.

To make the light come from *behind* a window, give windows some transparency in `hyprland.lua`:

```lua
hl.config({
    decoration = {
        active_opacity = 0.92,
        inactive_opacity = 0.85,
        blur = { enabled = true },
    },
})
```
and keep `ignore_window = false` in the theme's `[glow]` section (the default theme setting for `glow-duo`).

Limits: Hyprland has **one glow color per state for the whole screen**, so all focused windows share one glow and
all unfocused windows share another (per-window glow colors are not possible). The glow follows the theme of the
focused window. Range is at most 100 px. Gradients and the inner glow need Hyprland 0.56+. The glow needs the Lua
backend (Hyprland 0.55+). Turn it off with `glow = false` under `[render]` in `config.toml`. When you leave a glow
theme, or stop the daemon, Hyprland's config is reloaded to restore your own shadow and glow settings.

## Music and wallpaper colors

**Music:** with `playerctl` installed the daemon watches for play/pause and track changes. With `cava` it also feeds
the bass and beats into effects (`dir = "music"`, `route = "music"`, `[music]` sections). `cava` only runs while a
player reports `Playing`. Set `palette = "album"` in a theme's `[music]` section to color the border from the cover art.

**Wallpaper colors:** the daemon reads the current wallpaper from swww/awww, hyprpaper or swaybg and extracts a palette,
cached under `~/.cache/hyprambiborder/`. With wallust, run `bash scripts/setup-wallust.sh` and follow its instructions; the
daemon then reads wallust's palette for the same wallpaper. Note that when that file is missing or stale and
`allow_run = true`, the daemon runs `wallust run` itself, which applies your whole wallust config (terminal colors, templates).
Set `allow_run = false` if you only want wallust to run from your own scripts. Without wallust, a built-in OKLCH extractor is used.

## Troubleshooting

**`hyprambiborder: command not found`**: the binary is in `~/.local/bin` (see Installation) or use `./target/release/hyprambiborder`.

**Run `hyprambiborder doctor` first.** It reports which border backend your Hyprland accepts and whether gradients work.

**Borders don't change:** make sure the daemon is running (`pgrep -a hyprambiborder`, or run `hyprambiborder daemon` in a
terminal and read its messages). Check that `hyprambiborder doctor` shows a working backend.

**Rain falls the wrong way / gradient directions look off:** the direction mapping is assumed (0° = right, 90° = down).
Adjust `render.angle_offset` in `config.toml` (try 90, 180 or 270).

**The first color of gradients is missing:** some Hyprland builds ignore the first gradient color. Set `dup_first_color = true`.

**No glow appears:** run `hyprambiborder doctor` and read the three glow lines. Check `glow = true` in `[render]`, that the theme has a `[glow]` section, and for `inner` or gradient glows that you run Hyprland 0.56+. A glow behind a window is only visible through translucent windows or in the gaps between windows (see Glow behind the windows).

**Colors lag or fade slowly:** disable Hyprland's border animations (see Autostart).

**Preview works but the real border is static:** the theme may be static on purpose (for example `traffic-light` only changes
on focus). Try `hyprambiborder theme set wallpaper-flow`.

**Wallpaper colors look generic:** run `hyprambiborder palette`; if it finds nothing, no supported wallpaper tool is running.
For hyprpaper/swaybg call `hyprambiborder refresh` after setting a wallpaper.

**Remove all effects:** `hyprambiborder reset` (and stop the daemon), or reload your Hyprland config.

## How it works

```
Hyprland events ─┐
file changes     ├─► single-threaded async loop ──► per-window effects ──► one IPC request per frame
(config, themes, │         │                          (layers, spotlight,
 wallpaper)      │         │                           mouse glow, wobble)
playerctl/cava ──┘   frame timer: off / 10 Hz / fps
```

| module | job |
|---|---|
| `ipc.rs` | Hyprland sockets, `j/clients`, `j/monitors`, `j/cursorpos`, border backends (Lua `set_prop`, legacy `setprop`) |
| `theme.rs` | TOML data model, validation, builtin themes |
| `effects.rs` | effect layers to gradient stops |
| `motion.rs` | integrated phase/angle so direction changes never jump; random and music-driven directions |
| `scene.rs` | window ordering and the traveling spotlight |
| `mouse.rs` | cursor glow, spring physics, hover detection |
| `color.rs` | OKLCH math, shortest-arc hue blending, gamut mapping |
| `wallpaper.rs` | wallpaper backends, wallust, built-in extractor, palette cache |
| `audio.rs` | playerctl follower, cava lifecycle, beat detection |
| `gallery.rs` | https-only, size-capped, validated theme downloads |

Performance notes:
- No polling loops. The frame timer is off when every visible theme is static, runs at 10 Hz when only an idle mouse
  theme needs the cursor, and runs at `fps` while something is moving.
- Only windows whose color changed are sent, in one request per frame; Hyprland draws the gradients on the GPU.
- Mouse themes read the cursor position once per tick, because Hyprland has no cursor events.

## Limitations

- Gradients have at most 10 stops, so effects are soft bands rather than crisp pixels. Pixel-crisp effects, sprites, an
  outside halo glow and shaders would need a compositor plugin.
- Border thickness is not animated: changing it makes Hyprland re-layout your windows.
- hyprpaper and swaybg have no change events (use `hyprambiborder refresh`).
- No TUI yet; `preview` is the live preview.

## Development

```bash
cargo test                                # unit tests
python3 scripts/validate_themes.py        # check all themes
python3 scripts/build-gallery.py          # regenerate themes/index.json after adding themes
```

Contributions of themes are welcome: add `themes/<name>.toml`, run the two scripts, and open a pull request (CI runs both).

## License

MIT
