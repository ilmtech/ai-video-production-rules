# AI cinematic animation: audit of every production rule the owner has given (2026-12-10)

This is a **recovery** of existing rules, not new rules. The rules come from the project's rule files (copies in `source/`), Claude's saved memory, the ilm-video-studio skill and the owner's chat messages of 2026-12-09/10. Each rule carries its date and source in brackets. Where rules conflict, section K lists them; the latest known state is marked.

Context: a Tamil Islamic YouTube/Facebook/Instagram channel. Short realistic animated films (9:16) made with Google Flow (Nano Banana images as keyframes, Veo 3.1 Lite and Omni Flash 1.2 clips), local voice/nasheed/foley mix. "The owner" = the channel owner. "Imran" = the positive Muslim hero, who carries the owner's own face.

Sources read: `ERROR_LOG.md`, `MISTAKES_LIBRARY.md`, `FLOW_SITUATION_RULES.md`, `KEYFRAME_GATE.md`, `FLOW_PROMPT_LIBRARY.md`, `FLOW_PROMPT_STANDARD.md`, `FLOW_VEO_PLAYBOOK.md`, `VEO_DIALOGUE_PLAYBOOK.md`, `FLOW_WORLD_ISSUES_LIBRARY.md`, S16 `HOSPITAL_LAYOUT.md` / `GROUP2_LAYOUT.md` / `GROUP2_SCRIPT_REV2.md`, about 45 memory notes, the skill, and the owner's messages of 2026-12-09/10.

---

## A. Permanent master production rules (all films)

1. **Never repeat an issue** (owner MAIN RULE 2026-12-06). Every image sheet passes `KEYFRAME_GATE.md` (PASS/FAIL per frame, zoomed) before it is sent. Every owner correction is written the same day to ERROR_LOG, MISTAKES_LIBRARY and the skill.
2. **Every film is a realistic animated VIDEO** (Veo/Omni clips). Still images are only keyframes; never an "image film" (2026-12-04). Always say whether a file is a SAMPLE/pilot or the FULL film.
3. **Show the FULL script first and get an explicit OK** (2026-12-02): every spoken line word for word with its source, every shot, cards, sound. "Let's start with this story" is NOT an OK. Format: one clean table (# | time | picture | speaker | line) (2026-12-06).
4. **Order of approvals before credits:** script → keyframe sheet → ONE test clip per new shot type → batch. 2026-12-10 ORDER: a 0-credit animatic (keyframes + TTS) gets the owner's OK before any credit is spent.
5. **Show every Flow prompt in chat (with its START/END frames) and wait for OK** before generating, retakes included (2026-12-07).
6. **Every review = an artifact page** with images and an ok/change comment per item (2026-12-09).
7. **FINAL QA gate (owner ORDER 2026-12-10)** — no clip or film goes to Telegram unless it passes: script diff + gaps between words (WhisperX), lip offset (SyncNet), face identity (ArcFace ≥0.6), freeze/black check (ffmpeg), and an AI judge against the action timeline. Owner's words: check "whether it is correct, any lag, any gap between the words, any unnecessary script or flow, unnecessary wording."
8. **Check each image before generating the next** (2026-12-10). No blind batches. Compare every new image side by side with the location master, the layout file and the neighbouring approved shots.
9. Heavy jobs run on the second PC ("Hassan PC") by default (2026-12-10).
10. Browser tabs only when needed, max 3 per Chrome (2026-12-07).
11. Never publish without the owner's OK; tick the pre-post checklist.
12. Every question to the owner = an on-screen prompt AND Telegram (2026-12-10); a question about an image sends that image to Telegram, one by one.
13. When an instruction can mean two things, restate it in one line and ask (errors E8, E9).
14. Before any non-simple fix: 3–5 lines with options, simplest first, cost and time (2026-12-03).

## B. Character continuity

**Identity and face**
- Every positive young Muslim man = the OWNER'S FACE (2026-12-08); never for a negative/drinking/villain role.
- 2026-12-10 ORDER (after the face kept drifting): the owner-face Flow character is created ONLY from his real photo (`owner_portrait.jpg`); EVERY keyframe with him uploads `owner_portrait.jpg` + `owner_full_1.jpg` as the FIRST references with "the EXACT face of the man in the uploaded photos". Never use an AI-generated frame as the source of his face. The old AI ref (REF_IMRAN_V4) = outfit only.
- Face-swap post-processing (inswapper face lock) is REJECTED (2026-12-10, owner: "face totally damaged" — mouth smeared, lip-sync lost, plastic skin).
- Hero look: olive-green shirt; the owner's own natural medium-thick hair. NEVER fade / undercut / shaved sides ("military hair cutting", rejected twice, 2026-12-09).
- No wedding or new-costume scenes for the owner-face hero (the face drifts); endings in an already-proven location and costume (2026-12-09).
- One reference image per character on a plain background; one master plate per location.
- A person's reference image must not bring its own background into the frame (A2): LOCK sentence "the location is exactly the master plate; the other references are only for face, body and clothes".
- Edit chains longer than 2 edits: put the person's reference LAST in every frame, name face and footwear in every frame (A12).
- Keep an approved character take (face + voice). Re-making the character in another account changes both. Never re-make it only to change the background (2026-12-09, the mother's face and voice).
- Over-the-shoulder shot with two characters: give ONLY the facing actor's face reference, describe the back-of-head person by hair/clothes only (E16, roles were swapped).

**Body proportions / scale**
- Judge scale by making the character REF stand in front of the door/lift; head below the door top (S15 rider was too tall → short ~165 cm).
- Five natural fingers; zoom every REF's hands.
- Wide shots: a person ≥ 2/3 of the frame height; single-person frames ≥ 60 % (A1, A9).

**Clothing**
- Costume must fit every story beat (S15: a towel only makes sense if he is really soaked → no raincoat, no helmet).
- Wetness is a story fact: ONE continuity line written once and pasted unchanged into every frame and prompt; never described more strongly in later edits (D1).
- Footwear named in every frame (S12: black shoes, not sandals).
- Muslim women (2026-12-01): sleeves to the wrists (only hands show); hijab snug around head, ears, neck and upper chest; no neck or forearm visible. A mandatory dress sentence in every keyframe prompt.
- No bindi / forehead dot. No cloth over a face (looks ghostly).
- Indian police (2026-12-09): Tamil Nadu sandy light-khaki shirt, rolled sleeve, white whistle lanyard, white jeep with red-blue dome beacon. Back view preferred.

**Age**
- Present-day characters are adults ("young adult, 18" in prompts); Flow blocks minors. All child TTS voices were rejected.

## C. Environment and object continuity

**Locations**
- Each location gets ONE LAYOUT file + 2 bright master views (reverse angles) before any keyframe (2026-12-09). Positions by the character's own left/right AND the screen side for each camera. A POV/OTS shot from a character needs a reverse-view master first (2026-12-10).
- Keep the master's camera axis; never "front-on" to a door on a side wall (A13).
- Locations are MODERN, new, clean and BRIGHT by default (2026-12-09: "why are you always giving old type of building, lodge?"). Never a dark room.
- Hospital (S16): one bed only; door straight ahead of the foot of the bed; monitor on the patient's right; the mother's chair on his left; all LED panels on, cool white.
- S15 apartment: "royal" = a new modern premium residential building, NOT a five-star hotel (chandeliers/gold/carved doors rejected).
- New locations for every film; never reuse a background or signature prop from another film.
- Same material colours throughout (EP003: gold vs silver lift rejected). One master per location fixes them.
- No background shape that reads as an extra door or exit.
- Rain stories: no window in indoor plates; the word "rain" never appears in an indoor prompt; wet people keep their eyes level indoors (looking up = drops falling indoors).

**Doors**
- Hinges on one edge, lever handle on the FREE edge, handles on BOTH faces; write hinge side + handle side in every door keyframe and check START/END agree (2026-12-09).
- S15: doors open INTO the flat; no door leaf in the corridor.
- Name every door by screen side + owner + state ("the customer's door on the LEFT stays closed").
- Never delete a door the story geography needs; keep it closed and solve the risk with cuts (A11).
- Arrival (2026-12-09): the arriving person OPENS the door and enters (START = closed door, END = inside). The END pose must not have a hand on the door.
- S16 R13 (2026-12-10, latest): NO shot of Imran opening the door and leaving. Sound only (footsteps, door opens, pause, door closes) while the camera stays on Karthik and Vinod.

**Props**
- Every prop: colour, owner, hand and final state. A prop ledger per shot (who holds what at start and end).
- A prop is put down ONCE (no put-down/pick-up repeat, S13 bottle). Every prop action has an END frame with the prop in its final place.
- A prop that leaves a body stays visible somewhere (S15 helmet vanished).
- Hand-offs are shown WITH faces, not as hand-only inserts (E31).
- Refusal (2026-12-09): the refuser's hands stay on his own body; "clear empty gap of 30–40 cm, fingers never touch the glass". A hand under an offered object reads as taking it.
- S16: "only one glass"; no falling-glass animation, only the sound and the glass moving on the table (2026-12-10); no drink in hand at the welcome (R5).
- Never "torch": write "modern LED flashlight, cool white beam". "Torch" or "warm light" makes Flow draw flames (2026-12-04).
- Speaking while holding a phone reads as a call: lower the phone first.
- Vehicles: India = right-hand drive; the driver uses the RIGHT door; damage stays on the same side in every shot; a vehicle leaves in its direction of travel. S16: the bike is RUNNING on the road (not parked), both riders visible, same position across shots (E31).

## D. Camera and shot continuity

1. **CONTINUITY CHAIN** (S13 v20 approved method, 2026-12-05; broken again and caught 2026-12-06): inside one location START(n) = the exact END(n-1); END is an edit of its START; same camera, positions, doors, props. Only a new LOCATION may start fresh. An END(n-1) | START(n) strip is mandatory (gate G9).
2. In a continuous scene the next clip's START = the previous clip's LAST frame (B9); take the cleanest frame of the last 0.5 s.
3. **180° rule:** one side map per scene, written into every prompt of that scene ("SCREEN SIDES (same as the wide shot)…"); an OTS foreground person stays on his wide-shot side (A8, G24).
4. **Left/right:** the owner's "left" = the CHARACTER'S own left. Always write both: "his own left, the right side of the frame" (E28). A man lying face-up seen from above (head at the top) has his left on SCREEN-RIGHT.
5. **Distance:** two people talking or handing something stand < 1 m apart (A1, G23). OTS = waist-up; wide = knee-up, camera ~2.5 m. Never "same camera as <a far master>" (A9).
6. **Coverage of dialogue:**
   - Two-person dialogue = two-shot / OTS with BOTH faces, never singles ("it will divide the attraction", E31).
   - Three seated people (S16): all present people in frame (owner overrides the max-2 rule); ONE 3-person master (K_ROOM3) and every shot is an edit of it.
   - Two people on the same sofa can never be an over-the-shoulder shot; use a front two-shot at the same depth (2026-12-10).
   - S16 seating: Vinod in the armchair (frame left, at 90° to the sofa, side view, not facing the camera); Karthik on the sofa next to Vinod; Imran on Karthik's right on the same sofa.
   - Whoever entered the scene stays in frame until he leaves (R5b).
7. **Cinematic** (E31, 2026-12-09): moving camera, tracking, not "old album" stills; an establishing shot per location; match cuts and sound bridges; listener reactions and inserts (about 25–35 % dialogue, 35–45 % reactions/actions, 20–30 % inserts).
8. **Simple clips** (2026-12-09): one action per clip, static or slow camera, no orbit.
9. Stairs: a high camera reads as going DOWN → low camera looking up (S15).
10. Never "from the doorway" / "through the door" as a camera position (Veo sweeps a door frame across the lens). Write "Static camera, locked-off medium close-up, clear view".
11. Never crop a wide frame to zoom (soft): make a new chest-up keyframe. The owner is not comfortable with a digital zoom on a still. Hold-then-zoom reads as "stuck, then zoom": one continuous zoom.
12. No static shot longer than 3–4 s under narration; use the best 2.5–4 s of each clip; establishing wides 5–6 s.

## E. Action and movement

- **ACTION TIMELINE** (2026-12-09): for every shot, every visible person's head, eyes, mouth, hands and body, plus props, background and camera, second by second, written into the Flow prompt, ending with "Everything else in the frame stays still." No gesture without a story reason. Owner: "You should give each and every action, otherwise it will display unnecessary action" and "mention each and every moment of character and also what not to do".
- A speaker turns his head and LOOKS at the person he addresses; write the turn and the side. "Keeping his head turned to her, he says…" + "his head does not turn back".
- Listeners: no nod, no head shake, mouth closed, hands down and still. A non-speaker's hand near his face makes Veo put the line in his mouth. Every dialogue clip needs a visible listener reaction (S15 pilot3).
- **Tears** (repeated): never "tap water". Working wording: "eyes wet and glistening along the lower lids, cheeks dry". Never write "tear drop", "tear slides/runs/rolls", "glassy", "red-rimmed", "eyes stay open". For red eyes: "faint redness at the rims".
- **Sorrow stare:** "eyelids relaxed and slightly lowered, brows drawn up in the middle… He does not blink." The owner rejected too much blinking (2026-12-09).
- **Shock/surprise:** no cartoon wide eyes or open mouth; write "calm and quietly worried: brows slightly drawn together, lips closed". Surprise = a slow head turn and sad eyes.
- No over-acting, but reactions must be FAST and visible (rushes in, chest heaving, worry on the face) (2026-12-09).
- Crying close-up without speech: "His lips stay pressed together and his mouth stays closed the whole time; his jaw does not move" (owner 2026-12-09: "no need to open mouth").
- Sad lines: "face stays sad and serious, brows drawn together"; no smiling or laughing.
- Body positions stay as they are (seated/standing) for a whole scene until the story event that changes them. S16: people who interact physically sit next to each other; only Karthik stands to scold.
- **No touch between characters** (2026-12-09): no hugging, no arm round the shoulder; friendship = look, smile, nod, side by side. An unrelated man and woman never look like a couple (gap 1–3 m, no face-to-face romantic close-ups).
- No namaste / joined palms. Apology = upright, head level, hand on chest; never bowing to a person (S15 K10).
- Characters ENTER by walking in; nobody pops in at frame 1. Never appear from BEHIND a door leaf: walk through the middle of the open doorway in full view (B10).
- Walking: START and END far apart (otherwise walking in place); speed words, never "slow/gentle/smooth".
- An action must be SEEN before its sound: before → contact → after (S09 accident).
- Every action passes "would a real person do this?" (S15 lift tape). A character never says what he cannot know yet.

## F. Veo / Google Flow prompt rules

**Keyframes (Nano Banana, 0 credits)**
- Put the picture in the keyframes: positions, gaps, direction, doors, props, text-free surfaces.
- All mouths closed in every keyframe.
- Remove the sparkle and "AI" badge (`keyframe_clean.py`) before upload; upload as JPEG q95; unique upload names per version; references by absolute file path.
- Never reuse a rejected image or a frame of a rejected clip (reject guard).
- The END pose must follow naturally from the START.
- Two-person edits: name people by clothes and side, add "do not swap the two men". Wide-shot edits: "this is a WIDE shot, do not zoom, nobody moves".

**Clip prompts (template from FLOW_PROMPT_LIBRARY, 2026-12-07)**
```
Static camera, eye level, one continuous shot, no jump cuts.
[ACTION] <person by look + screen side> <one action, direction, speed>.
[SPEECH] <person by look + side> says in a <voice>: <Tamil line>.   (colon, no quotes)
[OTHERS] <every other visible person>: positive silent action, lips closed.
[FIXED] <door/object states, positive>.
[END] At the end: <each person's position and pose = END frame>.
He says only this line, then stays silent. No other voices.
Ambient noise: <only what the frame shows>.
SFX: <...>.
Avoid: subtitles, on-screen text, music.     (objects/looks only)
@Chip1 @Chip2                                (every visible person, Omni)
```
- Every person named by LOOK + SCREEN SIDE, the same words in every clip; a name alone means nothing to the model.
- One speaker, one moment per clip.
- Never name an unwanted ACTION, not even under "Avoid:" (Flow has no negative field) (B1). State the wanted fixed state positively.
- Omni: "One continuous shot, no jump cuts"; the speech lock; a chip for every visible person; no "…" inside a Tamil line; "says the whole line in one breath without pauses"; one sentence per clip (the next clip starts from the last frame); clip length = recorded line × 1.25 + ≥ 1 s spare; run Omni only on accounts with ≥ 30 credits.
- A 1 s action lead (Veo cuts the first word at frame 0); a lead "hmm" must never be audible in the film.
- Veo animates mostly the middle; use the first ~5 s of a held reaction (details drift after ~6 s).
- Sudden events (jolt, crash, light failure) are made in the edit; Veo only animates states (S14).
- `flow_prompt_lint.py` must pass (rules S20–S27, L1–L5).

**Workflow preferences**
- Build the script and production bible WITH ChatGPT, scene by scene (2026-12-09); ChatGPT gives short reviews. ChatGPT/Gemini give advice only; Claude decides.
- Parallel across accounts; ≤ 3 clips per account per run; 60–90 s between submits; max 2 chains per PC; stop an account that shows "unusual activity" for the day.
- Videos outside 19:30–22:30 IST (free-tier peak block). Read the real credit balance; log every take.
- Credits are not the limit; never cut a shot the story needs (2026-12-05). But no waste: one test clip per new shot type.
- Before saying "wait until tomorrow", check every account that holds the characters.
- 2026-12-09: first clips one by one, then grouped videos per scene; every review clip goes to Telegram.

## G. Audio, lighting and visual rules

**Sound**
- No music. Only wordless human humming nasheed, no instruments.
- A nasheed bed under the whole film, chosen by emotion (2026-12-06); sidechain-ducked about 8 dB under speech; silence under anger/shouting.
- Real recorded foley only, each sound tied to a visible event (±0.05 s). No synth whooshes, hiss or cartoon SFX.
- `Ambient noise:` = only what the frame shows (S13: no sea waves when no sea is in frame).
- Veo's own music/SFX are never kept.
- Loudness: dialogue −16 to −17 LUFS, SFX sections about −18 LUFS, peak ≤ −1.5 dB; measure per section (a siren once hit −5 LUFS).
- Gaps between lines ≤ 0.3 s; no silences ≥ 0.6 s; no audible "hmm" lead.
- S16 specifics: walkie = PTT squelch + light static; hospital beep = a real heart-monitor recording at normal speed; an audible bike indicator tick.

**Voice**
- Voice CLARITY first (2026-12-09). Owner-voice cloning STOPPED (2026-12-09 21:05): use Flow character voices, or lines the owner records himself.
- Never pitch-shift a voice to fake "bold" or a different person. Police/older men = a naturally deep TTS voice (~150 Hz).
- Narrator: normal spoken Tamil, a little fast (about 3 words/s), Gemini TTS voice "Knox".
- Each character's lines = one take with one fixed direction; the take in the film = the take the owner approved.

**Lighting and colour**
- Bright, cinematic. Hospital: all LED panels on, cool white; never a dark room.
- Never "warm light", "torch", flames; LED or moonlight.
- Police scene: orange sodium streetlights (2026-12-09; see conflict K18).
- EP001: cold/pale while thirsty → warm golden when the water arrives.
- No cartoon, Pixar or childish look. "3D realistic" = photoreal camera depth (2026-11-25).
- No text of any language in the picture (2026-12-04), except the hadith card (EN + TA + HI) and the English end card. No burned subtitles, T-shirt text or mirrored text.
- 9:16 safe zones: keep the bottom ~20 % and right ~15 % clear.

**Pace**
- Busy speech 1.10–1.12x; flashback narration 1.0x.
- Establishing shots and human motion ≤ 1.3x (S15: 2.6–3.3x fast-forward rejected).
- Speeding up to remove lag is allowed (2026-12-06).

## H. Religious and content restrictions

- Hadith: Muttafaq ʿalayh only (in BOTH Bukhari and Muslim, connected chain); no muʿallaq. Check order: sunnah.com + a published Tamil translation → onlinepj → TNTJ → rejection check. If PJ or TNTJ reject it, or they disagree, drop it and tell the owner.
- Hadith wording STRICT (2026-11-30): only small language adjustments; no added words ("தம்பி"), no added hook lines; translator brackets are never spoken as hadith.
- Every visual detail must come from the narrations too (S01: a tree, not a rock).
- EVERY film ends with the hadith. The story resolves BEFORE the hadith card.
- Never depict the Prophet ﷺ, the Companions, angels, Allah, Paradise, Hell or the unseen. A flashback imam is shown from behind. Avoid the word "Allah" in Veo prompts.
- No character voices a false or harsh Islamic ruling (e.g. "giving blood breaks the fast").
- Tamil Muslim usage: "அல்லாஹ்வின் பொருத்தம்", "உவமை". No death words. Add natural Islamic phrases (இன்ஷா அல்லாஹ் etc.) for owner OK.
- Concept: how Islam benefits personal and public life NOW, not only the hereafter. A Muslim practises one teaching, a non-Muslim sees the benefit and asks "why?", and a 1400-year-old teaching solves a MODERN problem. Never a lecture. Hadiths about mercy to all people.
- When the owner removes a topic (e.g. "no marriage"), grep the whole script and remove every image AND line with it (E18).
- No crowds or background people; accidents shown only by aftermath (no crash, no blood); nothing that can read as anatomical.
- Women modest. The S16 mother's face is allowed (2026-12-09); ask before showing any other woman's face.
- Human religious review before publishing (EP001, STUDIO_SYSTEM).

## I. Corrections the owner made repeatedly

| Complaint | When |
|---|---|
| Positions/sides changing, no continuity | EP002, EP003, S09, S12, S15 (v2 twice, v7), S16 hospital, S16 group 2 (2026-12-09 ×4, 2026-12-10 ×2) |
| Imran's (owner's) face changing | 2026-12-09, 2026-12-10 ×3 |
| Tears like tap water | S13 ×2, S16 (2026-12-09: "Are you capturing all kind of bugs I mention?") |
| Unnecessary actions/gestures with no reason | S13 v20, S15, S16 v1, 2026-12-09 ×2 |
| Doors: opening by themselves, handle on the wrong side, person coming from behind the leaf | S15 v5/v6/v7, S16 T4 ×3, S16 R12/R13 |
| People too far apart / wrong scale | S15 v3, v7 |
| Sent without checking (not matching the script, lag, gaps) | EP002, S08, S09, S13 v4, S15 film 2, 2026-12-10 |
| Started work without an OK on the script | 2026-12-02 ×2 |
| Slow pace / lag | EP002, ASMR pilots, S12, S16 (20 % speed-ups ×3) |
| Old-looking or dark buildings | 2026-12-09 |
| Reused clips not re-checked after a rule changed | S15 v6 |
| Questions asked only in the background | 2026-12-10 ×2 |
| Heavy work not moved to the second PC | 2026-12-10 (repeated) |
| Images generated as a blind batch | 2026-12-10 |

## J. Project-specific rules (by episode)

- **S15 "Good Word" (published; the template):** corridor — rider LEFT, neighbour RIGHT; doors open into the flats; the neighbour's door is identical to the customer's and directly opposite; towel and water tumbler; lift sign ON the lift doors; "6" painted on the stairs; the customer takes the parcel inside (never hands it back); 46 s target.
- **S16 "Two Nights" (in production):** hospital per `HOSPITAL_LAYOUT.md`; living room — Vinod in the armchair at 90° (side view), Karthik and Imran side by side on the sofa (Karthik left, Imran right); no drink at the welcome (R5); R11 line "1400 வருஷ பழைய ரூல்ஸை உன்னோடவே வச்சுக்க!"; R13a Imran stands and leaves the frame on the camera's right, R13b sound only; teaser order walkie → siren → bike → wake-up, no police voice, intro 1.2x.
- **S13 "Good Deeds":** Kareem LEFT seated, Yusuf RIGHT kneeling; Yusuf works in the fire department; the bottle is put down once; beach search among stalls on dry sand, never at the water's edge; a mosque elder in Islamic dress.
- **S12 "One Life":** T-shirt "BE KIND / TO / OTHERS" at a three-quarter angle; no dressing on the arm; at reception she is LEFT and he is RIGHT, about 3 ft apart; he pushes ONE leaf of the operation-theatre door once and walks in.
- **EP003 lift (dropped):** rectangular silver cabin; lobby order Sameer L, Irfan M, Arshad R.
- **EP001, S01–S06:** the hadith man from behind / top-down; from S01 on, the ordinary man of a hadith may show a real face.
- **ILM product promos (a separate project, not merged):** no characters; motion graphics, Kokoro voice-over, a new format and palette for every video.

## K. Conflicting, unclear or missing rules

**Conflicts** (latest known state after the arrow):
1. Max 2 people per shot / singles preferred for speech (playbook A6, ERROR B3) vs all present people in frame, no singles (E31, S16) → S16 follows the second; not confirmed for all films.
2. "Never name an unwanted action, even under Avoid" (B1) vs the Avoid lines in FLOW_SITUATION_RULES ("blinking, wide eyes, open mouth, hands on face") and the owner's "mention what not to do" (2026-12-09).
3. "60–130 words, motion only, no face descriptions" vs a per-second action timeline + the "EXACT face" sentence.
4. Dialogue in quotes (FLOW_PROMPT_STANDARD) vs colon form (FLOW_PROMPT_LIBRARY, which says it wins).
5. Tears: "one small tear already on the cheek" (S13) → "at most one thin slow tear" (skill, 2026-12-09) → latest "cheeks dry, no tear drop". The skill line with "glassy red-rimmed" is outdated.
6. Edit chains (gate G9) vs "do original images" (2026-12-10; long chains drift) → latest: build from the master + the owner's photos; other singles of a person = edits of one base single.
7. Doors: "nobody walks through a doorway on screen" (B4) → "he OPENS the door and enters" (2026-12-09) → S16 R13 "no door shot, sound only" (2026-12-10).
8. Camera: "simple, static or slow" (2026-12-09 morning) vs "cinematic moving camera, tracking" (2026-12-09 evening, E31).
9. "1400": wanted in the closing line (2026-12-08) → removed as mispronounced (2026-12-09) → wanted again in R11 (2026-12-10). How to make Flow pronounce the number is unsolved.
10. Lip-sync: narrated with no faces (2026-11-29) → real faces required (2026-11-29 night) → no lip-sync needed (S08, 2026-12-01) → visible speaking faces required (S13, 2026-12-04). Latest = speaking faces.
11. Length: 30–35 s → 30–40 s → 35–65 s (skill) → S13 accepted at 3:20. No written target for S16.
12. Nasheed: a bed under the whole film (2026-12-06) vs off at the party, only on emotional beats (skill, 2026-12-08) vs the STUDIO_SYSTEM draft (no humming). The project CLAUDE.md still says "no humans, Valluvar voice" (outdated).
13. Ambience: "no noise beds, true silence" (2026-11-13, product videos) vs "one ambience bed per location" (2026-12-04) and "real environment sound" (S12).
14. Review: the owner reviews himself, no ChatGPT/Gemini review loops (2026-12-02) vs ChatGPT director review, prompt check and an AI judge in the QA gate (2026-11-28, 2026-12-09, 2026-12-10). Latest = the 2026-12-10 gate.
15. Sending: one complete film only, never samples vs send clips one by one / in groups (2026-12-09).
16. Narrator language: formal Tamil (2026-11-24) → plain written (S11) → normal spoken (S13). Latest = spoken.
17. Narrator voice: voice D (Aarav → Grayson) / Valluvar / Knox. Latest = Knox.
18. Lighting: sodium/amber streetlights rejected (2026-12-04, fire risk) vs orange sodium wanted for the police shot (2026-12-09).
19. Flashback faces: from behind only vs the ordinary man of a hadith may show a face (S01) vs "flashbacks need faces" (S13 v19).
20. Reply language: MISTAKES_LIBRARY §10 says "English + Reminders" (outdated) → now Tamil, no Reminders list.

**Outdated file:** `GROUP2_LAYOUT.md` still puts Imran in a separate armchair; it was not updated after the sofa change (REV3/REV7 in `GROUP2_SCRIPT_REV2.md`).

**Not fully checked:**
- Chat sessions before 2026-12-09 were not re-read in full; November rules come only from what was saved in memory and the repo files.
- The last 48 lines of the memory index did not load (the video notes themselves were read directly).
- `CINEMATIC_GUIDE_ta.md`, `00_MEMORY.md`, the S16 action-timeline template and production bible were not fully read.
