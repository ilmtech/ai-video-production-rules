# KEYFRAME GATE: fill this for EVERY image sheet BEFORE it goes to the owner (owner 2026-12-06)

> **2026-12-10: MASTER_CINEMATIC_DIRECTOR.md is the rule authority.** This file is kept as evidence and detail. Where it disagrees with the master (see its §19 superseded register), the master wins.

Owner: "Our main rule is do not repeat the same issue or error again and again." Reading MISTAKES_LIBRARY.md is not enough:
copy this table into the episode (e.g. episodes/<EP>/v2/KEYS_GATE.md), mark every frame PASS/FAIL per row with zoomed crops, fix every FAIL, and only then send.
A sheet with any FAIL or an empty cell is never sent. The reply to the owner names the gate file.

| # | Check (library source) | How |
|---|---|---|
| G1 | No text/letters/numbers anywhere: boards, locks, keypads, shirts, papers (§6, S13 multi-language) | zoom every sign, lock, cloth |
| G2 | Watermark gone: sparkle + "AI" badge removed (§6) | tools/keyframe_clean.py on every frame, then zoom the corner |
| G3 | Mouths closed in every frame (§6) | face crops sheet |
| G4 | Nobody extra; every person = the approved REF face, hair, cap, clothes, shoes (§4) | face crops vs REF |
| G5 | Props follow the story state: who holds what after each beat (S15 bag, S13 bottle) | write the prop ledger per shot first |
| G6 | Costume fits every story beat (S15 towel ⇒ soaked, no raincoat/helmet) | read the script line by line against the REF |
| G7 | Location = the ONE approved master plate: same doors (colour/darkness), walls, window, lights (§5, KB7) | side-by-side with LOC_* |
| G8 | Geography/180° rule: who is LEFT/RIGHT, which door is whose, eyes look at the other person (§5) | ledger ST-* |
| G9 | CHAIN: END = an EDIT of its START, AND START(n) = END(n-1) in the same location (library §0b). No 'clean cut' loophole; only a new LOCATION may start fresh | print a strip END(n-1) \| START(n) for every pair and look at positions, doors, props |
| G10 | One image per beat; nobody pops in: entries/exits are shown (§6, S13 v19) | beat list vs frames |
| G11 | Hands: non-speakers' hands down and away from the face; no namaste; no touch drifting to the face (§4, 2026-12-05) | crops |
| G12 | Faces fit the line: sad = brows drawn, no grin; no tears/liquid (S13 B09, FB1d) | crops |
| G13 | Owner's look notes for this episode (S15: modern premium apartment, NOT hotel; royal people) | compare with owner notes |
| G14 | No rejected image used as a reference (§0.2) | flow_reject_guard (automatic) + check job refs |
| G15 | SCALE + object state: person height vs door/lift (head below door top when same depth), lift doors shut/dark when broken, no rain or drops indoors, no ceiling streaks (S15 pilot3, owner 12-06) | crop each door against the person; stand people at the door's depth |

The strip END(n-1) | START(n) for EVERY consecutive pair is mandatory output of this gate; attach it to the episode gate file.

## EXTENDED CHECKS (2026-12-06, DeepSeek audit of library vs gate: library rules the gate did not cover)
Fill these too, same as G1–G14. Zoom each frame; print the END(n-1)|START(n) strip first.
- G15 Every prop action has an END frame with the prop in its final place; prop reachable; put down ONCE (no put-down/pick-up repeat).
- G16 Hands holding a prop stay still in speaking frames; touch between people at the SAME height.
- G17 Hidden/background persons fully covered; no extra or unknown person at any frame edge or doorway (zoom edges).
- G18 Characters ENTER by walking in; nobody pops in at frame 1; body positions (seated/standing) stay identical until the scripted event.
- G19 Every place reads as what it is (flat = modern flat); no background shape reads as an extra door/exit.
- G20 No sky/window streaks, beams, light artifacts, bindi/forehead dot, cloth over a face, mirrored text.
- G21 Character job/clothes/shoes match the script in EVERY frame (zoom feet, hands, forehead).
- G22 Surprise/shame faces natural (slow head turn, sad eyes), no wide-eyed exclamation.

## PREFLIGHT (before ANY video step, every session)
1. Read MISTAKES_LIBRARY.md items 0, 0b and the section of the current episode, plus this gate.
2. Write the rules that apply to the step in the reply BEFORE generating (so the owner can see them).
3. Mechanical text work (audits, list merges, log formatting) goes to DeepSeek: `node ~/projects/.claude/scripts/deepseek.mjs --file F --system "..."`. Judgement + looking at images stay with Claude.
4. Reply to the owner in TAMIL.
5. [WITHDRAWN 2026-12-06: DeepSeek was wrong in 50% of image checks, see DEEPSEEK_IMAGE_LOG.md; do not use it for images] IMAGE CROSS-CHECK (owner rule: withdraw if wrong >40%, tally in DEEPSEEK_IMAGE_LOG.md) (2026-12-06): DeepSeek flash CAN read images. For every END(n-1)|START(n) strip run `python3 tools/ds_image_check.py STRIP.jpg`; any "DIFFERENT" or listed difference = look again myself. It is a second pair of eyes; Claude still decides.
- G23 (owner 2026-12-07 "so much distance between"): DISTANCE + SCALE. Two people talking or handing something stand < 1 m apart; over-the-shoulder = waist-up, the facing person fills most of the frame; wide = knee-up, people >= 2/3 of frame height, camera ~2.5 m. Measure on every frame (person height vs frame height, gap between people) before the sheet goes out.
- G24 (owner 2026-12-07, missed by my gate): SCREEN SIDES across shots. Make one strip per scene: the wide + every OTS/single. Each person keeps his wide-shot side (rider LEFT, neighbour RIGHT in S15 corridor); OTS foreground back = that same side. Pointing and looking directions agree with the geography. Fail = regenerate.
