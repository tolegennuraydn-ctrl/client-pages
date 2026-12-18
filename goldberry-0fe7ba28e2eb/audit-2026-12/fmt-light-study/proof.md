# Proof on a copy — format light-study («Сначала — свет»)

Made 11 Dec 2026 by job look-goldberry. Sample id `fmt-light-study`. Compared with the existing piece `cat-02-clover` (read from the repository, not changed: the original stays byte for byte).
Nothing was posted, sent or scheduled. No paid call. Free tools only (Pillow, numpy, ffmpeg).

## What it is
One piece only: the white-gold clover bracelet Б/820-0220БР from its own catalogue product photo (page 28). Macro in the dark, a light crosses the stones, no words for 5.6 s; one cut, hidden in the flare of the light; then the camera travels from the clasp along the chain to the clover and pulls back to the whole bracelet on glass; two short lines and one line of catalogue facts. No end card. No generated picture, no paid call.

## Numbers (both measured the same way: `proof/build_proof.py`)

| | before `cat-02-clover` | after `fmt-light-study` |
|---|---|---|
| length | 10.75 s | 11.03 s |
| hard cuts at | 1.97, 3.43, 4.9, 6.87, 8.33 | none |
| shot lengths (before) / line reading times (after) | 1.96, 1.47, 1.47, 1.96, 1.47, 2.44 | 1.15, 1.35, 2.25 |
| pauses after lines | not in the spec | 0.3, 0.3 |
| share of the length taken by the ending | 22.7% | 0.0% |
| text lines | 5 | 3 |
| longest frozen stretch | 0.0 s | 0.0 s |
| movement, mean (0–255, frame to frame at 6 fps) | 12.44 | 9.12 |
| movement, calmest second | 5.13 | 1.59 |
| movement per second | 5.13 13.61 8.89 19.85 25.86 5.93 23.15 6.08 11.24 6.08 9.53 | 2.18 9.17 16.75 21.59 17.37 6.27 5.53 6.74 7.03 4.88 1.59 |
| sound track | yes (measured in the audit, not heard) | none: the sample is silent (see below) |

## Frames looked at (one per second, both sheets)
After: the clover is the catalogue's own (17 stones countable in every frame where it is whole); the metal stays white; the light and the flashes on the stones move through the whole length; the chain shot travels. It does NOT look like a slideshow: it is one piece, two shots, the camera never stands. It does still look like a studio render and not like filmed footage: no hand, no skin, no place. The reflection on the glass is drawn from the photo and is faint. Seconds 9–11 are the calmest. Before (the usual piece): four worn shots with a generated model (the clover there has 5 stones in four shots of six), two product cards, an address card for 23 % of the length, cuts on a fixed clock.

## Sound
Sound can only be measured here, not heard. The sample has NO sound track: this client's music files are not in the repository (only the list brand/music/mixkit/options.json), and Goldberry has no free voice. Music is added by the production step (`engine/production/music.py`) when a real piece is made.

## Caption in this format's shape (sample, facts from the catalogue only)
```
Сначала — свет.
Потом — всё остальное.

Браслет Goldberry с клевером: белое золото 585 пробы, 17 бриллиантов.

📍 г. Алматы, ул. Желтоксан 103/62
📲 +7 701 991 39 82
```

## Verdict: KEPT, switched on for new reels

## Files
- `before-sheet.jpg`, `after-sheet.jpg`, `numbers.json`, `job.json` (the words and the piece), `spec.json` (times measured from the render) — in this folder
- `side-by-side.mp4` (before left, after right) and the sheets: https://tolegennuraydn-ctrl.github.io/client-pages/goldberry-0fe7ba28e2eb/audit-2026-12/fmt-light-study/
