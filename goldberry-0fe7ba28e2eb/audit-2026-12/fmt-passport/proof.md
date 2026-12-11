# Proof on a copy — format passport (the catalogue's facts of one piece)

Made 11 Dec 2026 by job look-goldberry. Sample id `fmt-passport`. Compared with the existing piece `cat-07-ring` (read from the repository, not changed: the original stays byte for byte).
Nothing was posted, sent or scheduled. No paid call. Free tools only (Pillow, numpy, ffmpeg).

## What it is
The ring K/430-320 (catalogue product photo, page 60) on the catalogue's cream page: a measuring line draws under it («Размер 18,0»), then the catalogue's facts set row by row (metal, 585, 1,52 г, 1 бриллиант 0,062 ct, 26 бриллиантов 0,196 ct), numbers count up, the camera pushes onto the stones for the stone rows. No price.

## Numbers (both measured the same way: `proof/build_proof.py`)

| | before `cat-07-ring` | after `fmt-passport` |
|---|---|---|
| length | 9.69 s | 13.17 s |
| hard cuts at | 1.83, 3.23, 4.63, 6.03, 7.43 | none |
| shot lengths (before) / line reading times (after) | 1.85, 1.38, 1.38, 1.38, 1.38, 2.31 | 1.95, 1.35, 1.15, 1.65, 2.25, 2.55, 1.35 |
| pauses after lines | not in the spec | 0.18, 0.18, 0.18, 0.18, 0.18 |
| share of the length taken by the ending | 23.8% | 14.4% |
| text lines | 5 | 9 |
| longest frozen stretch | 0.0 s | 0.0 s |
| movement, mean (0–255, frame to frame at 6 fps) | 14.17 | 1.42 |
| movement, calmest second | 3.99 | 0.62 |
| movement per second | 5.83 14.3 13.07 23.6 27.72 17.35 10.26 16.37 4.13 3.99 | 1.27 0.87 1.05 2.55 0.62 0.65 1.02 2.25 1.9 2.32 1.79 1.55 0.64 |
| sound track | yes (measured in the audit, not heard) | none: the sample is silent (see below) |

## Frames looked at (one per second, both sheets)
After: clean and exact, every number is the catalogue's. But it is the stillest of the four (movement 1.4 on the same scale where the usual piece has 14.2): one ring on a page with a table under it. It reads as an animated catalogue card, which is what Nur asked against on 4 Dec («why videos are just images added?»). Not clearly better than the usual piece, so it stays off.

## Sound
Sound can only be measured here, not heard. The sample has NO sound track: this client's music files are not in the repository (only the list brand/music/mixkit/options.json), and Goldberry has no free voice. Music is added by the production step (`engine/production/music.py`) when a real piece is made.

## Caption in this format's shape (sample, facts from the catalogue only)
```
(not written: format not kept)
```

## Verdict: UNPROVEN, built but NOT switched on

## Files
- `before-sheet.jpg`, `after-sheet.jpg`, `numbers.json`, `job.json` (the words and the piece), `spec.json` (times measured from the render) — in this folder
- `side-by-side.mp4` (before left, after right) and the sheets: https://tolegennuraydn-ctrl.github.io/client-pages/goldberry-0fe7ba28e2eb/audit-2026-12/fmt-passport/
