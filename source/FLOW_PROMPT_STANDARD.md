# Flow / Veo 3.1 prompt standard (permanent, all videos)

> **2026-12-10: MASTER_CINEMATIC_DIRECTOR.md is the rule authority.** This file is kept as evidence and detail. Where it disagrees with the master (see its §19 superseded register), the master wins.
> **2026-12-07: read docs/studio/FLOW_PROMPT_LIBRARY.md first; it supersedes this file where they differ.**

Adopted 2026-11-29 after EP003 W01 failed: three policy blocks and one take where the group turned round.
It is based on Google's official guidance (sources at the end) and on our failure log.
**Every Flow clip prompt must pass `tools/flow_prompt_lint.py` before it is sent to ChatGPT, the owner or Flow.**

## Why our prompts failed (root causes)

| # | What we did | What Google says | What happened |
|---|---|---|---|
| R1 | 450–560-word prompts that re-describe every person, the room and the light already in the start frame | Image-to-video: prompt **motion only**; re-describing the image "confuses the model and leads to poor results" | drift, invented objects (floor lamp), "prominent people" policy blocks |
| R2 | 3–4 beats in one 8 s clip (ring → speak → tap → walk) | One prompt = **one focused moment**; "A then B then C" gives muddled or incomplete clips | actions done in the wrong order, extra motion, duplicates |
| R3 | Dozens of "no X / never X" | Describe the wanted state positively; "no" can plant the idea | Veo did the forbidden thing (turned round, walked, a lamp) |
| R4 | Start frame only, end state free | First + last frame fixes how the clip **ends** | Veo chose its own ending (faced the camera, phone gone) |
| R5 | Face/age descriptors (beard, glasses, moustache, "18-year-old") | Refer to people generally ("the man on the left", "he") | Flow "prominent people" block 3 times; the exact cause is unconfirmed |
| R6 | ChatGPT reviewed the prompt text only, and every review ADDED words | — | prompts got longer and weaker; real Veo risks missed |

## The standard

**S1. Keyframes carry the picture, the prompt carries the motion.** This applies to image-to-video; text-to-video and ingredients-to-video still need subject, environment and style descriptions.
- Who is where, clothes, room, light and props all live in the START and END images (Nano Banana, 0 credits).
- The prompt never re-describes them. It says only what moves, how the camera moves (default: static), what is said and what is heard.

**S2. Use START + END frames whenever the final composition or continuity matters, which is almost every story shot.** Use the start frame alone only for simple, controlled motion with no required ending, and say why in the card. End frames are constraints, not guarantees: Veo can still change props between the two frames, so the auto QA checks the middle frames.
- The END frame shows the exact final state: positions, facing direction, who holds what.
- The END frame of shot N is the START frame of shot N+1 whenever the cut is continuous. This chains continuity.
- The owner approves the keyframe pair **before** any credit is spent.
- **Feasibility check:** before generating, confirm the subject can reach the end-frame position through the permitted movement within 8 s, without teleporting, crossing paths, changing hands or unexplained object transfers.

**S3. One clip = one moment.** This is our reliability rule; Google advises one focused moment per short clip but sets no numeric limit.
- At most 2 timed beats in 8 s, and at most 1 speaker per clip.
- A two-speaker exchange is two clips, or one clip with one speaker plus a silent reaction.

**S4. Short prompt: 60–130 words.** The template:
```
[Camera]: Static camera, eye level. (or one simple move)
[Motion]: <who> <does what>, <direction relative to the camera>, ending as in the last frame.
[Speech]: The man on the left says in a light, youthful Tamil voice with a Chennai accent: அம்மா… அப்புறம் பேசிக்கலாம்.
[Others]: The other men keep walking silently with closed mouths.
[Audio]: Only his voice and footsteps. Quiet room tone.
[Style]: 3D animated feature film, consistent with the frames.
```

**S5. Positive wording.** Prefer positive descriptions of the wanted action, and use a short, specific exclusion only when a known failure requires it. Never repeat the same prohibition in several forms.
- "They keep their backs to the camera as they walk to the lift", not "nobody turns round".
- "The watchman stands still behind his desk", not "the watchman never walks".
- Keep exclusions few (linter flags more than 5), targeted to the failure log, and at the end.

**S6. In image-to-video prompts, refer to visible people by their screen position or a pronoun; avoid face, age and identity descriptions.** The cause of the policy blocks is unconfirmed; the rule simplifies the prompt and coincided with the block clearing.
- People are "the man on the left", "the man in the cream kurta", or "he".

**S7. Dialogue.**
- Short: Tamil speech must fit about 5 s at a natural pace, because Veo drops speech that does not fit the clip.
- One speaker; the voice sentence comes from the voice bible.
- Google's Veo 3.1 guide recommends quoted dialogue; the Vertex page suggests a colon to avoid rendered text. Default to quotes. If text appears on screen, switch to the colon form and log it.
- About 5 s of speech is our safety margin, not a Google limit.

**S8. Direction is always stated relative to the camera, with screen-left or screen-right where it matters.** For example: "walk away from the camera, backs to us"; "turns to his left (screen right)".

**S9. Props.** Every critical prop has a defined owner, hand and final state, and the auto QA checks it in the middle frames too.
- Every prop a character holds at the start must also be visible in the END frame.
- The prompt names it once, positively: "He keeps holding the phone in his right hand."
- Use unambiguous US prop words: "flashlight", never "torch" (Veo lit it as a flaming torch with smoke, EP003 A8 + P36). Best: leave a passive prop out of the prompt (the frame shows it) or out of the shot. The linter flags "torch".

**S10. No ambiguous prop and speech combinations.** A character who speaks while holding a phone is read as being on a call, so the phone goes to his ear. Either the phone is lowered or pocketed before he speaks, or the line is spoken in a separate clip.

**S11. Match the motion to the clip length.** Start and end frames must differ by about 8 s of real action. If they are nearly the same, Veo invents extra motion: walking off, turning round, duplicates. Use a 4 s clip, a static moment (no walking), or frames that are further apart.

**S12. Keyframe pairs are made from each other, never separately.** (2026-11-29, EP003 P36 failure)
- Make one frame, then make the other by EDITING it in Nano Banana ("keep everything identical, change only ..."). When the hard state is the open/complex one, make that first and derive the simpler one from it (e.g. doors open → doors closed).
- Chained shots (warm → red, before → after) are edited from the previous frame, never from an older plate.
- Image check before credits: overlay or side-by-side the pair; room geometry, door/lift size and position, camera, props (bag type!) must be identical. Only the intended change may differ.

**S13. Clean the Nano Banana watermark before upload.** Flow images carry a visible sparkle (and sometimes an "AI" badge) bottom-right; Veo copies it into the clip (EP003 P3/P36). Run `python3 tools/keyframe_clean.py IN.png OUT.png` on every START/END frame and upload the cleaned copy.

**S14. Veo animates states, the edit makes events.** (2026-11-29, EP003 pilot P9w/P9r/P36 t2)
- Sudden violent events (jolt, crash, light failure) in one Veo clip make it morph: walls slide in, objects fly in from the frame edge, extra bags appear. Generate the calm BEFORE and the frozen AFTER as Veo states; make the event itself in the edit (cut on the hit, camera shake, flicker, black, foley).
- Plan to use only the stable part of a clip (often the last 3–4 s near the END frame); write the edit plan with in/out points before generating.
- Wide shots that reveal a small group (doors opening on three people) add extra people. Reveal from a closer framing, or keep the group visible in both frames and animate only the doors and faces.

**S15. Omni speech lock.** (T3, owner OK 2026-12-05; FLOW_CINEMATIC_REPORT_2026-12-05 §2b) A speaking Omni clip ends with "He says only this line, then stays silent. No voice cut at the end." and gives the speaker a visible action for the whole clip, so the model does not fill silence with talk. The linter fails a speaking prompt without it (`--veo` skips this rule for Veo clips).

**S16. Labelled sound line.** Every clip has a sound line on its own line that starts with "Ambient noise:" (and "SFX:" for events), e.g. "Ambient noise: distant sea waves, beach wind." An unlabelled sound sentence is read as part of the action and is often dropped.

**S17. No slow-motion words.** "smooth", "gentle/gently", "slow/slowly", "soft/softly" outside the Avoid line give slow motion. Use speed words: "at normal walking speed", "rises in about one second"; keep wind and waves moving.

## Gate before a credit is spent

1. Keyframe pair made (0 cr) by editing one from the other (S12), watermark cleaned (S13), and the image check passed: compare it with the bible and count people and props.
2. `python3 tools/flow_prompt_lint.py <prompt.txt> [--end]` passes.
3. ChatGPT reviews the **prompt + both frames** against THIS standard. It may only replace words, never add a paragraph (S4 still applies).
4. Owner OK.
5. Generate ONE take, then run the auto QA:
   - 2 fps frame sheet: people count, facing, props;
   - Whisper text;
   - Gemini video watcher (`tools/gemini_video_review_bg.cjs`).
6. Log every take: Flow model, mode, duration, aspect ratio, frames used, account, result (`06_veo/<ver>/takes.md`). Revalidate this standard after a Flow or Veo update.
7. If it fails: write the cause into the failure log below, fix the keyframes or the prompt under this standard, and take a new owner OK before the retake.

## Honest limit

Veo is probabilistic. No prompt guarantees a perfect take. This standard removes the causes that were ours (R1–R6).
With locked START + END frames and one moment per clip, the remaining risk is Veo's own randomness. The auto QA catches that before the owner sees anything.

## Failure log (add every new failure)

| Date | Clip | Failure | Cause (R#) | Rule |
|---|---|---|---|---|
| 2026-11-28 | EP003 W04 | red lamp invented on the floor | R1, R4 | S1, S2 |
| 2026-11-28 | EP003 W02 | watchman followed them; Irfan duplicated | R2, R3 | S3, S5 |
| 2026-11-28 | EP003 W05/W08 | "Arshad" text on the bag | R1 (the name was in the prompt) | S6 |
| 2026-11-29 | EP003 W01 v6 | "prominent people" block ×3 | R5 | S6 |
| 2026-11-29 | EP003 W01 v6 t1 | group turned to face the camera, phone vanished, stain | R2, R3, R4 | S2, S5, S8, S9 |
| 2026-11-29 | EP003 W01 v6 t2 (start+end, 127 words) | ending matched the end frame, but in the middle Sameer raised the phone to his ear, walked TOWARDS the camera and out of frame, then a second Sameer appeared | R7: shot design. Speaking while holding a phone reads as answering a call; start and end frames only one step apart leave 8 s of idle time that Veo fills with invented motion | S10, S11 |

| 2026-11-29 | EP003 pilot P36 t1 | 4–5 men appeared inside the lift and morphed; torch became a flame | R8: START and END frames generated separately, lobby/lift geometry differed, Veo morphed between them | S12 |
| 2026-11-29 | EP003 pilot P3/P36 | Nano Banana sparkle watermark stuck on screen through the whole clip | R9: watermarked keyframes uploaded | S13 |
| 2026-11-29 | EP003 pilot P9w | jolt: a wall slid in from the right, Arshad blurred, debris on the floor (1.5–4 s); start and end usable | R10: violent event inside the clip | S14 |
| 2026-11-29 | EP003 pilot P9r | a second bag (with a brand-like logo) floated in from the right edge (0.5–4 s); last 3.5 s usable | R10 | S14 |
| 2026-11-29 | EP003 pilot P36 t2 | geometry now stable, but a 4th man (blue shirt) inside 2.5–6.5 s; watchman turns to the camera | R11: wide reveal of a small group | S14 |
| 2026-11-29 | EP003 pilot A8 (+P36 t1) | watchman's torch burst into flame and smoke 0.6–3 s; doors reopened after 4.6 s | R12: ambiguous prop word 'torch' (British = flashlight, Veo = fire); 8 s clip with only 3 s of action | S9, S11 |
| 2026-11-29 | EP003 pilot A8 t1+t2 | doors closed, then Veo REOPENED them (t1 after 4.6 s, t2 after 3.6 s) even with 'remain shut until the final frame' | R13: a long static hold after the action is refilled with invented motion (S11) | S11: put the action at the END of the clip (start late, finish near 7–8 s) or plan to cut right after it |
| 2026-11-29 | EP003 pilot P36 t3 (inside view) | a DIFFERENT watchman (blue uniform, moustache) appeared when the doors opened; doors opened at 0.5 s instead of 2 s; the three turned their heads while speaking | R14: a person hidden in the START frame is re-invented by Veo; the END frame binds only the last frames | Never reveal a person who is hidden in START. Show him in a gap from the first frame, or reuse an existing clip (A8 reversed = doors opening, 0 cr) |
| 2026-11-29 | EP003 v6 A7 t1+t2 | Flow 'Audio generation failed' twice (refunded) | R15: audio line 'Nobody speaks' + 'footsteps on the tiles, then on the steel cabin floor'; simpler 'soft footsteps and quiet room tone' worked | keep the Audio line short; on 'Audio generation failed' simplify it, delete the failed tile (tools/flow_del_failed.js) before the retry |
| 2026-11-29 | EP003 v6 A7 t3 | group walk into the lift: doors closed early, bag taken off, one man walked away | R2/R7: three people walking + doors in one clip | prefer an elliptical cut (A5 → A8) to a group-entry clip |
| 2026-11-29 | EP003 v6 B4–B8, D/E keyframes | download.saveAs ENOENT (clip made, file lost) | R16: several CDP clients on one Chrome reset the download target | tools/cdp_lock.cjs + lock in flow_page.cjs: one job per Chrome; ChatGPT/Gemini/setup tools take the same lock |
| 2026-11-29 | EP003 v6 keyframes | Nano Banana "You've reached your usage limit" | R17: daily image limit per account | spread keyframes over accounts; tools/fill_missing.sh re-runs only missing images |
| 2026-11-29 | EP003 v6 E6b, 35Cw, A7 | "Audio generation failed" on silent clips (refunded) | R15 again | one simple sound in the Audio line ("quiet breathing" worked); retry once |
| 2026-11-29 | EP003 v6 B6, C3, E3 (×2) | inside-cabin wide shots: Veo slides the camera-side door panel in from the frame edge | R18: the cabin door is behind the camera and Veo keeps "revealing" it | crop/push-in in the edit, or frame the shot away from the doors |
| 2026-11-29 | EP003 v6 narration | flashback narration at "slow pace with pauses" ran 98 s (planned 60 s) | R19: pace words in the template lengthen every line | default pace for narration; measure the narration length before promising a film length |
| 2026-11-29 | EP003 v7 P3v7, D7a, D7b (u/0) | all 3 gens failed: "Start" button not found | R20: the Flow tab was left in image mode after Nano Banana keyframes | tools/flow_gen_batch.sh now runs flow_videomode.js first (no credits lost; nothing was generated) |
| 2026-11-29 | EP003 draft 4 (owner) | flashback story 2 showed lift listeners for 9 s; caller screen blank; film "too slow / lag" | R21: listener cut-aways used as filler when a story beat had no picture | every narration beat gets its own story picture (objects/hands if people are not allowed); pace: shorter pauses, narration atempo 1.10, whole film 1.06 |

## Sources

- Google Cloud, Veo on Vertex AI best practices: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/video/best-practice
- Google Cloud blog, Ultimate prompting guide for Veo 3.1 (2025-10-16): https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1
- Google blog, 5 tips for getting started with Flow: https://blog.google/technology/ai/flow-video-tips/
- Google Flow help, Create videos in Flow: https://support.google.com/flow/answer/16353334
- ChatGPT review of this standard: episodes/EP003-lift-stopped/02_review/r15_chatgpt_standard.txt (corrections applied 2026-11-29)
| 2026-12-04 | S13 T11a | a 4th robed man walked in from the left edge 1.75–6 s (slow dolly, wide group) | R11 wide group + camera move | static camera + 'only these three men… slopes stay empty'; use first 1.5 s / last 2 s otherwise |
| 2026-12-04 | S13 V07 | grieving father broke into a broad smile while listening ('small hopeful look') | emotion word too strong | say 'face stays sad and worried, no smile, faint uncertain hope' |
| 2026-12-04 | S13 V12a | a 4th robed man walked in close to camera 1–2.75 s | R11 group shot | use 3–8 s |
| 2026-12-04 | S13 V07b | after 2.25 s a dissolve-zoom morph, mouth opens | near-identical START/END (S11) | use 0–2.25 s + cutaway |
