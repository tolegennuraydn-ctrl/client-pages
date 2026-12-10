# Video proof — DB-202612-22, Diamond Beauty ATX, 10 Dec 2026

Piece: DB-202612-22 (Reel, 27 Dec, rubric 10 «Актуальные предложения»). Not approved by Olga, not scheduled, not posted. The original
`clients/diamond-beauty-atx/months/2026-12/produced/DB-202612-22/DB-202612-22-music.mp4` is byte for byte as it was (sha256 starts
`cb3b41392232c62b` before and after). The "after" exists only as a copy: the sheets here, the videos on the review site (addresses below).
No engine code and no production template was changed; the after was cut by hand with ffmpeg (`render_after.sh`). No paid call, no new generated picture.

## What changed, and whose words asked for it
| Nur's correction (her words) | Applied in the after |
|---|---|
| 29 Nov (CLIENT.md §34): «Too much text, Boring footage, Not her look, No strong scenes and hooks to catch attention and doesn’t follow Olga’s notes» | 10 text cards → 2 lines and one small booking line |
| 2 Dec (§56): «dosnt look nice. some videos like № 4-have too many transitions and some are too fast. and some others too.» | 9 cuts on a 2-second grid → one take, no cut |
| 1 Dec (§52): «i want videos to not be slow especially ai generated because people watch fast videos more» | 21.0 s → 10.3 s; the hands move in every second (real movement, real light on the cat-eye) |
| 30 Nov (§42): «Like if we have the footages real ones then use them because we don’t want all posts to be ai generated» | AI hand in a generic white room → Olga's own clip `source/whatsapp/2026-12-07/olga-clip-16.39.55.mp4` (her real pink cat-eye set, sent 7 Dec) |
| 1 Dec (§50), on this very piece: «№ 22-images dont represent diamond beauty and doesnt grab attention.» | the picture is the salon's real work, nails fill the frame from the first frame |
| 26 Nov (§31): «we will use modern white bold» | white Montserrat ExtraBold from the client's own `brand/fonts/`, no box; text sits under the nails, never on them (CLIENT.md §6) |

Words on screen, all taken from the original piece: «Know a January girl? Send her this» (0.9–4.6 s) → «$15 off during your birthday month» (from 5.2 s) → small «Book online, link in bio · North Austin» (from 7.6 s).
The first 0.9 s is the picture alone. Music: the first 10.3 s of the same Mixkit bed the original uses (taken from the original file), faded out.

## The numbers (both measured the same way with ffmpeg)
| | before | after |
|---|---|---|
| length | 21.04 s | 10.30 s |
| cut times (scene change > 0.25) | 2.03, 4.03, 6.53, 9.03, 11.03, 13.03, 15.03, 17.03, 19.03 (9 cuts, a 2-second grid) | none (one take) |
| text cards | 10 (a new sentence on every beat) | 2 lines + 1 small booking line |
| share of the length taken by the ending card | 24 % (16.0–21.0 s: «Signature Russian Manicure, North Austin», «Book online, link in bio») | 0 % (no separate ending card; the small booking line lies over the last 2.7 s of the same take) |
| longest still shot (freezedetect, 0.5 s or more) | none found | none found |
| pauses in the voice | no voice in the file | no voice in the file |
| silences of 0.25 s or more | 0 | 0 |
| loudness | −14.1 LUFS, range 1.7 LU | −13.9 LUFS, range 1.2 LU |
| picture | AI hand, 7 clips, a cupcake shown in 3 of them | one real clip of Olga's own work |
| size of the picture source | 1080×1920 | 576×1024 (WhatsApp copy) scaled up to 1080×1920 |

## What I see on the frames (one frame per second, both sheets)
- Before (`before-sheet.jpg`): every 2 seconds a new sentence in the same white block: «Know a January girl? Send her this», «Her birthday lands right after Christmas», «At our North Austin salon, her birthday month still counts», «A birthday set idea: red French tips, one tiny bow», «So what does a January birthday get?», «$15 off during your birthday month», «First visit? 10% off instead», «Offers can't be combined», «Signature Russian Manicure, North Austin», «Book online, link in bio». The same hand-with-cupcake picture comes back at 9–12 s, 15–16 s and 19–20 s. The room is a white table by blinds with plants; nothing says Diamond Beauty. It reads as a slideshow of sentences.
- After (`after-sheet.jpg`): two real hands with a pink cat-eye set over green leaves, the hands shift and the light band travels over the nails the whole time; the first second has no text; then one line, then the offer, then the small booking line. Skin, cuticles and nails look real and clean. The text is readable but part of it lies on the light table, where white letters are weaker; the picture is softer than the before because the source is a 576×1024 WhatsApp copy.
- Sound can only be measured here, not heard: same music bed, same loudness; I cannot say how the fade-out sounds.

## What the after loses, honestly
- «First visit? 10% off instead» and «Offers can't be combined» are no longer on screen; they are in the caption (unchanged, not rewritten here).
- The original idea «red French tips, one tiny bow» is gone: Olga's clip shows a pink cat-eye set, so that line would be untrue. Her real red-bow set exists only as photos (`source/whatsapp/2026-12-09/olga-photo-red-glitter-bow-1.jpg`, `-2.jpg`).
- The clip 16.39.55 is set aside for Reel 25 (CLIENT.md §58; one real clip in one Reel, playbook 36). A real remake of 22 needs another unused real clip or Nur's decision.
- The plan's hold rule reads «the answer comes at 10 s or later». Here the Reel is 10.3 s and the offer appears at 5.2 s (Nur allowed «Reference timing» for 04 only). This is a question for Nur, not decided here.
- The original file of the clip (not the WhatsApp copy) would be sharper: needs the file from Olga.

## Verdict
KEPT as a proof: on every measured point the after is clearly better (0 cuts against 9 on a grid, 2 lines against 10 cards, no ending card against 24 %, real work against an AI hand, half the length) and it breaks no order of Nur or Olga. It is NOT put in the place of the piece: 22 stays as it is until Nur decides (the two open points above).

## Files
- here: `before-sheet.jpg`, `after-sheet.jpg`, `proof.md`, `render_after.sh`
- review site (nothing links to the folder): see the addresses in `ops/audit-2026-12/diamond-beauty-atx/fix-result.md`
