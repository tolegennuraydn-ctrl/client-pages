# Format proof «real-steps» — Diamond Beauty ATX, 11 Dec 2026

A sample of one new format, made on a COPY. Before = the existing piece DB-202612-15 as it is on file (`DB-202612-15-music.mp4`, sha256 starts `120657da87ad4d7b`, not changed, not replaced). After = `piece.json` in this folder → `python -I clients/diamond-beauty-atx/look/look.py recipe` → `recipe.json` → `engine/production/bank_reel.py`, rendered in a scratch folder outside the client's folders. Free tools only, no generated picture, nothing posted or shown to Olga. The words on screen come from the existing piece; no fact was added.
Both files were measured the same way with ffmpeg (cuts = scene change above 0.25; still shots = freezedetect 0.5 s; silences = 0.25 s under −50 dB). I looked at one frame per second of both (the two sheets). Sound was measured, not heard. The sample carries no music bed (the before does): the music step (`engine/production/music.py`) adds the library track in production, so loudness and silences of the two are not comparable.

| | before (15) | after |
|---|---|---|
| length | 17.07 s | 18.33 s |
| cuts we made | 13 (two sub-shots in every line, 1.0 to 1.5 s each) | 3, at 6.73, 9.73 and 12.50 s: each where one real step ends |
| all picture changes measured | 16 (0.13 … 12.37 s) | 11 (ours plus the cuts already inside Olga's own video) |
| shot lengths of our cut | 1.0 to 1.5 s, in pairs under each line | 6.73 · 3.00 · 2.77 · 5.83 s (no two alike) |
| lines of text | 7 lines, 8 to 13 words, 3 to 5 rows high at the top of the picture | 5 lines, 4 to 8 words, 1 to 2 rows at the bottom |
| share taken by the ending card | 9 % (1.55 s blurred still with the booking line) | 0 % (small booking line over the last 2.9 s of the real pouch being opened) |
| longest still shot | none | none |
| pauses in the voice | no voice | no voice |
| existing video gate | passes | passes, no warning |

**What I see.** Before: big white text blocks cover the top third of every shot, and the shots jump every second; the last 1.5 s is a blurred still. After: the tray is rinsed, the tools go into the cleaner and the lid closes, a set is sealed in its pouch, the autoclave door is closed, the pouch is opened; each label sits low and stays for its whole step.
**Found while looking at the frames.** My first cut used 18.7–21.1 s of Olga's video for the pouch step. At full size the rack labels with staff names are readable there (Olga, 23 Nov: the names must be covered). I moved the step to 21.1–24.1 s, cropped so the small shelf tag is out, looked again at full size: no name in any frame. The seconds with labels are now listed in `look/material.json` (`no_go`) and the guard refuses them.
**Weak points.** It is 1.3 s longer than the before. «We open it in front of you» starts over the autoclave door and only then shows the pouch. It is still a captioned process video; it does not look like hours of work, it looks like Olga's own video with fewer, calmer words. Olga's video is already in a post (15, 6 Dec), so no new piece may use it before 6 Mar 2027: the guard says so. This is a proof of the format, not a piece.
**Verdict: KEPT** as a format (less text, cuts on real actions, no ending card, no order broken). Usable only when unposted process footage exists.

## Files
here: `piece.json`, `recipe.json`, `before-sheet.jpg`, `after-sheet.jpg`, `proof.md` · to open: https://tolegennuraydn-ctrl.github.io/client-pages/diamond-beauty-atx-804f53e95f7f/audit-2026-12/formats/real-steps/before-sheet.jpg · https://tolegennuraydn-ctrl.github.io/client-pages/diamond-beauty-atx-804f53e95f7f/audit-2026-12/formats/real-steps/after-sheet.jpg · https://tolegennuraydn-ctrl.github.io/client-pages/diamond-beauty-atx-804f53e95f7f/audit-2026-12/formats/real-steps/side-by-side.mp4 · https://tolegennuraydn-ctrl.github.io/client-pages/diamond-beauty-atx-804f53e95f7f/audit-2026-12/formats/real-steps/proof.md
