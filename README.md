# Horde Night

The Horde theme after dark: the same brown-black felt and banners, deepened — an
almost-black `#060302` background, a saturated ember accent instead of blood
red, and warmer text. Ships with a night grade of the animated Orgrimmar gate
and of every still in the day set, so a still and the animation always read as
the same time of day.

Pairs with [Horde](../omarchy-horde-theme) for a desktop that follows the clock.

## Palette

| | Horde Night |
|---|---|
| Accent | `#e9701f` ember |
| Background | `#060302` |
| Text | `#f6e7d0` (16.9:1 on the background) |
| Active border | `#c25f28` → `#c08c46` at 80% |
| Icons | deep blood red `#a83224` → `#7c2317`, bronze marks, off-white paper |

## Backgrounds

Seven stills plus the animation, all in `backgrounds/`:

| file | scene |
|---|---|
| `1-orgrimmar-burning.mp4` | the animated gate, dimmed and redder (default) |
| `2-horde-sigil.jpg` | the Horde sigil on dark boards |
| `3-orc-warband.jpg` | an orc warband |
| `4-nightwood.jpg` | a moonlit Horde banner in a forest |
| `5-ironwood-sigil.jpg` | the sigil carved in ironwood |
| `6-orgrimmar-dusk.jpg` | Orgrimmar's main street at dusk |
| `7-horde-banner.jpg` | a Horde banner on blue canvas |
| `8-smoke-sigil.jpg` | the sigil burned into smoke |

The stills stop at 0.82 on the top end with saturation at 1.08, against the
video's 0.80, and carry the video's vignette and grain.

## Install

```bash
omarchy theme install https://github.com/porked/omarchy-horde-night-theme.git
omarchy theme set horde-night
```

Or copy this folder into `~/.config/omarchy/themes/` and run `omarchy theme set "Horde Night"`.

## Optional: palette follows the time of day

The installer lives in the Horde theme's `extras/`; run it once from there:

```bash
bash ~/.config/omarchy/themes/horde/extras/install-timeofday.sh
```

Horde by day, Horde Night after 19:00. Change the hours at the top of
`~/.local/bin/horde-timeofday`, remove with `extras/uninstall-timeofday.sh`.

## Credits and licences

The theme files are under the MIT licence (`LICENSE`). The artwork is not covered
by it: the backgrounds are World of Warcraft fan art from Wallhaven
(© Blizzard Entertainment), and `CREDITS.md` lists each source.
