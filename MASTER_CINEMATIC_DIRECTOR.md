# MASTER CINEMATIC DIRECTOR — the one rule file for every cinematic film

Version 1, 2026-12-10. Built by Claude from RULES_AUDIT_2026-12-10.md and the source rule files, after a 6-round review with ChatGPT (transcript: `docs/studio/chatgpt_rules/`), on the owner's order: "make conversation directly with ChatGPT and take your final decision".

**Every model reads this file FIRST, before any script, keyframe, prompt, clip or edit.** The older files (ERROR_LOG, MISTAKES_LIBRARY, FLOW_SITUATION_RULES, KEYFRAME_GATE, FLOW_PROMPT_LIBRARY, FLOW_PROMPT_STANDARD, FLOW_VEO_PLAYBOOK, VEO_DIALOGUE_PLAYBOOK) remain as **evidence and detail**. Where they disagree with this file, this file wins (§2).

**Companion (same authority): `MASTER_APPENDIX_A_ALL_FILMS.md`** — the lessons of ALL films EP001…S16 (708-issue inventory `ISSUE_INVENTORY.md`, coverage `COVERAGE_MATRIX_2026-12-10.md`) and the director-control rules A13 (entry/exit state, targeted QA, take selection, provenance). Read it right after this file.

---

## 1. Purpose and scope
Tamil (plus EN/HI dub) Islamic story films, 9:16, realistic animation: Google Flow Nano Banana keyframes, Veo 3.1 Lite / Omni Flash 1.2 clips, local voice + nasheed + foley. ILM product promos are a separate project and do NOT use this file.

## 2. Rule authority and conflict hierarchy
1. The owner's newest explicit order (dated).
2. The approved episode file (script / production bible / LAYOUT / REV notes) for that episode only.
3. Tested studio rules (OURS: ERROR_LOG, FLOW_SITUATION_RULES, MISTAKES_LIBRARY).
4. Official Google guidance (FLOW_PROMPT_LIBRARY OFFICIAL rows).
5. Vendor or untested advice (lowest).

- An older rule never silently overrides a newer approved one. A shot-specific exception (e.g. S16 R13 door) is NOT a universal rule.
- **Every exception is scoped:** it names its episode, scene and shot, its status (active/expired) and the general rule it overrides. Without a scope it is not an exception.
- **New owner correction → same day:** (1) add it to the right section here with its date, (2) add the row to ERROR_LOG / MISTAKES_LIBRARY / FLOW_SITUATION_RULES, (3) if the new rule replaces an old line here, strike the old line and write "superseded YYYY-MM-DD" (§19 register), (4) one line in the skill, (5) re-check every clip already in the cut against the new rule (ERROR B6), (6) write one line in §21 (correction log) with the files updated — the correction is not done until that line exists.

## 3. Non-negotiable constraints (owner + religion)
- **Owner face:** every positive young Muslim man = the owner's face, made ONLY from his real photos (`assets/cast/owner_hero/owner_portrait.jpg` + `owner_full_1.jpg`) as the FIRST refs of every keyframe with "the EXACT face of the man in the uploaded photos". Never an AI frame as his face source. Never for a negative role. Face-swap post-processing is REJECTED (2026-12-10). Hair = his own natural medium-thick hair, never fade/undercut. No wedding / new-costume scenes for him.
- **Religion:** hadith Muttafaq ʿalayh only, wording strict (published Tamil translation, small language tweaks only), PJ + TNTJ + rejection check, Arabic of all parallel narrations checked, recorded in RESEARCH_SHEET.md + spec `verified`. Quran card = Jan Trust exact text, NFC-normalised match. Every film ends with the hadith; the story resolves BEFORE the hadith card. Never depict the Prophet ﷺ, Companions, angels, Allah, Paradise, Hell, the unseen. No false/harsh ruling in any mouth. Human religious review before publishing.
- **Modesty:** Muslim women — sleeves to the wrists, hijab snug over head, ears, neck, upper chest. Other women's faces need the owner's OK (S16 mother allowed). No bindi. No touching between characters (no hug, no arm round the shoulder). Unrelated man and woman never look like a couple.
- **No music, no instruments.** Wordless human humming only, on emotional beats (2026-12-08).
- **No unnecessary action:** every movement has a story reason; everything else stays still.
- **Cast:** adults only ("young adult, 18"); max 4 characters per film; no crowds or background people.
- **No text in the picture** of any language, except the 3-language hadith card and the English end card.
- **Modern, bright locations** by default; never old lodge-type buildings or dark rooms.

## 4. Project and episode overrides
- Each episode keeps `episodes/<EP>/<ver>/` LAYOUT files + script/REV notes. These override §5–§16 for that episode only, and must be kept current (a LAYOUT that disagrees with the latest REV note is a FAIL; e.g. S16 `GROUP2_LAYOUT.md` still shows Imran in an armchair — superseded by REV3/REV7: Karthik + Imran side by side on the sofa, Vinod in the armchair at 90°).
- Current episode exceptions (S16): R13 departure = sound only (no door shot); R11 line includes "1400" (written ஆயிரத்து நானூறு); teaser order walkie → siren → bike → wake, no police voice; police scene = orange sodium streetlights.

## 5. Shot planning workflow (order is fixed)
1. Full script table (# | time | picture | speaker | line | source) → explicit owner OK on that version.
2. Director breakdown built with ChatGPT scene by scene: attachment beat in 0–10 s, establishing shot per location, coverage per line (speaker + listener reaction + insert), one action per clip, silent-film test.
3. LAYOUT file + 2 bright masters (reverse angles) per location; a reverse master before any POV/OTS from a character; one front + one reverse master per seat in a seated scene; a 3-person master when 3 sit together.
4. Character refs (owner face from his photos; others one ref each, plain background, standing next to a door for scale).
5. **Shot card (§6) for every shot**, filled by Claude BEFORE the keyframe, only from the approved script, LAYOUT and REV notes. A field those do not answer is written "ASK" and goes to the owner as a question; never invented. The owner sees the cards next to the keyframes on the review page.
6. 0-credit animatic (keyframes + TTS) → owner OK (2026-12-10).
7. Keyframes one at a time, each checked (§12) before the next. Owner OK on the sheet (artifact page with per-item comments).
8. Prompts shown with their START/END frames → owner OK → ONE test clip per new shot type → batch.
9. QA gate (§17) → Telegram/review page → owner OK → publish.

## 6. Shot card (mandatory before any keyframe)
```
SHOT ID / VERSION:
EPISODE / SCENE / LOCATION (master file):
STORY PURPOSE (why this shot exists):
SHOT DESIGN: framing, angle, camera move, lens/look, duration (A13.3)
EDIT IN/OUT: seconds planned for use + handles; usable action end point (A2.1)
SCRIPT LINE / SPEAKER (or none):
MODEL / CLIP LENGTH (Veo 4/6/8 s; Omni 3–10 s = line x 1.25 + 1 s):
START STATE ID / START IMAGE:
END STATE ID / END IMAGE:
CHARACTERS (each):
  - visual tag (clothes + screen side), ref files
  - own side + screen side, position, posture, facing
  - face / eyes / mouth / head state
  - hands and arms; prop in EACH hand
LOCATION / GEOGRAPHY:
  - doors: owner, screen side, hinge side, handle side, state
  - furniture and objects with positions; background content
CAMERA: shot size, height, angle, position/axis, movement, 180° side, faces visible
ACTION TIMELINE: 0–1 s … to clip end — every visible person (head, eyes, mouth, hands, body), props, background, camera
FIXED THROUGHOUT (positive states):
AVOID (allowed terms only, §13):
END STATE: every person's position/pose/gaze/mouth; every prop's holder/hand/place; doors; camera
NEXT SHOT: next START state ID; exact END frame reused; approved transition if any
QA QUESTIONS: 5–8 yes/no checks for the targeted Gemini judge (A13.6)
PROVENANCE (after pick): prompt version, START/END md5, model, account/project, take no., reason picked (A13.8)
```
START STATE / END STATE above = the ENTRY / EXIT STATE of A13.2.

## 7. Character identity and continuity locks
- Refs: owner face = his 2 photos first; other characters = their one approved ref; a person ref never brings its background (LOCK sentence: "the location is exactly the master plate; the other refs are only for face, body and clothes").
- One continuity line per person (clothes, wetness, footwear, plaster side…) written once and pasted UNCHANGED into every frame and prompt; footwear named every frame.
- OTS with two people: give only the facing actor's face ref; describe the back-of-head person by hair/clothes; "do not swap the two men".
- Keep an approved character take (face + voice) in its account/project; never re-make it only for a background.
- Scale: head below door top; wide shots person ≥ 2/3 frame height, singles ≥ 60 %; five natural fingers.

## 8. Location, layout, props and door states
- Every frame matches its location master: same walls on the same sides, same doors (colour, hinge, handle), same furniture, same light. Keep the master's camera axis.
- **Doors:** hinge on one edge, lever handle on the free edge, handles on both faces; write hinge + handle side in every door keyframe; START and END agree; name each door by screen side + owner + state. Doors the story needs stay in the picture (closed if they must not move). Visible door-opening/entry is allowed when the story needs it, using the tested method (START closed door made from the END keyframe; END person inside, hands away from the door); otherwise prefer a cut on a door sound. Nobody appears from behind a door leaf.
- **Props:** colour + owner + hand + final place in every frame; a prop ledger per shot; put down once; a prop leaving a body stays visible; hand-offs with faces; refusal = hands on own body + "clear empty gap of 30–40 cm, fingers never touch the glass"; liquids/pours/falls shown by before/after + sound, not animated.
- Words: "modern LED flashlight, cool white beam" — never "torch" or "warm light"; no "rain" in indoor prompts; wet people keep eyes level indoors.
- Vehicles: India RHD, driver uses the right door; same side of damage; running vehicles with tracking camera, same position across shots; state the travel direction on screen.

## 9. Camera and composition
- Continuity chain: inside one location START(n) = the exact END(n-1); only a new LOCATION starts fresh — a cut or a new angle is NOT a reset (G9). New angles of the same moment = new keyframes made from the location master/seat master and the base single, then checked against the previous END.
- 180°: one side map per scene in every prompt ("SCREEN SIDES (same as the wide shot)…"); OTS foreground keeps his wide-shot side.
- Left/right always written twice: "his own left, the right side of the frame".
- Distance: talking/handing people < 1 m; OTS waist-up; wide knee-up (~2.5 m camera). Never "same camera as" a far master.
- Dialogue coverage: two-shot / OTS with BOTH faces; no singles unless a solo scene or owner-approved; all present people in frame in a seated group scene; two people on one sofa = front two-shot, never OTS. Whoever entered stays in frame until he leaves.
- Film level = cinematic (establishing shots, tracking, match cuts, sound bridges, reactions + inserts). Clip level = one action, static or slow camera when that is more reliable; no orbit.
- Never "from the doorway / through the door" as camera position; never crop a wide to zoom (make a new chest-up keyframe); one continuous zoom, never hold-then-zoom.
- Lengths: under narration 2.5–4 s per shot (max 3–4 s static); silent held reactions may run up to the first ~5 s of a clip; establishing wides 5–6 s.
- 9:16 safe zones: bottom ~20 %, right ~15 % clear; eyes in the upper-middle third.

## 10. Action timeline and motion locks
- Every visible person's head, eyes, mouth, hands, body + props + background + camera, per second; the prompt ends "Everything else in the frame stays still."
- Speaker turns his head to the listener (direction written) and keeps it there ("his head does not turn back").
- Listeners: lips closed, hands down and still, no nod/shake; a visible listener reaction where the story needs one.
- Crying/sorrow: "eyes wet and glistening along the lower lids, cheeks dry" — no drops, no running tears; red eyes = "faint redness at the rims"; stare = "eyelids relaxed and slightly lowered, brows drawn up in the middle… He does not blink."
- Worry/shock: "calm and quietly worried: brows slightly drawn together, lips closed"; surprise = slow head turn + sad eyes; sad lines "face stays sad and serious, brows drawn together".
- Silent crying close-up: "lips stay pressed together, mouth closed the whole time; jaw does not move".
- Reactions are fast and visible, never over-acted. Body positions (seated/standing) hold until the story event changes them.
- No namaste, no bowing; apology = upright, hand on chest. Characters enter by walking in. Walking: START and END far apart, speed words (never slow/gentle/smooth). An action is seen before its sound. Every action passes "would a real person do this?".

## 11. Keyframe creation and editing
- Picture details live in the keyframes; all mouths closed; sparkle/badge cleaned (keyframe_clean.py); JPEG q95; unique upload names per version; refs by absolute path.
- END is made by editing its START ("keep EVERYTHING else exactly… change only: …"); singles of one person = edits of one checked base single; never long drifting chains, never an unchecked or rejected image as a ref (reject guard).
- One image at a time per account; check it (§12) before generating the next. Wide edits: "this is a WIDE shot, do not zoom, nobody moves".

## 12. START → END → NEXT START gate (look at the images, every pair)
1. Identity: same face (ArcFace vs owner photo for the owner face), hair, clothes, footwear.
2. Position: every person's own side + screen side matches the LAYOUT and the plan.
3. Pose: posture, head direction, gaze, mouth state progress plausibly.
4. Hands and props: correct object in each hand; nothing duplicated, vanished or transferred.
5. Doors and geography: hinge, handle, state, walls, furniture, camera axis consistent with the master.
6. Camera: shot size, angle, screen direction, 180° side as planned.
7. Action result: END shows the planned result and nothing extra.
8. Next START = the exact approved END of the previous continuous shot (print the END(n-1) | START(n) strip).
Each pair's result (PASS/FAIL per check, with the strip image) is written to the episode gate file BEFORE the clip is generated; a FAIL or an empty row blocks generation. Checks are done on the images, never from memory.
Also before generation: camera axis + shot size vs the location master (A6.5), lighting continuity vs adjacent shots (A10.5), feasibility of START→END in the clip length (A2.2).
Plus KEYFRAME_GATE G1–G24 (text, watermark, extra people, scale, distance, sides strip).

## 13. Flow / Veo / Omni prompt construction
Template (no angle brackets in prompts or docs sent to ChatGPT):
```
Static camera, eye level, one continuous shot, no jump cuts.            (or one named camera move)
SCREEN SIDES (same as the wide shot): [who is LEFT / RIGHT].
[ACTION per second] [person by clothes + screen side] [one action, direction, speed].
[SPEECH] The [person by clothes + side] says in a [voice]: [Tamil line]   (colon, no quotes)
[OTHERS] [each other visible person]: [positive silent action], lips closed, hands still.
[FIXED] [doors/objects by side + owner + state, positive].
[END] At the end: [every person's position and pose = END frame].
He says only this line, then stays silent. No other voices.
Everything else in the frame stays still.
Ambient noise: [only what the frame shows].
SFX: [event sounds].
Avoid: subtitles, on-screen text, music[, tested micro-movement terms].
@[chip for every visible person] (Omni)
```
- **Avoid line:** object/look words always allowed; character micro-movement terms allowed ONLY when tested (FLOW_SITUATION_RULES rows 4, 5, 34, 38, 41: blinking, wide eyes, open mouth, parted lips, lip movement, hands on face) AND paired with a positive lock in the prompt. NEVER prop/event actions (doors opening, lift moving, glass falling) — state the fixed state positively instead (ERROR B1).
- The prompt complements and never contradicts the frames/refs (Google P5).
- Length: identity, clothes, room and light are NOT re-described (they are in the keyframes); the action timeline is required. Aim 60–130 words; exceeding it for the timeline is allowed, re-description is not.
- Speech: one speaker per clip; Veo lines under 5 s of speech; Omni one sentence per clip, no "…", "in one breath without pauses", LEN = line × 1.25 + ≥ 1 s; numbers written as Tamil words and checked per take; 1 s action lead; Omni only on accounts with ≥ 30 cr; voices (`@Voice`) work only in Ingredients mode.
- Model facts: Veo 3.1 Lite 4/6/8 s (start or start+end); Omni Flash 1.2 3–10 s free; Omni adds cuts unless "one continuous shot, no jump cuts"; timestamp beats are official for Veo but untested by us for one-shot timing.
- Events (jolt, crash, fall, light failure) are made in the edit; Veo animates states. Use the stable middle; held reactions first ~5 s.
- Lint: `tools/flow_prompt_lint.py` PASS before showing the prompt.

## 14. Situation-specific tested fixes
Before writing any prompt, find every situation of the shot in `FLOW_SITUATION_RULES.md` (rows 1–48) and use its "Write" wording. A new defect = a new row there + lint rule if detectable from words.

## 15. Sound, voice, lighting and pace
- Humming nasheed only on emotional beats; gatherings/party = real ambience (talk, laughter, clinks); silence under anger/shouting; sidechain duck ~8 dB under speech.
- Real recorded foley tied to visible events (±0.05 s); real location ambience matching the frame; no synth whoosh/hiss/cartoon SFX; Veo music/SFX never kept.
- Loudness: dialogue −16 to −17 LUFS, SFX sections ~−18, peak ≤ −1.5 dB, measured per section. Gaps ≤ 0.3 s; no silence ≥ 0.6 s; no audible "hmm".
- Voice clarity first; Flow character voices or owner-recorded lines (clone work stopped 2026-12-09); never pitch-shift; older men/police = naturally deep voice; narrator = Gemini Knox, normal spoken Tamil, ~3 words/s; one take per character with one direction; film take = approved take.
- Light: bright, cinematic; LED/cool white indoors; no flames/torch/warm-light words; orange sodium only for the S16 police scene.
- Pace: busy speech 1.10–1.12x, flashback narration 1.0x, human motion ≤ 1.3x, speed-up to remove lag allowed.

## 16. Religious and visual QA
Hadith checks of §3 recorded; zoom every frame for text, badge, bindi, extra people, modesty (neck/forearms), touch between characters, anatomical shapes, mirrored text.

## 17. Clip and film final QA (2026-12-10 ORDER — nothing is sent before it passes)
Script diff + word gaps (WhisperX; Gemini listen for Tamil words), lip offset (SyncNet), face identity (ArcFace ≥ 0.6 vs owner photo; full-size frames during speech), freeze/black (ffmpeg), AI judge against the shot card's action timeline, 4 fps frame sheet by Claude (extra people, morphs, gestures, door states, props, sparkle corner), loudness per section, both streams start ≈ 0 and match length. Runs on the Hassan PC. Gemini judge in targeted-question mode (A13.6; UNCERTAIN is not PASS); takes scored against the ORIGINAL shot card, best compliant take wins (A13.5); final judge on the assembled exported film (A13.7, A10.2–A10.6).

## 18. Owner approval and delivery
Reviews = artifact page (images + ok/change per item), Telegram note with the link; review clips one by one or by scene group; publication only of the complete approved film, after PREPOST_CHECKLIST. Questions = on-screen prompt + Telegram (with the image). Say SAMPLE vs FULL every time.

## 19. Superseded-rule register (do NOT follow these)
| Old rule | Where | Replaced by | Date |
|---|---|---|---|
| Max 2 people per shot / singles preferred for speech | FLOW_PROMPT_LIBRARY A6, ERROR B3, skill §1 | two-shot/OTS with both faces; all present people in a seated group | 2026-12-09 E31 |
| Never any action word in Avoid | FLOW_PROMPT_LIBRARY B1 (absolute form) | §13 Avoid rule (tested micro-movements allowed with a positive lock) | 2026-12-10 |
| Dialogue in quotes | FLOW_PROMPT_STANDARD S7 | colon form | 2026-12-07 |
| One small tear on the cheek / one thin slow tear / glassy red-rimmed | MISTAKES S13, skill 12-09 lines | §10 crying wording | 2026-12-09 |
| Long edit chain for every frame of a location | KEYFRAME_GATE G9 method part | masters + owner photos + base single edits; continuity check still applies | 2026-12-10 |
| Nobody walks through a doorway on screen (universal) | ERROR B4 | §8 door rule | 2026-12-09 |
| Owner-face lock by face-swap | MISTAKES 2026-12-10 entry | real-photo identity only | 2026-12-10 E34 |
| Remove "1400" | 2026-12-09 R11 comment | keep it, written in Tamil words | 2026-12-10 |
| Narrated, no faces, no lip-sync / no lip-sync needed | memory 11-29, S08 12-01 | speaking faces for character dialogue | 2026-12-04 |
| Fixed 30–35 / 30–40 s length | memory 11-25, 11-29 | length per approved episode script | S13 3:20 accepted |
| Nasheed bed under the whole film | memory 12-06 | humming on emotional beats only | 2026-12-08 |
| No ChatGPT/Gemini review | memory 12-02 | 12-10 QA gate + ChatGPT director review | 2026-12-10 |
| Formal / written Tamil narration; voice D / Valluvar narrator | 11-24, S11, project CLAUDE.md | spoken Tamil, Knox | 2026-12-04/08 |
| Flashback people only from behind (universal) | early EP001 rule | ordinary people may show faces; holy figures never | S01 2026-11-29 |
| "No humans" (project CLAUDE.md) | CLAUDE.md hard rules | humans allowed per §3 | 2026-11-25 onward |
| Replies in English + Reminders | MISTAKES §10 | Tamil, no Reminders list | 2026-12-04/06 |

## 20. Sources
RULES_AUDIT_2026-12-10.md (full audit A–K), ERROR_LOG.md, MISTAKES_LIBRARY.md, FLOW_SITUATION_RULES.md, KEYFRAME_GATE.md, FLOW_PROMPT_LIBRARY.md, FLOW_PROMPT_STANDARD.md, FLOW_VEO_PLAYBOOK.md, VEO_DIALOGUE_PLAYBOOK.md, FLOW_WORLD_ISSUES_LIBRARY.md, episode LAYOUT/REV files; ChatGPT review rounds q1–q6 / a1–a6 in docs/studio/chatgpt_rules/.

## 21. Correction log (one line per owner correction after 2026-12-10)
| Date | Owner correction (short) | Section here | Files updated |
|---|---|---|---|
| 2026-12-10 | Master file created from RULES_AUDIT + ChatGPT review (rounds 1–6) | all | MASTER, banners on all source files, skill, CLAUDE.md |
| 2026-12-10 | Heavy jobs (QA gate, ArcFace, SyncNet, Whisper, ffmpeg batches) on the Hassan PC by default | §17 | memory feedback_share_load_hassan, skill |
| 2026-12-10 | Check EVERY image before the next; cross-check with master + LAYOUT + neighbouring shots (beside/opposite, depth, facing, doors, props) | §11, §12 | MISTAKES_LIBRARY, memory feedback_check_each_image, skill |
| 2026-12-10 | Two people side by side on one sofa = front two-shot; never OTS (S16 R8a/R9 rejected) | §9 | MISTAKES_LIBRARY, skill |
| 2026-12-10 | Gaze to the other person written as SCREEN-LEFT/RIGHT + "looks straight into X's eyes" (R8b looked away twice) | §9, §10 | GROUP2_SCRIPT_REV2 |
| 2026-12-10 | No glass ever near Imran; all glasses at the table's left end on Vinod's side (S16 sofa scene) | §8 | GROUP2_SCRIPT_REV2, GROUP2_LAYOUT |
| 2026-12-10 | S16 R13a: Karthik AND Vinod both watch Imran while he walks out | §4 | GROUP2_SCRIPT_REV2 |
| 2026-12-10 | Questions = AskUserQuestion prompt + Telegram, with each image sent one by one to Telegram | §18 | memory feedback_questions_tamil_telegram, skill |
| 2026-12-10 | Owner: master was checked only against S16 → all films covered: 708-issue inventory, Appendix A (ChatGPT rounds 7–9), director-tool research, Gemini judge targeted-question mode | §1, §6, §12, §17, Appendix A | MASTER_APPENDIX_A_ALL_FILMS.md, ISSUE_INVENTORY.md, COVERAGE_MATRIX_2026-12-10.md, research/DIRECTOR_TOOLS_2026-12-10.md, tools/qa/gemini_judge.py |
