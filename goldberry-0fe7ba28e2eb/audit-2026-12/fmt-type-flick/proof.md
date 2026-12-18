# Proof on a copy — format type-flick (letters that flick and lock)

Made 11 Dec 2026 by job look-goldberry. Sample id `fmt-type-flick`. Compared with the existing piece `cat-01-plane` (read from the repository, not changed: the original stays byte for byte).
Nothing was posted, sent or scheduled. No paid call. Free tools only (Pillow, numpy, ffmpeg).

## What it is
From the one video Nur approved (cat-04-letter-v2: letters flicking). A flap board spells «ПОДВЕСКА / САМОЛЁТ» from the first frame; the plane pendant П/858 (catalogue product photo, page 8) flies in on a curve and banks level; the board flips to «БЕЛОЕ / ЗОЛОТО»; a wipe of light changes the piece to the yellow one (page 10) and the board to «ЖЁЛТОЕ / ЗОЛОТО»; the board ends on a question, «КОМУ / ТАКОЙ?». No end card, no address card. No generated picture, no paid call.

## Numbers (both measured the same way: `proof/build_proof.py`)

| | before `cat-01-plane` | after `fmt-type-flick` |
|---|---|---|
| length | 10.62 s | 8.9 s |
| hard cuts at | 1.83, 3.23, 4.63, 6.03, 7.87 | none |
| shot lengths (before) / line reading times (after) | 1.85, 1.38, 1.38, 1.38, 1.85, 2.77 | 1.9, 1.9, 1.9, 1.6 |
| pauses after lines | not in the spec | not in the spec |
| share of the length taken by the ending | 26.1% | 19.1% |
| text lines | 4 | 5 |
| longest frozen stretch | 0.0 s | 0.0 s |
| movement, mean (0–255, frame to frame at 6 fps) | 12.64 | 5.24 |
| movement, calmest second | 2.07 | 2.61 |
| movement per second | 5.84 15.41 10.46 19.46 26.03 20.56 6.36 17.44 5.0 3.34 2.07 | 2.61 5.75 5.75 6.58 3.9 6.7 4.57 6.5 4.51 |
| sound track | yes (measured in the audit, not heard) | none: the sample is silent (see below) |

## Frames looked at (one per second, both sheets)
After: something moves from frame 0 (the board); the pendant is the catalogue photo, exact, in both metals; one design, so no mixed set. The board is clearly made by hand for this piece. Honest limits: the before piece looks richer in single frames (a model wearing the pendant, soft light) and Nur said of those «i love them»; the new one is not prettier, it is DIFFERENT, and it has no generated person. Movement is lower than in the usual piece (5.2 against 12.6) because nothing is cut and no model clip is in it; the one video Nur approved measures 11.1 overall and 4–9 in its letter shots, so this sits in the range of those shots. First render measured 2.8: the pendant hung still after landing; it now keeps flying and the air moves behind it.

## Sound
Sound can only be measured here, not heard. The sample has NO sound track: this client's music files are not in the repository (only the list brand/music/mixkit/options.json), and Goldberry has no free voice. Music is added by the production step (`engine/production/music.py`) when a real piece is made.

## Caption in this format's shape (sample, facts from the catalogue only)
```
Кому такой? ✈️

Подвеска-самолёт Goldberry: белое или жёлтое золото 585 пробы, один бриллиант.

Напишите в комментариях, кому бы вы его подарили.
```

## Verdict: KEPT, switched on for new reels

## Files
- `before-sheet.jpg`, `after-sheet.jpg`, `numbers.json`, `job.json` (the words and the piece), `spec.json` (times measured from the render) — in this folder
- `side-by-side.mp4` (before left, after right) and the sheets: https://tolegennuraydn-ctrl.github.io/client-pages/goldberry-0fe7ba28e2eb/audit-2026-12/fmt-type-flick/
