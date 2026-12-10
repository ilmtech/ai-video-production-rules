# Master Appendix A — lessons from ALL films (EP001 … S16), generalised

Status: v2 2026-12-10. Built by Claude from the 708-issue inventory (`ISSUE_INVENTORY.md`, every film, not only S16): 260 issues were PARTIAL or MISSING in MASTER_CINEMATIC_DIRECTOR.md v1. Reviewed with ChatGPT in 3 rounds (`chatgpt_rules/q7–q9`, `a7–a9`); Claude decided. Same authority as the master; the master's §19 register still wins over anything older. Each rule names the issue IDs it closes.

Scope tags: [ALL] every film; [SIT] only when the situation appears (also belongs in FLOW_SITUATION_RULES.md); [EP] one episode only.

## A1. Story and script (before any image)
- A1.1 [ALL] Open with emotion in 0–10 s: a person in trouble or a life worth protecting, with one spoken line. (I121, E22)
- A1.2 [ALL] The Islamic act is a visible TURNING POINT: stakes rise before it (check on a beat map), the change follows it; a real cost or sacrifice for someone in visible need. (I381, I387)
- A1.3 [ALL] Every beat has an observable cause → effect; every action has a visible trigger and consequence. No character knows, says or reacts to information not yet received. (I096, I384, I555)
- A1.4 [ALL] Dialogue is naturally spoken Tamil, each line answers the previous one, no phrase or idea used twice, correct address forms (plural for two people), one comfort phrase at its strongest moment, thank-you as a statement. (I451–I455, I489, I696)
- A1.5 [ALL → §3] No death words; nothing against fiqh (e.g. a fasting donor ate before giving blood); Muslim Tamil terms: அல்லாஹ்வின் பொருத்தம் (not திருப்தி), உவமை (not உதாரணம்); hidden charity in modest words ("I helped"). (I454, I443, I385, I488)
- A1.6 [ALL] Every narration beat has its own story picture. Present-day "what if" flashbacks show faces and every narrated action; hadith-era flashbacks never show faces (§3 wins). (I176, I097)
- A1.7 [ALL] Coverage guide (advisory, not quotas): dialogue ~25–40 %, reactions/actions ~35–50 %, inserts/establishing ~15–25 %. Every important exchange has a visible listener reaction, in the same shot or by an edit. (I702, I117, I006)
- A1.8 [ALL] New film = new source text, locations, palette, signature props; check EPISODES.md + video_dead_ends first. (I344, I347, I207)
- A1.9 [ALL] Approved owner wording is immutable; suggestions need approval; removed content must be absent from scripts, prompts AND images (grep). (I103, I674, I707)
- A1.10 [ALL] Story order changed → new shot list, new keyframes/clips only for the changed shots. (I349)

## A2. Planning, files and process
- A2.1 [ALL → §6] The shot card carries the planned EDIT IN/OUT and the usable action end point before generation; keep handles before and after the action so the cut never comes before the action or reaction is readable. (I165, I131)
- A2.2 [ALL] Feasibility: the planned END is reachable from START in the clip length at natural human speed. (I138)
- A2.3 [ALL] Speech limits and clip lengths follow §13 per model; measure the real Tamil delivery (Tamil runs ~30 % longer than English) before a runtime is promised. (I090, I173, I081, I560, I170, I328)
- A2.4 [ALL] New version: keep every liked part exactly; a rejected shot never comes back as a fallback. (I405, I416, I466, I065; supersedes I140)
- A2.5 [SOP files] Rejected → rejected/ before any cleanup; vetted keyframes never overwritten (md5 list); copy a runner before running it, never edit a running script; `ls` every START/END before a sheet or a run. (I026, I027, I308, I200, E24)
- A2.6 [SOP tools] Keyframe prompts in prompts_keys/; clip prompts from tools/build_prompts.py; every prompt traceable to its shot card; a changed keyframe → its clip prompt re-read (every door/object of the new frame). (I300, I204, I099, I186)
- A2.7 [ALL → §12] Count people and objects in every AI edit; one image per distinct beat. (I194, I025)
- A2.8 [ALL] Target 35–65 s, absolute max 90 s, confirmed from measured narration and the final edit; a 0-credit animatic + look/voice test before credits. (I146, 12-10 order)

## A3. People, identity and blocking
- A3.1 [ALL] Nobody appears who was hidden in START; a new person enters by walking in or is visible from frame one. (I133)
- A3.2 [ALL] The speaker's START-frame face is unobstructed, mouth closed and close enough for readable lip-sync, inside §9's two-shot/OTS coverage. (I353, I414)
- A3.3 [ALL] In clip prompts call people by clothes + screen side, never by age or face words. (I134)
- A3.4 [ALL] Zoom-check hands on every ref and keyframe; limb scale between people. (I512, I018)
- A3.5 [ALL] Blocking per shot in the layout: who sits/stands, who moves, where each one looks; a scene floor plan with camera positions for the 180° check. (I297, I657, I662)
- A3.6 [ALL] People who touch or hand over are next to each other at the same height. (I664, I053)
- A3.7 [SIT wide shot] exact cast count, no unplanned entrances, only the assigned line ("EXACTLY N PEOPLE … nobody enters, says ONLY the given line once"); use the first stable seconds. (I111, I472, I473)
- A3.8 [SIT non-dialogue action by one person] isolate him (alone or closer) only when §9 allows, so the model cannot pick the wrong person. (I054)
- A3.9 [§11 method] Eyeline change: END built from START, "Change only this: he looks to the RIGHT (frame right)". (I666)
- A3.10 [SIT group into lift/car] elliptical cut instead of a group-entry clip; reveal groups from a closer framing. (I155, I158)
- A3.11 [ALL] A detail that fails twice is hidden by framing, body or crop instead of a third regeneration. (I374, I375)

## A4. Props and costume
- A4.1 [ALL] Check every costume and prop against every story beat (towel → no raincoat/helmet, wet hair). (I059)
- A4.2 [ALL] A hand holding a prop (phone, glass) lowers/puts it down before speech, or that hand stays still; otherwise split the clip. (I060, I171)
- A4.3 [ALL] Every prop has an explicit owner, hand, movement, transfer and final place, with an active verb ("drinks", "wipes his face"), never "holds". (I547, I545)
- A4.4 [SIT] count matters → "only one glass"; object near mouth → "a hand's width (15 cm) in front of his mouth, NOT touching his lips, mouth closed". (I670, I669)
- A4.5 [SIT shake/jolt + §17] "nothing falls, no debris" + 4 fps check. (I126, I164)
- A4.6 [SIT] wet clothes "soaked, clinging"; shirt text must read → three-quarter turn; dressings = neat small cotton ball with tape, side written. (I553, I433, I430, I431)

## A5. Doors and locations
- A5.1 [ALL] No unmotivated door movement, no unexpected doors, no background shapes that read as exits. (I396, I398, I132)
- A5.2 [ALL] Locations show their real purpose; modern premium by default (not hotel, not old lodge). Hospital set-up: "one bed only, no other bed in the room". (I035, I037, I631)
- A5.3 [§8 + SIT weather] Indoor: "no rain indoors, ceiling dry". Outdoor keyframes: sky checked for streaks/beams. (I008, I036)
- A5.4 [SIT] double door → he pushes ONE leaf once and walks straight in; lift → sign on the doors, call panel separate, box slightly off-axis, plain back-wall panels, jolt = crack/shake/red light, no door opening behind. (I397, I505, I129, I127)

## A6. Camera
- A6.1 [ALL] Framing unobstructed and intentional (no foreground objects or door frames crossing); locked-off when motion adds no story value, tracking when it does (§9). (I598)
- A6.2 [ALL] Dialogue uses readable close coverage within §9; no distant talking-while-walking; no blurred frames — faces too close → a proper two-shot. (I011, I409)
- A6.3 [SIT stairs] low camera looking up; no facing-camera climbs. (I497)
- A6.4 [ALL] Digital push-in only from chest-up or closer, max 1.08× (1.10× only after checking the exported 1080×1920 file); never a close-up made from a wide. (I500)
- A6.5 [ALL] Before generation, check camera axis, shot size and lens look against the location master. (ChatGPT a8)

## A7. Action and expression
- A7.1 [ALL] Unrelated gestures (hand to face/beard, head shake) and morphs are prevented in the prompt and trimmed in the edit; story-critical movement is kept. (I004, I586, I456, I457)
- A7.2 [ALL] Eyes go to what the person reacts to. (I393)
- A7.3 [ALL] Write only the wanted action; never name an unwanted action as a limit ("one nod"). Tested micro-movement Avoid terms of §13 stay allowed. (I551)
- A7.4 [ALL] Dua: seated, hands still, no invented gesture; the person stays seated through it. (I014, I055)
- A7.5 [SIT] rushed arrival → "door swings open fast, one quick step in, chest heaving" (or running footsteps on sound only); waking up → "eyelids flutter, confused eyes, fast breath, hoarse cracking voice". (I563, I392, I593)
- A7.6 [ALL] Story-critical actions checked frame by frame at 5 fps; trim or reject. (I564)
- A7.7 [ALL] Performance continuity: compare expression and emotional intensity at every cut; no unexplained emotional reset. (ChatGPT a9)

## A8. Speech, lip-sync and voice
- A8.1 [ALL] 1 s action lead; the first syllable is checked by ear (Gemini + Claude); a clipped syllable = regenerate, never accepted on a recogniser's word. (I091, I092, I119)
- A8.2 [SOP post] After any edit re-derive all later boundaries from the edited file; atrim inside the filter; assert each line length; re-check every line file; check long takes segment by segment for repeats and missing words; a word said twice → start at the second. (I079, I082, I083, I085, I080)
- A8.3 [§17] Tamil: Gemini listens for words, WhisperX for timing, forced alignment against the script; plosives and first/last syllables inspected for lip offset. (I094, I066)
- A8.4 [ALL] Cast voices by character and emotion: adviser = mature, deep, slower; desperate parent = raw fear (cracking, short breath); police/older men = naturally deep (about 150 Hz worked), never pitch-shifted; narrator auditioned on a long line. (I477–I480, I686)
- A8.5 [§17] Dub: sentence by sentence; picture and vocals cut with the same windows and speed; cross-correlation sync check. (I339, I340)
- A8.6 [ALL] Never split one spoken sentence across clips; split only at a sentence boundary. (ScreenWeaver, a9)

## A9. Sound
- A9.1 [ALL] Every visible action has matching real foley (footsteps on every walk); ambience matches the location and ducks under dialogue. (I446, I444)
- A9.2 [ALL] The wordless voice-only humming bed (no instruments) follows the story arc (worry → hope → gratitude, rising at the end), on emotional beats only; a reused humming-only file −12 dB before ducking; two beds by the same artist read as one. (I445, I075, I077)
- A9.3 [ALL] Device/event sounds keep natural timing even when the picture is slowed. (I683, I675)
- A9.4 [SIT tool] Flow clip generation fails on a complex Audio line → one simple sound, retry once; then shorten, delete the failed tile, retry (Flow audio is discarded anyway). (I168, I169)

## A10. Edit and QA
- A10.1 [§15/17] Speech gaps measured from the audio (VAD); the last shot breathes (fade + end card). (I043, I418)
- A10.2 [ALL] Review the complete exported 1080×1920 film as a viewer; verify cause/effect and continuity across every cut (direction, eyelines, props, light) against the shot cards. (I112, I556)
- A10.3 [ALL] Reviewers (ChatGPT/Gemini) flag or suggest wording, never silently alter approved dialogue. (I167)
- A10.4 [§17] Automated scan: black, freeze, duplicate frames, audio clipping; burned text/subtitles at 4 fps → crop or reject. (I435, I437)
- A10.5 [ALL] Lighting continuity: exposure, shadow direction, colour temperature and background brightness compared across adjacent shots. (a9)
- A10.6 [ALL] Negative-space check frame by frame: reflections, shadows, background people, extra fingers, duplicated objects, text. (a9)

## A11. Owner communication
- A11.1 [§5] Ambiguous instruction → restate it in one line and ask before building; "ask before" = explain, ask, wait. (I215, I217, I518)
- A11.2 [ALL] Separate approved, rejected and unresolved items; say what was checked and what was not; a vague positive is not approval. (I227, I224)
- A11.3 [SOP review] Rejected build → ask what failed, then rebuild from the owner's story line by line. (I517, I519)
- A11.4 [ALL] Consolidate questions; never reopen a decided point without new evidence; report blockers at once. (I222, I220)

## A12. Outdated or episode-only items found in the inventory (do not generalise)
- I140 regenerate ALL clips when disliked → superseded by A2.4.
- I341 "Tamil lip-sync unsupported" → superseded: Omni character voices lip-sync Tamil (S16).
- I392 "no running picture" → S12 reception only; the 2026-12-09 order "reactions fast, rush in" is general.
- I033/I037 "royal look" → EP001 only; general = A5.2.
- I399 "woman no hijab" → S12 only; dress per story, modest always.
- I482 Algenib, I338 voice D, I389 written Tamil, I609 faceswap, I106 3D cartoon, I087 no-mouth shots, I337 Veo child voice → §19.
- Character/episode specifics (Imran sofa, Karthik, Kareem, Sameer …) stay in their episode files.

## A13. Director-control rules (from tool research + ChatGPT a9, adopted 2026-12-10)
Sources: Google Research "coherent long-form video generation" (AI co-director, CANVAS, VQQA, 2026-09-24); ScreenWeaver clip planner; TheRightGPT sequence builder. Detail: `research/DIRECTOR_TOOLS_2026-12-10.md`.
- A13.1 DIRECTOR MEMORY: canonical character, location and prop-state references (bible + LAYOUT + prop ledger); a returning location or character uses its approved reference, never a new interpretation.
- A13.2 SHOT STATE: every shot card has ENTRY STATE and EXIT STATE (positions, posture, eyelines, costume, prop ownership, environment). EXIT(n) = ENTRY(n+1) unless an explicit transition explains the change (§12).
- A13.3 SHOT DESIGN: every shot card states purpose, framing, angle, camera move, lens/look, duration, action, edit in/out.
- A13.4 PROMPT CONTROL: the approved shot card is the baseline; a QA critique may revise the PROMPT, never the intended action or story.
- A13.5 TAKE SELECTION: score every take against the original shot card, not against the latest retry; pick the best compliant take, not the newest.
- A13.6 TARGETED QA (VQQA): the Gemini judge answers yes/no questions made from the shot card (`clips[n].questions` in the spec of tools/qa/gemini_judge.py): cast count, speaker and only the approved line, speaker face clear + lips in sync, prop in the right hand all through, no duplicate/vanishing prop, positions + eyelines + posture held. Each PASS / FAIL / UNCERTAIN with time and frame; UNCERTAIN is not PASS. Free review stays as a second pass on the whole film.
- A13.7 FINAL JUDGE on the assembled film: story comprehension, continuity, emotional progression, technical defects.
- A13.8 PROVENANCE: every approved clip records shot ID, prompt version, START/END md5, model, account/project, take number and the reason it was picked.

## A14. General rules confirmed by the inventory review (were only in episode notes, skill or ERROR_LOG)
- A14.1 [ALL] Photoreal cinematic look with real camera depth; never childish, cartoon, mascot or game look. (I210, I034)
- A14.2 [ALL] Hadith choice: a benefit in THIS life, mercy to all people of any religion; drop hadiths that only speak of the hereafter or only of Muslims among themselves. (I382, I388)
- A14.3 [ALL] Flow characters live per account AND project: keyframes, clips and Omni voices from the same project; attach saved characters so the voice stays; elsewhere remake from REF uploads. (I354, I485)
- A14.4 [ALL] Speaking prompts end with "He says only this line, then stays silent" + a visual speaker tag (clothes + side); Omni lines in one breath, measure and cut any gap inside a line. (I056, I690)
- A14.5 [ALL] Viewer-logic items (physics, scale, object state, listener) are written as POSITIVE fixed states in the prompt (§13), not left implicit. (I549)
- A14.6 [ALL] A story beat that must be understood (invite, refusal, thanks) gets a spoken line or a visible action on camera, never off camera; the hero stays on screen in his own story. (I559, I575, I704)
- A14.7 [ALL] Endings in an already-proven location and costume for the owner-face hero. (I617)
- A14.8 [ALL] Every Omni/Veo clip: corners checked for the Nano Banana sparkle even when START was cleaned; delogo it. (I632)
- A14.9 [ALL] Joining clips of different formats = concat FILTER re-encode, never `-c copy`. (I638)
- A14.10 [ALL] References (people + places) approved by the owner on the review page before keyframes; scripts shown as a readable screenplay before technical detail; complete films only, never placeholders. (I040, I145, I225)
- A14.11 [ALL] Sad eyes, never tear drops (Veo makes "tap water"): use §10 sorrow wording. (I013, I588)
- A14.12 [ALL] Never stage danger that implies a worse event than the story (child lost at the water's edge reads as drowning). (I486)
