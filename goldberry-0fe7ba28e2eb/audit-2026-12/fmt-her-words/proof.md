# Proof on a copy — format her-words (the client's own text as a typographic story)

Made 11 Dec 2026 by job look-goldberry. Sample id `fmt-her-words`. Compared with the existing piece `2026-12-26` (read from the repository, not changed: the original stays byte for byte).
Nothing was posted, sent or scheduled. No paid call. Free tools only (Pillow, numpy, ffmpeg).

## What it is
The client's own script for 15 Dec (order O-056), every word in her order, set in Goldberry's type style: her question, her statement, her list of five checks building with five gold marks, the number 13 counting up, her last sentence as the ending. No picture of a jewel (the website photo the plan card names is not on file in this cloud).

## Numbers (both measured the same way: `proof/build_proof.py`)

| | before `2026-12-26` | after `fmt-her-words` |
|---|---|---|
| length | 19.1 s | 22.67 s |
| hard cuts at | 3.57, 8.2, 11.3, 14.77 | none |
| shot lengths (before) / line reading times (after) | 3.56, 2.37, 2.25, 3.11, 3.45, 4.36 | 2.55, 4.65, 1.8, 0.92, 1.08, 0.92, 1.32, 3.45, 1.65 |
| pauses after lines | not in the spec | 0.55, 0.3, 0.14, 0.14, 0.14, 0.18, 0.3, 0.3 |
| share of the length taken by the ending | 22.8% | 10.4% |
| text lines | 6 | 9 |
| longest frozen stretch | 0.0 s | 0.0 s |
| movement, mean (0–255, frame to frame at 6 fps) | 6.35 | 1.77 |
| movement, calmest second | 1.27 | 0.48 |
| movement per second | 1.27 2.34 2.48 25.6 5.07 8.69 4.04 3.33 8.79 3.81 3.97 9.19 5.32 5.26 23.81 1.9 1.79 1.87 2.04 | 1.81 0.54 1.46 2.45 0.63 0.48 0.48 1.85 1.41 1.39 1.88 2.52 3.0 3.11 3.13 3.96 2.78 1.35 0.51 1.84 2.45 0.57 0.49 |
| sound track | yes (measured in the audit, not heard) | none: the sample is silent (see below) |

## Frames looked at (one per second, both sheets)
After: her text is on screen word for word (the 9 on-screen lines joined are exactly her text; the guard client-text passes on it). Type is large enough to read on a phone. But it is 22.7 s of type on a plain green ground with no picture at all; it looks like well-set slides. Not clearly better than the usual piece, so it stays off. Before (26 Dec piece): photo cards with a synthetic voice, 0.45 s between all lines.

## Sound
Sound can only be measured here, not heard. The sample has NO sound track: this client's music files are not in the repository (only the list brand/music/mixkit/options.json), and Goldberry has no free voice. Music is added by the production step (`engine/production/music.py`) when a real piece is made.

## Caption in this format's shape (sample, facts from the catalogue only)
```
(her own caption for 15 Dec, word for word: not rewritten)
```

## Verdict: UNPROVEN, built but NOT switched on

## Files
- `before-sheet.jpg`, `after-sheet.jpg`, `numbers.json`, `job.json` (the words and the piece), `spec.json` (times measured from the render) — in this folder
- `side-by-side.mp4` (before left, after right) and the sheets: https://tolegennuraydn-ctrl.github.io/client-pages/goldberry-0fe7ba28e2eb/audit-2026-12/fmt-her-words/
