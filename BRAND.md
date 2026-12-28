# Hank brand

This page is the one source for how Hank looks. If another file, note or old commit disagrees, this page wins.

**NEVER use any other logo.** Use the files below. Don't draw a new mark, trace one, ask an image model for one or lift one from an old commit, screenshot or video.

**Public websites, apps, and videos MUST use `assets/brand/...` — NEVER grab a T3 sidebar icon as public branding!**

## Files

| File | Use it for |
| --- | --- |
| [assets/brand/logo.svg](assets/brand/logo.svg) | The wordmark in Fiesta Red. The default on light and dark. |
| [assets/brand/logo-cream.svg](assets/brand/logo-cream.svg) | The wordmark in Buttercream, for the dark stage, photographs, video and Fiesta Red. |
| [assets/brand/icon.svg](assets/brand/icon.svg) | The case sticker. Browser tab, avatar, app icon and anywhere too small for the wordmark. |
| [assets/brand/icon-512.png](assets/brand/icon-512.png) | The same icon with a clear background, where SVG isn't accepted. |
| [assets/brand/icon-180.png](assets/brand/icon-180.png) | iPhone home screen only. iOS fills clear backgrounds, so this one sits on Warm Ink. |
| [assets/brand/og.jpg](assets/brand/og.jpg) | The picture a shared link shows, and a title card for video. |

The icon is a guitar case sticker: the H from the wordmark, with the star as the tip of its right stem, inside a Buttercream cut edge and a Warm Ink outline. Both edges are part of the icon on every background, so never take them off. The wordmark has no edge, so never add one.

## Tagline

**Bring your songs. You get out what you put in.**

## Colours

| Name | Hex | Job |
| --- | --- | --- |
| Fiesta Red | `#EF4B3C` | The guitar, the wordmark, the main button |
| Buttercream | `#FFF6E5` | Light paper, and the wordmark on dark |
| Tweed Mustard | `#F2B84B` | The star, small highlights |
| Surf Mint | `#7AD1B8` | Supporting colour |
| Warm Ink | `#221E1C` | Text and outlines |
| Stage | `#141514` | The dark app background |

Fiesta Red on white is 3.7:1, so keep it to marks and large type. Set small text in Warm Ink on light and Buttercream on dark. The star stays Tweed Mustard on every background.

Interface type is DM Sans. Tabs and numbers are IBM Plex Mono.

## Rules

- Keep the marks on a clear background. Don't put them in a tile, circle or badge.
- Leave space around the wordmark equal to the height of its star. Below 64 pixels wide, use the icon.
- Don't recolour, straighten, stretch or add outlines or effects. Don't type the name in a font as a substitute.
- The guitar in brand pictures is the photoreal red one from the app, never a cartoon.
- No picks, plectrums, waveforms, mascots or badges as a logo. Hank has retired all of those, along with the name it had before.
- The name stands alone. Never add a surname, a player's likeness or signature, or a guitar maker's name.

## Changing a mark

Edit the SVG in `assets/brand/`. In the source project, run `python -B brand.py`, `python -B build.py` and `python -B public_build.py`, then `python -B -m pytest -q -p no:cacheprovider tests/test_brand.py`. The app header, the tab icon, the PDF and every picture above are made from those SVG files.
