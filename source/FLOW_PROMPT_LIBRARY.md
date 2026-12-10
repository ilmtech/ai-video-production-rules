# Google Flow prompt library (Veo 3.1 Lite + Omni Flash 1.2): rules, sources, our evidence

> **2026-12-10: MASTER_CINEMATIC_DIRECTOR.md is the rule authority.** This file is kept as evidence and detail. Where it disagrees with the master (see its §19 superseded register), the master wins.

Written 2026-12-07 after the owner's review of S15 v5 ("first I need to know why your prompts to Google Flow fail").
This file is the **one place** for how to write a Flow prompt. It merges FLOW_PROMPT_STANDARD.md, FLOW_VEO_PLAYBOOK.md, VEO_DIALOGUE_PLAYBOOK.md and FLOW_CINEMATIC_REPORT_2026-12-05.md with new research.
Those files stay as history. Where they disagree, this file wins.

**Evidence levels:**
- **OFFICIAL**: a Google page.
- **OURS**: tested in our own clips.
- **VENDOR**: a third-party blog, an opinion and not a test.
- **OPEN**: unknown; needs a test.

## 0. The honest finding

Most S15 v5 failures broke rules that were **already written** in our docs on 2026-11-29 and 2026-12-05:
- "Name the speaker by a visual tag."
- "Omni has no negative field; naming the unwanted action may invite it."
- "Start and end frames must differ by real action."

I wrote the prompts from memory and the lint did not check these rules. So the problem was mainly **process**: no hard gate. Lack of knowledge was the smaller part.

New knowledge from today's research is marked **NEW**.

## 1. Platform facts (what Flow can and cannot do)

| # | Fact | Level / source |
|---|---|---|
| P1 | **Veo 3.1 Lite**: text or frames (start, or start + end), 4/6/8 s. Ingredients only at 8 s. No extend. | OFFICIAL [F2] |
| P2 | **Omni Flash 1.2**: text, frames, ingredients and video-to-video, 3–10 s free (3–15 s paid). 360p costs a third of 720p. Extend is paid only. | OFFICIAL [F2] |
| P3 | Veo 3.1 Fast/Quality and Omni 1.1 were retired 2026-12-05. | OFFICIAL [F2] |
| P4 | Characters are added with **@Name** in the prompt box. Voices (`@Voice: Name`) work **only in Ingredients mode**. | OFFICIAL [F1] |
| P5 | "Your text prompt should complement, **not contradict**, your visual inputs." References should not contain extra subjects. | OFFICIAL [F1] |
| P6 | **Flow has no negative-prompt field** for Veo or Omni. The API has `negativePrompt` for Veo only. In Flow, every word, including an "Avoid:" line, is read as part of the prompt. | OFFICIAL [G4][F1] **NEW (confirmed)** |
| P7 | First + last frame: "describe the action or transition that should happen between the frames". No official limit on how far apart the frames may be. | OFFICIAL [F1][G4] |
| P8 | Omni: "you don't have to be as prescriptive" as Veo. It adds its own cuts unless told "One continuous shot, no jump cuts". | OFFICIAL [G5] |
| P9 | Peak block 19:30–22:30 IST for free accounts. Refunds within 1 h. India clips carry a watermark. | OFFICIAL (see 12-05 report R1–R9) |
| P10 | Speech languages: only English is evaluated. **Tamil is unsupported officially.** Our S13 and S15 show that it mostly works. | OFFICIAL + OURS |

## 2. Rules by problem (each one tied to a failure we had)

### A. Who does the action, and who speaks (S15: Faisal said the rider's line; S13 earlier)
- **A1.** Name every person by **look + screen side**, the same words in every clip: "the young rider in the dark-red polo on the RIGHT". A name alone ("Imran") means nothing to the model, and the character chip is called Imran5, not Imran. — VENDOR [V1][V3] + OURS (S15 V13)
- **A2.** Put the speaker tag, the verb and the line in one sentence: `The young rider on the RIGHT in the dark-red polo says in a quiet, warm voice: பரவாயில்லை சார்.` Use a colon, not quotes, because quotes can turn into subtitles. — OFFICIAL [G2][G3] (the Veo blog [G1] still uses quotes; colon worked for us in S13)
- **A3.** Give every visible non-speaker a **positive silent action**: "The man in the cream kurta on the LEFT listens, lips closed, hands still." One speaker per clip. — VENDOR [V3][V4] + OURS
- **A4.** End with the speech lock: "He says only this line, then stays silent. No other voices." — OFFICIAL Omni demos [G5] + OURS
- **A5.** In Omni, attach a **character chip for every visible person**, and put the chip name in the text where the person is named ("@Imran5, the young rider on the RIGHT, says: …"). The chip must be really attached: tool log check (§5). — OFFICIAL [F1] + OURS (S15 bug)
- **A6.** Avoid wide two-shots and three-shots for speech where possible. Prefer a single, or an over-the-shoulder shot of the speaker. A two-shot facing each other is "very high" wrong-speaker risk. — VENDOR [V1] + 12-05 report

### B. Things that must NOT happen (lift opened; customer door opened)
- **B1.** **Never write the unwanted action**, not even in "Avoid:". Flow has no negative field (P6), so "lift doors opening" becomes an instruction. — OFFICIAL [G3] + VENDOR [V2] + OURS (S15 V02 lift, V09b door)
- **B2.** Describe the **fixed state positively** and tie it to the frames: "The lift doors stay shut, exactly as in both frames; the call panel stays dark." For extra certainty, put the state in the picture: tape across the lift-door gap, the door handle out of shot. — OURS (inference) + VENDOR [V2]
- **B3.** Keep forbidden objects **out of frame or small**. If a lift is centred in a 6 s clip of a man pressing its button, the model's prior says the doors open. Cut the clip at 3–4 s, or frame the shot on the button panel and his hand. — OURS
- **B4.** Name every door by **screen side + owner**, and write its state: "The customer's door on the LEFT stays closed. The neighbour's door on the RIGHT is open." "His own doorway" is ambiguous when two doors are in frame. — OURS (S15 V09b)
- **B5.** Short negatives are allowed only as **objects/look words** ("subtitles, on-screen text, music"), never as actions. — OFFICIAL [G3] + 12-05 report

### C. Moving through space (stairs walked in place; neighbour came from behind the door)
- **C1.** The START and END frames must show a **big position change** that real walking covers in the clip time. For a climb of 1 flight in 6 s, START = he enters at the bottom-left edge, END = he leaves at the top-right edge, or the steps are empty. If the frames are close, the model "walks in place". — OFFICIAL concept [G4] + VENDOR [V5] + OURS (S15 V03, S13 B03)
- **C2.** Write the path with a speed: "He climbs up the stairs at a normal walking pace, step by step from the bottom-left to the top-right, and leaves the frame at the top." Use speed words, not "slow/gentle". — OURS + 12-05 report S17
- **C3.** An exit through a door: the door must **open away from the camera** so the doorway is visible. If the door leaf faces the camera, the person appears from behind the leaf. Write the route: "walks through the open doorway on the RIGHT into the flat; the corridor is empty at the end." — OURS (S15 V08a/b)
- **C4.** **Every person's END position is written in the prompt and matches the END frame**: "At the end the neighbour stands in the corridor beside the rider, not in the doorway." — OURS (S15 V08b, he went back behind the door)
- **C5.** One move per clip. Exit and return are two clips (Veo rushes or merges several beats). — OFFICIAL [G2] + VENDOR [V5]
- **C6.** A camera that follows (tilt up the stairs, "truck right following him") reads as real travel. Name the move once. — OFFICIAL [G3] **NEW option**

### D. Look continuity (too wet; rain indoors)
- **D1.** Write **one continuity line** per film (wet level, clothes, props) and paste it word for word into every keyframe and prompt. Never re-describe it more strongly. — OFFICIAL [G2] ("copy and paste the entire, unchanged character description") + OURS (S15 wetness grew with each edit)
- **D2.** Make each new keyframe by editing the **previous approved frame**, not by adding wetness again. — OURS (S12 rule)
- **D3.** Indoor prompts **never contain "rain"**. A window with rain behind the actors invites rain or drips. Use a dark, dry window or none. — OURS (S15 V08a frame)
- **D4.** Check the wet level against the last clip on a side-by-side sheet before the owner sees it. — OURS

### E. Prompt shape
- **E1.** Image-to-video: **motion only**. The frames carry faces, clothes, room and light. 60–130 words. — OFFICIAL [G2] + standard S1/S4
- **E2.** Order: camera → each person's action (with side) → speech → silent others → end state → `Ambient noise:` / `SFX:` lines → short look-word exclusions. — OFFICIAL formula [G1] adapted
- **E3.** "One continuous shot, no jump cuts" for Omni. — OFFICIAL [G5]
- **E4.** Timestamped beats `[00:00-00:02] … [00:02-00:05] …` are official for Veo 3.1 (multi-shot in one generation). Not yet tested by us for one-shot beat timing. — OFFICIAL [G1], OPEN
- **E5.** Speech fits the clip: about 2.5–2.8 words per second after a 1 s lead. — VENDOR [V4] + OURS (S7)

## 3. S15 v5 failures, mapped to these rules

| Owner's note | Clip | Broken rule(s) | Already in our docs before? |
|---|---|---|---|
| Lift door opens and closes | V02 | B1, B3 | yes (12-05 §6: "naming the unwanted action may invite it") |
| Walking in place on the stairs | V03 | C1, C2 | yes (standard S11) |
| Rain inside, too wet at 0:23 | V08a/V06 | D1, D3 | partly |
| Neighbour came from behind the open door | V05/V08a/V08b | C3 | no (**new**) |
| Neighbour went back behind the door after the towel | V08b | C4 | partly (S2 end frame) |
| Customer door opened during the invite | V09b | B1, B4 | no (**new**) |
| Neighbour said the rider's line | V13 | A1, A3, A5 | yes (12-05 §2b "speaker by visual tag") |

## 4. Prompt template (from now on)

```
Static camera, eye level, one continuous shot, no jump cuts.
[ACTION] The young rider in the dark-red polo on the RIGHT <one action, with direction and speed>.
[SPEECH, only if any] The young rider on the RIGHT in the dark-red polo says in a <voice>: <Tamil line>.
[OTHERS] The man in the cream kurta and white skullcap on the LEFT <positive silent action>, lips closed.
[FIXED] The customer's door on the LEFT stays closed; <other fixed states, positive>.
[END] At the end: <each person's position and pose = END frame>.
He says only this line, then stays silent. No other voices.
Ambient noise: <...>.
SFX: <...>.
Avoid: subtitles, on-screen text, music.          ← objects/looks only, never actions
@Imran5 @Faisal2 @Customer2                         ← every visible person (Omni)
```

## 5. Gate before any credit (tools to add; owner OK needed)

1. **Lint rules** (tools/flow_prompt_lint.py):
   - L1: fail if "Avoid:" contains an action verb (open, walk, turn, speak, bow…).
   - L2: fail if a speech line's speaker has no side and no clothing tag.
   - L3: fail if an indoor prompt contains "rain".
   - L4: fail if there is no `[END]`/"At the end" sentence.
   - L5: fail if two doors are mentioned without LEFT/RIGHT.
2. **flow_omni.js**:
   - Fix the chip check: the regex lists only old names, so "chips []" proved nothing.
   - Read the real chip names from CHARS, and stop (exit) if a chip is missing.
3. **Frame-distance check**: compare the START and END frames for each walking clip. If the person's position barely changes, flag it before generating.
4. Per-clip QA sheet at 4 fps: speaker mouth, door states, end positions, wet level vs the previous clip.

## 6. Still unknown (test cheaply at Omni 360p before relying on it)

- Does "stays shut, exactly as in both frames" really hold a lift or door? (B2)
- Do timestamp beats help one-shot timing in Veo Lite or Omni? (E4)
- Does a camera follow on the stairs fix walking-in-place better than wide frames? (C1 vs C6)
- Colon vs quotes for Tamil in Omni (Google's pages disagree).

## 7. Sources (read 2026-12-07)

- [G1] cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1 (2025-10-16)
- [G2] docs.cloud.google.com/vertex-ai/generative-ai/docs/video/best-practice
- [G3] docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide
- [G4] docs.cloud.google.com/vertex-ai/generative-ai/docs/video/generate-videos-from-first-and-last-frames
- [G5] deepmind.google/models/gemini-omni/prompt-guide/ · deepmind.google/models/veo/prompt-guide/
- [F1] support.google.com/flow/answer/16353334 (create videos, characters, voices, tips)
- [F2] support.google.com/flow/answer/16352836 (models, lengths, retirements)
- [V1] ekly.ai/guides/veo-prompting · glbgpt.com Veo 3.1 dialogue guide (speaker by appearance)
- [V2] veo3ai.io/blog/veo-3-negative-prompt-guide-2026 · veo3gen.app negative-prompt rewrite posts
- [V3] dramapixel.ai/blogs/stop-veo-3-unwanted-dialogues (2026-05-28)
- [V4] github.com/novoads/agent-skills …/gemini-omni-flash/prompting/guide.md (third-party, API)
- [V5] eachlabs.ai/blog/veo-3-1-first-and-last-frame-guide (2026-10-16) · imaginary.app (veo3gen) dialogue/SFX post (2026-04-30)
- Earlier: FLOW_CINEMATIC_REPORT_2026-12-05.md §5 (all sources from 12-05)

## 8. Full failure catalogue (all known Flow/Veo/Omni problems, not only S15)

Added 2026-12-07 after the owner said §2–3 only covered his notes.
Google publishes **no known-issues list**. The rows come from our MISTAKES_LIBRARY (OURS), Google forum threads (FORUM) and vendor blogs (VENDOR).
"Hit?" = have we already met it.

### 8a. Picture

| # | Problem | Why it happens | Prevent | Detect | Hit? |
|---|---|---|---|---|---|
| F1 | Hands melt, extra fingers, hands vanish in motion | anatomy is the weakest area | hands at rest or partly out of frame; one hand action per clip; ≤4–6 s | 4 fps sheet, hands | yes (S15 finger look) |
| F2 | **Hand-offs and touch fail** (towel, glass, handshake): the prop teleports, the action is skipped, or the wrong person keeps the prop | training data has few two-hand contacts | START = before contact, END = after (prop already in the receiver's hand); short clip; or cut: giver's single → receiver's single | sheet at the contact moment | yes (S15 towel, earlier S12 donation) |
| F3 | Drinking/eating: the glass passes through the face, water does not move | liquid + face contact | glass at the lips in the keyframe, sip only; or show before/after | sheet | partly (S15 V09) |
| F4 | Face drift across clips; a different person mid-clip (the "wrong man" turns into the neighbour) | weak identity in text; chained drift | character chips; re-anchor every START to the REF, never chain a drifted frame | side-by-side with REF | yes (S15 V05) |
| F5 | Extra people appear, often in wide reveals and doorways | the model fills empty space | closer framing; keep the group visible in both frames | count people per sheet | yes (EP003) |
| F6 | Objects added by itself: bindi, joined palms, subtitles, T-shirt text, ceiling light on, debris, a second sign | cultural/statistical defaults | keyframe shows the clean state; short look-word exclusions; crop | 4 fps sheet, edges | yes (S12, EP003, S15 V02 2nd sign) |
| F7 | **State flips**: door, lift, light or TV changes by itself | the object's usual behaviour | §2 B1–B4; object small or out of frame; cut before it moves | sheet | yes (S15) |
| F8 | Big gap between START and END frames → jumps or a morph mid-clip | interpolation must bridge too much | same camera/room/light; change only position or pose; split big moves into 2 clips | look for a snap in the last 0.5 s | yes (EP002) |
| F9 | END frame from a slightly different angle → an invented camera move or drift | the model reconciles the mismatch | make END by editing START (standard S12) | overlay START/END | yes |
| F10 | Walking in place, moonwalking, sliding feet | too little distance or vague motion | §2 C1–C2 (distance + speed + path) | feet in the sheet | yes (S15 V03) |
| F11 | Walking the wrong way or turning round | no direction relative to the camera | direction + screen side + END frame | sheet | yes (EP003, S15 v4 stairs down) |
| F12 | Slow motion | "smooth/gentle/slow" words | speed words (S17) | clip timing | yes |
| F13 | Invented cuts, angle changes (Omni) | Omni tells a mini-story | "one continuous shot, no jump cuts" | scene-cut detect | yes |
| F14 | Weather or wetness leaks or grows (rain indoors, wetter each clip) | re-described each time; a rainy window | §2 D1–D4 | side-by-side with the previous clip | yes (S15) |
| F15 | Props change shape or hand between clips | prop text varies | same prop words every time; prop sheet; END frame shows the grip | sheet | yes (S13 lantern, bottle) |
| F16 | The first and last ~0.3 s are bad (blur, half-blink, snap) | model edges | use the middle; take the next START from the cleanest late frame, not the very last one | sheet | yes |
| F17 | 180° line broken, eyelines wrong | no axis note | positions table + mirrored close-ups | sheet | yes (S12) |
| F18 | Children blocked; "prominent people" block on our own AI faces | safety filters | children small, no face; JPEG re-upload | FAIL text | yes |

### 8b. Sound and speech

| # | Problem | Why | Prevent | Detect | Hit? |
|---|---|---|---|---|---|
| S1 | Wrong person speaks the line | ambiguous speaker | §2 A1–A6 | watch with sound, per line | yes |
| S2 | Extra words, "hmm", or a second line in another language | model fills silence | speech lock line; visible action for the speaker; short line | Whisper/ASR end check | yes |
| S3 | First word cut at frame 0 | no lead | 1 s action lead before speech | listen to the start | yes |
| S4 | Wrong voice gender or pitch on the first word | weak voice binding | 1 s lead; character voice; pitch check | pitch per line | yes (S12) |
| S5 | Voice changes between clips of the same person | no fixed voice | same character chip and voice text every clip; `@Voice` only in Ingredients (untested) | listen side by side | partly |
| S6 | Tamil words changed or mispronounced | Tamil not officially supported | short lines; check per line | Whisper (weak for Tamil) + listen | yes (V13 'ஐயா') |
| S7 | Music or random SFX added | audio not described | "Ambient noise:" line; strip with Demucs anyway | listen | yes |
| S8 | Subtitles burned in | quotes around dialogue | colon form | sheet, bottom third | yes (S12) |
| S9 | "Audio generation failed" | unknown | simpler audio line; another start frame or account | FAIL text | yes |

### 8c. Platform and account

| # | Problem | Prevent / handle | Hit? |
|---|---|---|---|
| A1 | Peak block 19:30–22:30 IST (free) | flow_peak_guard | yes |
| A2 | "Unusual activity" lockouts (hours to days) | ≤3 clips/account/run, pauses, one client per Chrome | yes |
| A3 | Fails at 99% ("Oops, something went wrong"); credits back ≤1 h | retry later or on another account; never count it as spent | FORUM; partly |
| A4 | Omni video-to-video returns the original clip **and charges** (no auto refund) | do not use video-to-video without a 360p test | FORUM; not hit |
| A5 | Omni + Avatar/@me fails | we do not use avatars | FORUM; not hit |
| A6 | Signed-out accounts, "Start" button missing, a Characters page left open hides Generate | setup script + real button check (info vs arrow_forward) | yes (S15) |
| A7 | Characters not really attached to the prompt | fix flow_omni.js chip check (§5) | **yes (S15, found today)** |
| A8 | Watermark on India clips and Nano Banana frames | keyframe_clean; keep the clip mark in the platform-button zone | yes |
| A9 | Omni output shows block artifacts in Premiere/After Effects only | we use ffmpeg; re-encode if another editor is used | FORUM; not hit |
| A10 | Downloads lost (saveAs ENOENT) | download check in the runner | yes |
| A11 | Model retirements change the menu (12-05) | read the model list before a batch | yes |

### 8d. What this means for the S15 redo (beyond the owner's notes)

- **Towel hand-off (F2)** and **drinking (F3)** are high-risk. Plan them as two shots, or START/END frames with the prop already moved.
- **The three-person corridor (F5, S1):** the customer, neighbour and rider are all in the frame for the last lines. Prefer singles or over-the-shoulder shots for each line.
- **The end-frame angle (F9):** several S15 END frames were separate edits. Re-check the overlays.
- **Voice (S5, S6):** check that Faisal's and the rider's voices match across V06/V07/V09b/V10, and fix 'ஐயா' → 'சார்'.

Extra sources for §8:
- discuss.ai.google.dev threads 173729 (Omni pass-through charge), 173721 (fails at 99%), 173328 (Avatar + Omni), 146264 (Omni workflow complaints)
- community.adobe.com Premiere decode bug (Omni outputs)
- invideo.io/faq/why-do-ai-video-models-struggle-with-physical-contact/
- atlascloud.ai Kling consistency test (prop teleport)
- veo3gen.app first→last transitions (angle mismatch → invented camera move)
- atlascloud.ai Veo 3.1 guide (large gaps → interpolation artifacts)
- purposewithpresence.com and aitoolsguidebook.com (hands, motion)
