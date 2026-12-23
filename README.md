# Emoji Proposals — SVG Implementations

Four proposed emoji, authored as vector graphics.

**Course:** Advanced Image Information Processing (画像情報処理特論), Nagasaki University
**Student ID:** 54126648 **Name:** 水谷 歩夢 (Ayumu Mizutani)

## Files

| File | CLDR short name | Description |
|---|---|---|
| `earthquake.svg` | earthquake | Ground broken by a jagged fault, the two sides displaced vertically, with two motion marks above. |
| `in-progress.svg` | in progress | A ring filled about two thirds in blue, the remainder in grey. |
| `charging-station.svg` | charging station | A charging post with a display and a lightning bolt, and a cable ending in a connector. |
| `queue.svg` | queue | Three people one behind another, receding from a counter on the left. |

## Implementation notes

Each design is hand-authored SVG — paths, circles and rectangles on a `128 128`
viewBox — with no embedded raster data and no dependency on a font file. SVG is an
open, published specification, so these files are resolution-independent source
artwork: they can be rasterised at any size without redrawing.

Unicode requires an emoji proposal to supply colour PNGs at **18×18** and **72×72**
pixels, and the design must stay legible at the smaller size. Two decisions follow
directly from that constraint:

- `in-progress.svg` uses a stroke width of 22/128 of the canvas, so that both the
  blue and the grey arc still occupy whole pixels when rasterised to 18×18.
- `queue.svg` draws a white separating stroke of 9/128 around each figure
  (≈ 1.3 px at 18×18). Without it the three figures merge into a single blob.

## Rasterising

Any SVG renderer will do, for example:

```sh
# ImageMagick
magick -background none earthquake.svg -resize 18x18 earthquake_18.png

# rsvg-convert
rsvg-convert -w 72 -h 72 earthquake.svg -o earthquake_72.png
```

## Licence

Coursework. Free to inspect and reuse for educational purposes.
