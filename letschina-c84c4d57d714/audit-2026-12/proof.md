# Video proof on a copy: Let's China `2026-12-trial1-03`

Made 10 Dec 2026 by the audit fix job. The posted video was only read: `client-pages/letschina-c84c4d57d714/posting/2026-11-24/2026-12-trial1-03.mp4`
stays byte for byte as it is. Nothing here was posted, scheduled or sent. No paid model or API was used ($0).
"Before" = the posted video. "After" = a copy made with the same words, the same approved voice (Kokoro af_heart, speed 1.05, made new
on this machine: every line came out the same length as in the posted video's spec file) and the same music track (Mixkit 339, the
piece's own track, fetched from its source address).

Files: `before-sheet.jpg`, `after-sheet.jpg` (one frame per second), `side-by-side.mp4` (before left, after right, 808 x 720, 2.2 MB;
its sound is the AFTER version only), `after-alt-spoken-sheet.jpg` (second ending variant, see point c).

## What was changed on the copy (only these three things)

**(a) Pictures that show what the sentence says.** Changed on 2 of the 3 beats the audit named:

| beat (sentence said) | before | after | source, licence | passes the client's colour gate? |
|---|---|---|---|---|
| 2 «If everything's on your phone, that's one weak spot.» | office tower; lit building by a river | a phone screen full of apps; a hand holding a phone | https://commons.wikimedia.org/wiki/File:Samsung_Galaxy_(Unsplash).jpg (CC0, Rami Al-zayat) · https://commons.wikimedia.org/wiki/File:Smartphone_in_Hand_(Unsplash).jpg (CC0, NeONBRAND) | apps picture NO (colour 30.7 < 42, too dark) · hand picture yes |
| 3 «One dead battery, and you can't show where you're staying.» | sunset over a lake; a lake at dusk | a phone showing the empty-battery sign; Shanghai skyline at night | https://commons.wikimedia.org/wiki/File:Dead_battery_(Unsplash).jpg (CC0, rawpixel.com) · https://commons.wikimedia.org/wiki/File:Wai_Tan,_Shanghai,_China_(Unsplash).jpg (CC0, Li Yang) | battery picture NO (colour 35.8 < 42, vivid share 0.09 < 0.22) · Shanghai yes |
| 5 «Second, your travel papers together in one folder.» second shot | golden roof ornament | **left as it was** | no fitting free picture could be fetched (see "Limits") | – |

Beats 1, 4 and the first shot of beat 5 (women with a phone in the rice terraces, hand with phone, hotel corridor and lobby, coloured
folders) were not named by the audit and are the posted video's own frames, untouched.
None of the four new pictures was used in any other piece (checked against `clients/letschina/assets/used.json`). They are not
recorded as used: this is a proof, not a piece.

**(b) Pauses that follow the punctuation.** New option `--pause-mode punct` (off unless asked for). The rule, exactly:

| the pause after a line is | when |
|---|---|
| 0.60 s | the next line is the closing screen (who we are / the ask): a new subject |
| 0.55 s | the line ends with ? or !, or the next line turns the thought (starts with So, But, Instead, Here's, The fix, What helps) |
| 0.20 s | the line ends with a comma, colon, dash or no mark: the sentence runs on |
| 0.28 s | the line ends with a full stop and the next line goes on with a list (starts with Second, Third, Then, And, Also, Or, Next, Plus) |
| 0.42 s | any other full stop |

All values are under the 0.75 s limit of `engine/qa/video_check.py`. Pauses inside one line are left as the voice makes them.

**(c) One closing screen.** New option `--merged-ending` (off unless asked for). "Who we are" and the ask share one screen: the brand
sentence in the usual size, the ask under it, the site in the phone and the Save button, all at once.
The two sentences as spoken are 3.01 s + 1.35 s = 4.36 s of speech, so both cannot be SAID inside 3 s at the approved voice speed.
Two variants were made:
- `shown` (the "after" in the sheets and the side-by-side): the brand sentence is on screen as text, only the ask is said. Screen = 2.80 s.
- `spoken` (`after-alt-spoken-sheet.jpg`): both sentences are said, 0.25 s between them, 0.70 s hold. Screen = 5.43 s.

Kept as ordered: fast pace (median shot 1.45 s before, 1.53 s after), pop and whoosh sounds (12 accents before, 13 after), word-lit captions, the look.

## Numbers (both measured the same way: ffmpeg scene detection threshold 0.30, silencedetect −35 dB / 0.15 s, ebur128)

| | before (posted) | after (`shown`) | after alt (`spoken`) |
|---|---|---|---|
| length | 21.74 s | 18.92 s | 21.55 s |
| cut times (s) | 1.57 3.13 4.60 6.10 7.53 8.97 10.17 11.33 12.53 14.07 15.60 18.97 20.37 (13 cuts) | 1.57 3.20 4.70 6.23 7.77 9.33 10.53 11.70 12.80 14.33 16.13 (11 cuts) | same 11 cuts |
| closing card(s) | 15.60–21.73 = 6.13 s on 2 screens = **28.2 %** of the video | 16.12–18.92 = 2.80 s on 1 screen = **14.8 %** | 16.12–21.55 = 5.43 s on 1 screen = 25.2 % |
| on-screen sentences / screens | 7 / 7 | 7 / 6 | 7 / 6 |
| longest shot without a cut | 3.37 s (the "who we are" card) | 2.79 s (closing screen) | 5.42 s (closing screen) |
| pauses between lines | 0.35 · 0.35 · 0.35 · 0.35 · 0.35 · 0.35 | 0.42 · 0.42 · 0.55 · 0.28 · 0.60 (brand line not spoken) | 0.42 · 0.42 · 0.55 · 0.28 · 0.60 · 0.25 |
| loudness / range | −14.4 LUFS / 1.3 LU | −14.4 LUFS / 1.3 LU | −14.3 LUFS / 1.4 LU |
| `video_check` (repo's own technical gate, run on scratch copies) | ok (file on the branch) | ok, no warnings | ok, 1 warning: «block 5: one still framing for 5.4s» |

## What I see in the frames (one frame per second, both sheets opened)

- Before, 3–6 s: a glass office tower and a lit building while the words say «everything on your phone». 6–9 s: an orange sunset and a
  blue lake while the words say «dead battery». The pictures are pretty and have nothing to do with the sentence.
- After, 3–6 s: a phone screen of app icons, then a hand holding a phone. It matches the words. It is also plain stock: the app screen
  is dark, shows other companies' app logos (not a good idea in a brand video), and neither picture is China. The sentence itself is not about China.
- After, 6–9 s: a phone with the red empty-battery sign in a hand, then the Shanghai skyline at night. This is the one beat where the
  after is clearly better to my eye: the picture is the sentence, and the second one is plainly China.
- 12.8–16 s: the golden roof ornament under «your papers in one folder» is still there in the after.
- Ending: before, two screens (phone card 3.4 s, then a mountain with «Save this» 2.8 s). After, one screen with both sentences, the
  phone and the Save button. It reads clearly in the frames; the phone is drawn smaller than before.
- The after is not a new look: same type, same bar, same stickers, same stills with zoom. It still looks like the same template.
- Sound was measured, not heard. I cannot say whether the new pauses sound more natural.

## Verdict

- **(a) pictures: UNPROVEN, not kept.** Better on 1 beat (dead battery), mixed on 1 (phone), not done on 1 (folder, second shot). Two of
  the four fitting pictures are refused by the client's colour gate (`engine/assets/colour_check.py`, the check behind «use only modern
  colorful images»), so they could not go into a real piece as things stand. The gate was run and its refusal is written into the
  proof timeline; the proof was rendered anyway so the picture can be seen. That shows the cause the audit named: pictures are picked
  by colour, and the literal picture of a dark phone screen loses to a sunset.
- **(b) pauses: UNPROVEN until someone listens.** The numbers changed as designed (five different pauses, 0.28–0.60 s, instead of one
  0.35 s six times) and the technical gate passes. Numbers alone do not show it sounds better. Option stays off.
- **(c) one closing screen: clearly better on the measured point in the `shown` variant** (28.2 % → 14.8 % of the video, 6.13 s → 2.80 s,
  video 2.8 s shorter). The `spoken` variant saves only 0.7 s and trips a pacing warning. **Not switched on for any piece**: it changes
  how playbook rule 15 is carried out (and `shown` drops the spoken brand sentence, while rule 15 says the text on screen is the
  sentence being said). It goes to Nur as a question with this proof.

## Limits (why (a) is thin)

- Pixabay, this client's main picture source: not reachable here. No `PIXABAY_API_KEY` in this environment and pixabay.com answers 403. **Needs Nur.**
- Wikimedia Commons (allowed backup, CC0 / public domain only): 20 files came down, then the site refused further requests
  («does not comply with our robot policy»). I did not work around that. Its CC0 photos of China are mostly snapshots with date stamps.
- Openverse (allowed backup): throttled for this address (several hours).
- The original text-free pictures of the posted video are gone (old machine), so unchanged beats are replayed from the posted video itself.

## How the "after" was made

- Template options: `template.patch` (2 files: `build_timeline.py`, `src/v2/ReelV2.jsx`). Both options are off by default. Proof of
  that: with no option the patched builder writes a byte-identical `timeline.json`, and 121 frames rendered by the original and the
  patched renderer are identical frame for frame.
- Proof-only helpers, NOT in the patch and not for the repo: a renderer copy that replays untouched shots of the posted video (their
  old progress bar removed with ffmpeg so the new one is drawn), and `apply_look.py`, which records the colour gate's refusal and
  builds the timeline anyway. Unchanged beats are 0.07–0.25 s longer or shorter than in the posted video because of the new pauses;
  the last frame of the roof-ornament shot is held 0.25 s.
- The voice model (Kokoro v1.0, the one `build_timeline.py` names) and the render project's own packages were installed on this
  machine from their public sources; nothing else was downloaded or run.

## What went into the repositories (added by the job that ran this proof)

- The two options were NOT put into the production template: (a) and (b) are unproven and (c) waits for Nur, so `engine/production/code_reel`
  is exactly as it was. The change is kept only as `template.patch` beside this file, to be applied if Nur says yes to (c) or after someone
  has listened to (b).
- `side-by-side.mp4` is not in this repository. It is on the review site with the two sheets and this file, in a folder nothing links to:
  https://tolegennuraydn-ctrl.github.io/client-pages/letschina-c84c4d57d714/audit-2026-12/side-by-side.mp4
- The phone picture in the "after" shows other companies' app logos. It is here only so the picture can be judged; it would not go into a piece.
