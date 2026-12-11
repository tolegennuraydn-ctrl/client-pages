# Format proof on a copy: `site-tour` (Let's China, 11 Dec 2026)

Made by the audit job «look-letschina» (Nur, 11 Dec 2026: «fix all 8 fully.», causes 3 and 4). Nothing here was posted, scheduled or
sent; no paid model or API was used ($0). The originals were only read and stay byte for byte as they are.
"Before" = `client-pages/letschina-c84c4d57d714/posting/2026-11-24/2026-12-trial1-03.mp4` (posted). "After" = a new render of a COPY of the
script of `2026-12-03-t` in the new format, with the client's free voice (Kokoro af_heart 1.05, made on this machine).
Files: `before-sheet.jpg`, `after-sheet.jpg` (one frame per second), `side-by-side.mp4` (before left, after right, 808 x 720; its
sound is the AFTER version only), `direction.json` (what the production step wrote for this piece), `piece-copy.json` (the copy).

## What was changed on the copy

Copy of the script of 2026-12-03-t (blocks 1–5 word for word). Changed on the copy only: the old product name → «China Ready Kit» (Nur, 10 Dec 2026); the two closing lines after «who we are» («That button is in our China Readiness Kit.» + «Forty-nine dollars, one time. Link in bio.», 4.3 s) → one ask «It's in our China Ready Kit. Link in bio.», because the builder refuses a closing screen over 3 s; the price stays visible on the real site screen.
Format: site-tour (`engine/production/code_reel/src/v3/ReelV3.jsx`, built by `formats_v3.py --proof`). No music bed in the sample
(the usual step adds the licensed track afterwards, as before); pop and tick accents are in.

## Numbers (both files measured the same way: ffmpeg scene detection 0.30, freezedetect, ebur128; pauses and ending from each render plan)

| | length | hard picture cuts (times, s) | closing | on-screen sentences / screens | longest stretch without a hard cut | pauses between lines (s) | loudness |
|---|---|---|---|---|---|---|---|
| before (posted `2026-12-trial1-03`) | 21.74 s | 13: 1.57 3.13 4.6 6.1 7.53 8.97 10.17 11.33 12.53 14.07 15.6 18.97 20.37 | 6.13 s on 2 screens = 28.2 % | 7 / 7 | 3.37 s | 0.35 · 0.35 · 0.35 · 0.35 · 0.35 · 0.35 | -14.4 LUFS |
| the same script in the old template (its own render plan `2026-12-03-t.spec.json`; no posted file on the review site) | 20.64 s | – | 6.61 s on 2 screens = 32.0 % | 7 / 7 | – | 0.35 · 0.35 · 0.36 · 0.35 · 0.35 · 0.35 | – |
| after (`site-tour`) | 14.26 s | 3: 3.4 8.27 11.27 | 3.00 s on 1 screen = 21.0 % | 6 / 5 | 4.87 s | 0.42 · 0.42 · 0.56 · 0.6 («who we are» is text, not spoken) | -14.2 LUFS |

The new formats change things on ONE screen instead of cutting between pictures, so hard cuts alone undercount them. Things that
newly appear in the after (camera move, page, tap, outline, bubble, typed phrase, tick, phrase, colour field), each on a word time:
**12**, at 0.0 1.52 3.37 4.13 5.53 5.79 7.43 8.26 8.88 10.04 11.26 11.61 s. Longest stretch with nothing new (closing screen apart):
**1.85 s**; middle value 1.22 s; 8 different stretch lengths (the old template: one clock).
Longest fully frozen picture in the after: 0.0 s. Sound was measured, not heard: nobody listened to the pauses or the voice.

## What I see in the frames (both sheets opened, one frame per second)

- Before (the client's usual video, posted 8 Dec): stock stills with zoom and big type; an office tower under «everything on your phone», a sunset under «dead battery», a roof ornament under «papers in one folder»; two closing screens.
- After: the client's own real page is on screen from the first frame to the last. 0–3 s the page with the three help buttons, the camera goes in on «Look»; 3–5 s the camera is on «My payment did not work», a tap ring and a yellow outline land when the word «payment» is said; 5–8 s the outline comes back on «verify»; 8–11 s the home page slides in and the line «set up before you fly … offline backups» is outlined while «backup … before you fly» is said; 11–14 s the whole home page in a smaller phone, «who we are» and the ask above it, the button under it. Nothing overlaps.
- Every picture is the thing the sentence names. It does not look like stock. It does look like a screen demo: one dark page, one phone; nobody would take it for hand-held footage.
- Honest limits: these are four real screenshots moved by a camera, not a live recording (the cloud cannot open getletschina.com). The first second shows no person. With only 4 screens, two site-tours a week would start to look alike.

## Verdict: KEPT, switched on

Orders checked on the after: «China» on the first frame: yes. The text on screen is the sentence being said, spoken word lit: yes.
One closing screen of at most 3 s with the real site screen: yes (3.00 s). Pop sounds: yes (13 accents).
«We're LetsChina. We help first-timers get ready for China.»: on the closing screen as text (her «yes» of 10 Dec 2026). No fact added.
Open to the public in a folder nothing links to: https://tolegennuraydn-ctrl.github.io/client-pages/letschina-c84c4d57d714/audit-2026-12/fix2-site-tour/before-sheet.jpg · https://tolegennuraydn-ctrl.github.io/client-pages/letschina-c84c4d57d714/audit-2026-12/fix2-site-tour/after-sheet.jpg · https://tolegennuraydn-ctrl.github.io/client-pages/letschina-c84c4d57d714/audit-2026-12/fix2-site-tour/side-by-side.mp4 · https://tolegennuraydn-ctrl.github.io/client-pages/letschina-c84c4d57d714/audit-2026-12/fix2-site-tour/proof.md
