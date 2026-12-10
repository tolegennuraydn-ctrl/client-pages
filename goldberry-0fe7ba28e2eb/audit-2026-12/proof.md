# Video proof — cat-02-clover (Goldberry), 10 Dec 2026

Proof on a copy. The original (`clients/goldberry/months/2026-12/production/cat-02-clover/final.mp4`, on the review page since 8 Dec) was only read; nothing of it was changed. Nothing from this proof is switched on for new pieces: it goes to Nur with the before and after.

## What the audit saw, and what the frames really show
The audit: 17 small stones on the product card, 4 large stones on the wrist, the catalogue says 17 diamonds.
Looked at closely (catalogue pages enlarged, and the video at 1 frame per second):
- **The catalogue's product photos** (p.28 white bracelet, p.30 yellow bracelet): four petals with 4 stones each + 1 in the centre = **17**, as the catalogue's line says («2 + 15», «17»).
- **The catalogue's own worn photos** (p.27 wrist, p.29 yellow on the wrist, p.31 ear): **4 large stones + 1 small in the centre = 5**. So the difference is already in the client's catalogue: its worn photos do not show the same stone setting as its product photos. The video model did not invent it; the worn shots were animated from those worn photos.
- The studs' product photo (p.32) shows 4 large stones in claws in each stud, while the catalogue line says 34 diamonds a pair (17 each). Not counted further here: needs a fact from the client.

## What changed in the «after»
The jewellery is shown ONLY from the catalogue's product photos (p.28, p.30, p.32): cropped, moved slowly and lit by a soft band of light, all in code (`make_after.py` in this folder). No person, no generated or redrawn picture, no paid call. Same words on screen at the same seconds. The sound track is the original's, copied bit for bit (same music «House 02», same accents). Text colour changed from white to the original's burgundy, because the page is now cream everywhere.

## Numbers (both measured the same way with ffmpeg)

| | before | after |
|---|---|---|
| length | 10.80 s, 320 frames, 1080×1920 | 10.80 s, 320 frames, 1080×1920 |
| cut times | 1.97, 3.43, 4.90, 6.87, 8.33 s | 1.97, 3.43, 4.90, 6.87, 8.33 s (same seconds; found by the scene detector only at a lower threshold, 0.08, because every shot is on the same cream page) |
| ending card | 8.33–10.80 s = 23 % | 8.33–10.80 s = 23 % |
| text lines on screen | 6 + «GOLDBERRY» twice | the same 6 + «GOLDBERRY» twice |
| longest shot | 2.47 s (the ending) | 2.47 s (the ending) |
| frozen picture (freezedetect, 0.5 s) | none | none |
| how much the picture moves inside a shot (mean change of a small grey frame per half second, 0–255) | 8–28 | 1.5–6 |
| voice | none (no pauses to measure) | none |
| sound | −14.1 LUFS | identical stream (same checksum) |
| stones seen in the clover | wrist 0–3.4 s: 5 · ear 3.4–4.9 s: 5 · set on cream 4.9–6.9 s: 17 · yellow on the wrist 6.9–8.3 s: 5 · ending: 17 | 17 in every bracelet shot; studs as in their product photo |
| shape | worn shots: a flat clover of four round bezels; product shots: the catalogue's domed clover with a petal outline | the catalogue's product photo in every shot |
| metal colour (red minus blue of the bright metal; catalogue white 5.6, yellow 30.2) | product shot of the white bracelet 13.3 (warmer than the catalogue); worn shots not measurable (skin inside the box) | white 4.9, yellow 32.3 |
| people | 4 of 6 shots show a model animated by the video model from the catalogue's worn photos | none |

Sound was measured, not heard.

## What I see in the frames (1 per second, both sheets)
- **Before:** looks like a fashion film: skin, a wrist, an ear, warm light, then product cards. The clover on the wrist and in the ear is plainly a different setting from the one on the cards two seconds later.
- **After:** the jewel is the same in every shot and sharp enough to count the stones; at the close shots (2–3 s, 7–8 s) the photo is enlarged about 2× and is a little soft. But it is a slideshow of product photos on a cream page. The first line still says «Клевер на запястье…» while no wrist is shown, so the words and the picture no longer agree. The page is calm to the point of being flat.

## Verdict: UNPROVEN as a fix — not kept, nothing switched on
- Clearly better on what the task asked to measure: stones 17 in every shot (before: 5 in four shots of six), shape and metal as in the catalogue, no generated person.
- Clearly worse on motion (about a fifth of the movement), and it breaks an order that stands: Nur, 4 Dec, «why videos are just images added? Why not a cool luxury chic videos?» (register O-026), and her rejection of the website-photos-on-cards version («looks so bad omg»). The first on-screen line no longer fits the picture.
- So the «after» is not the answer; it only proves that the product can be kept exact with no generation. What it shows for the decision: an exact jewel needs either (a) real footage of the piece being worn, or (b) the client confirming which photo is right, because her catalogue itself shows two different clovers.

## For Nur
1. May Goldberry videos keep generated people at all? Her orders pull apart (AI allowed for every client, 15 Nov; «not have even one single sign of ai», 10 Dec).
2. The catalogue's worn photos show a clover with 5 stones and its product photos one with 17. Needs a fact from the client: which is the piece she sells, and may the worn photos be used for it.

## Files
`before-sheet.jpg`, `after-sheet.jpg` (here) · `side-by-side.mp4` (before left, after right, 720 px high, 1.3 MB; not in the engine repository) · `make_after.py` (how the after was made).
