# Flow / Veo / Omni playbook: research + one gate against repeat mistakes (2026-12-04)

> **2026-12-10: MASTER_CINEMATIC_DIRECTOR.md is the rule authority.** This file is kept as evidence and detail. Where it disagrees with the master (see its §19 superseded register), the master wins.

Owner asked (2026-12-04, before any S13 v18 production): research online (Google docs, GitHub, ChatGPT/Gemini, others) how to prompt Google Flow for a perfect clip and for the continuation of the next 8 s; check for skills and free video generators; list everything that went wrong and what the owner missed.
Read this together with MISTAKES_LIBRARY.md (the full history). This file is the short, enforceable version.

## A. What the research found (verified on official pages, 2026-12-04)
| # | Fact | Source | What it means for us |
|---|---|---|---|
| A1 | Flow now has **Omni Flash 1.2** (Gemini Omni) next to Veo 3.1 Fast/Quality/Lite. Omni: 3–15 s clips, image/ref/first+last-frame, conversational edit (3 turns), **Extend** (+3–10 s per turn, up to 30–40 s). In Flow, Extend is "only available to Google AI Plus, Pro & Ultra subscribers on the Omni Flash 1.2 model". | Flow help 16935718; AI Studio Omni docs; Agent Platform extend page | We never tested Omni. A 10–15 s single take can hold a whole dialogue exchange without a cut. Extend is paid-only in Flow; our free accounts probably cannot extend → we chain by frames. Our menu already lists "Omni 1.2 Flash" (tools/flow_videomode.js); its credit cost is not yet read. |
| A2 | Veo 3.1: 4/6/8 s; Start + End frame; up to **3 reference images of ONE subject** (8 s only); Extend +7 s (API). | Agent Platform docs (first-last frames, references, extend) | One reference set per clip = one character. Two-person shots rely on the START frame, not references. |
| A3 | Omni references: up to **6 images, 3 per character, 2 characters**. | Agent Platform references page | Omni can lock BOTH Kareem and Yusuf in one shot; Veo cannot. |
| A4 | Dialogue: newest Google page says write `Kareem says: …` with a **colon and no quotation marks** (quotes cause on-screen subtitles). | Vertex best-practice page | Our prompts used `saying: "…"` with quotes → matches the burned subtitles we saw (S12 M10). |
| A5 | Negatives: do not write "no X / don't"; list the unwanted things as nouns in the negative field (Veo). Omni has **no negative field**: state the wanted thing positively in the prompt. | Vertex prompt guide; Omni docs | Our lint already prefers positive wording; add a noun-list negative for Veo. |
| A6 | One prompt = **one focused moment**; several events in one prompt → "muddled or incomplete". | Vertex best-practice | Matches our one-moment rule; the cave stories (18–23 s each) must be several clips. |
| A7 | Consistency: a fixed character description with "unchangeable features" + voice style, **pasted unchanged into every prompt**; **same seed** for the same scene. | Vertex best-practice | We do not reuse seeds and our character text varies per shot. |
| A8 | Speech languages: English "fully supported"; **other languages not evaluated**. No page mentions Tamil. | Omni docs; responsible-AI page | **Tamil lip-sync is not officially supported.** Every Tamil speaking clip is a gamble → test first, keep lines short. |
| A9 | Veo 3.1 preview in the Gemini API was shut down 2026-10-22 (GA models remain); API default is now Omni Flash. | AI Studio video docs | Veo still works in Flow (we used Lite today); expect Google to push Omni. |

Community (not official, use only where it agrees with Google): one sentence per 8 s clip, under ~7 English words for clean lip-sync; describe expected background audio so Veo adds no stray sounds; identical location and prop wording in every shot (cdeistopened/skill-stack video-generator; LCKuo/veo-3-prompting-guide, dated July 2025). Chaining lessons from AI-film guides: drift compounds over chained clips, so re-anchor to the original references every shot; the literal last frame is often the worst one (blur, half blink, open mouth), so pick the cleanest frame near the end.

## B. How to prompt one perfect clip (our template)
Everything that can be in the image goes in the image (START, and END edited from START). The prompt only says motion, speech and sound.

```
[CAMERA] 9:16, medium close-up, eye level, slow push-in; camera stays on this side of the line.
[CHARACTER BLOCK, pasted verbatim from bible.json] Kareem, slim 38-year-old Tamil Muslim man, short black beard, white crochet skullcap, white kurta with a wet sandy hem, grey trousers rolled to the ankle, barefoot, black watch on his left wrist; LEFT of frame.  (always pasted from bible.json)
[ACTION, one moment] He looks up at Yusuf (frame right), eyes wet, breath shaking.
[SPEECH, only if this clip has a line] After one second, in a cracked, desperate voice, Kareem says: <one short line>
[OTHERS] Yusuf, right edge, listens with lips closed and hands still.
[AUDIO] Night beach ambience, distant crowd murmur, sea wind. Only Kareem's voice.
[STYLE] Photoreal cinematic, cool white LED and moonlight, same lighting as the reference.
Negative (Veo field): subtitles, captions, text, music, extra people, flame, torch, bindi, joined palms.
```
Rules: one moment, one speaker, line ≤ 5 s of speech; 1 s action lead before the first word; same seed for every clip of one scene; character block identical everywhere.

## C. How to continue into the next 8 s (continuation method)
1. Plan the cut first: every 8 s clip ends on an **action handle** (a hand reaching, a head turning, a step), never mid-word.
2. Take the **cleanest frame in the last 0.5 s** (eyes open, mouth closed, no blur) → that is the next START. Never a blurred last frame.
3. Re-anchor: compare that frame with REF_* sheets (face, clothes, props per hand, position, light). If anything drifted, repair the frame in Nano Banana from the REF first (0 cr), never pass the drift on.
4. Make the next END frame by editing the new START (same geometry), then prompt only the new motion, with the same character block and seed.
5. Speech that runs past one clip: split at a natural pause; the second clip starts with the speaker already mid-breath (1 s lead), never a new "hmm".
6. Long single-shot dialogue (10–15 s) or real Extend: test Omni Flash 1.2 (A1). Not decided until a test clip is checked.
7. Check every join in the cut (4 fps sheet across the join): position, hands, props, light, eyeline.

## D. Skills and free generators
- **Skills found:** community Claude skills only write prompts; none generates video by itself (cdeistopened/skill-stack `video-generator`, "AI Video Prompt Director"). Our own `ilm-video-studio` skill + this library is more specific to our work. **Not recommended** to install them; their 5 useful rules are folded into B/C above.
- **Free generators:** Flow free credits (17 accounts, Veo Lite 10 cr / 8 s) remain the cheapest good option. Open-source Wan 2.2 / LTX-2 / HunyuanVideo 1.5 are free but need a 16–32 GB GPU; this PC (8 GB RAM) cannot run them; Hassan PC is UNVERIFIED (no GPU check yet). "Open-Generative-AI" advertises "no content filters" → **not recommended** (risky for an Islamic channel). Gemini app (Omni) free quota: UNVERIFIED.

## E. Why the same mistakes kept coming back (root causes)
1. **The script kept changing after production started** (S13 v1 → v18 in one day). Each change made voice takes, keyframes and clips stale; old pieces were reused with new words → mismatch.
2. **Rules lived in a 300-line library but no gate enforced them before credits.** I read them, then skipped checks under time pressure.
3. **Picture and voice were made separately** (silent Veo + TTS) and never checked together → no lip-sync, lag between speakers (v4).
4. **Positions, props and light were written in prose per shot**, not one fixed table → bottle picked up again, sides swapped, flame from "torch".
5. **Tamil speech in Veo is unsupported officially** (A8), but we planned as if it worked.
6. **One-character references** (Veo) used for two-person shots → faces drift.

## F. THE GATE (nothing costs credits until every line is ticked)
1. SCRIPT FREEZE: owner OK on the final screenplay table (line, speaker, emotion, what we see, mouth visible yes/no, seconds). After freeze, any word change = re-record that line and re-check its clip.
2. BIBLE: bible.json per film: characters (unchangeable features + clothes + voice), props per hand per beat, positions + facing per beat, light source and time, location plate. Character blocks pasted from it by build_prompts.py.
3. REF SHEETS: REF per character (front, 3/4, profile, full body) + location plate; owner OK.
4. KEYFRAMES: START + END per shot, zoomed check (hands, props, faces, extra people, text, sky beams); owner OK on the sheet.
5. VOICE FIRST: approved voice takes for every line exist BEFORE clips; clip length planned from the measured take; the take in the film = the take the owner heard.
6. PROMPT LINT PASS (colon speech, no quotes, negatives as nouns, one moment, seed set).
7. TEST CLIP per new shot type (speaking close-up, two-shot, walk, flashback, rock) → owner OK.
8. BATCH (≤3 clips/account/run) → 4 fps sheet per clip → reject/redo.
9. EDIT: A/V sync check per line (speaker on screen, action matches words, ≤0.3 s gap between speakers), Whisper per line on the final file, loudness, ends with the hadith line.
10. SEND complete pilot to Telegram with a scene/time table.

## G. What the owner did not decide yet (needed before the gate starts)
1. **Voice on speaking faces:** (a) Veo/Omni speaks the Tamil line itself (true lip-sync, but Tamil unsupported, voice may change per clip), or (b) our approved voices (Algenib/Schedar) with mouths moving roughly (lip-sync weaker), or (c) test both on one line and choose.
2. **Model:** test Omni Flash 1.2 (2 characters locked, 10–15 s takes) against Veo Lite on the same shot before choosing.
3. **EN/HI versions:** one picture cannot lip-sync three languages. Either separate speaking clips per language, or most lines off-mouth (the owner rejected that in v4).
4. **Length:** v18 ≈ 2:30 with three 18–23 s cave monologues over backs (static risk, ≈44 clips ≈570 cr).
5. **Script freeze:** confirm v18 is final; no wording changes after voices are recorded.
6. Crowd at the night beach conflicts with the "no crowds" rule → distant, blurred crowd only.

## H. Blocker found 2026-12-04 ~22:00
ROOT CAUSE (2026-12-04 23:xx): the Default profile had no open tab (I closed its last one) → Chrome drops the default context. Fix = open one Default-profile window; never close the last Default tab.


## I. ChatGPT + Gemini consultation (2026-12-04, same question with our full failure list)
Full replies: docs/studio/research/chatgpt_flow_advice_2026-12-04.txt (chat https://chatgpt.com/c/6b12fde2-f268-83ee-be8a-9ba841cd408d), gemini_flow_advice_2026-12-04.txt (https://gemini.google.com/app/a0b008e4562de63a).

**Both agree (ADOPT):**
1. VOICES FIRST, before keyframes: record + cut the approved takes, build an audio-only "radio play" of the whole film, and take every shot's length from it (timing sheet: shot, speaker, line id, audio in/out, emotion, action).
2. Direct the FACE, not the emotion word: start state → trigger → eyebrows/lids/lips/jaw/breath → speech (hesitate, swallow) → end state. Several takes, pick the best acting.
3. Continuity LEDGER with STATE IDs (e.g. BEACH-STATE-06: K seated left, Y crouched right, bottle upright at K's right, phone on sand at K's left). Every shot keeps the state or states the change. Every action shot = start state → action → end state.
4. Coverage, not talking heads: speaker close-up + listener close-up + reaction + two-shot + insert; J-cuts/L-cuts hide lip-sync faults. Use 2–5 s of each 8 s clip, not all of it.
5. Test Omni 1.2 Flash for dialogue/reaction shots; Veo Lite for establishing shots, inserts and controlled start→end frames. Score the same 3 shots on both (identity 20 %, Tamil lip-sync 25 %, acting 25 %, stability 15 %, timing 15 %).
6. 5-shot technical pilot (~30 s EDITED sequence, not loose clips): K emotional close-up, Y speaking, two-person reaction, silent bottle action, continuation shot. Approve it before any batch.
7. Lip-sync options to test on ONE line: (a) Omni speaks Tamil, (b) our TTS + audio-driven lip-sync after (LatentSync / MuseTalk free but need a GPU; Sync Labs cloud), (c) silent plate + cutaways.
8. One continuous ambience bed per location under the whole scene (clips never keep their own ambience).
9. 9:16 safe zones: nothing important in the bottom ~20 % or right ~15 % (platform buttons/captions); eyes in the upper-middle third.
10. Picture lock of the Tamil master BEFORE making EN/HI tracks.
11. Failure codes on every rejected take (ID identity, LP lip-sync, EM emotion, PO position, PR props/hands, LT light, BG background, AC action continuity, TX text, AU audio) + model + prompt → evidence across films.
12. Use Flow Characters (K, Y), Scenes (night beach, cave) and Ingredients (bottle, vest) as stored references.

**Verified after the consultation:** Google (AI Studio post, 2026-11-05): Omni 1.2 Flash = "clearer lip-sync", "distinct multi-speaker conditioning" with per-character mouth + ~1 s voice references, 15 s clips; Flow runs on Omni 1.2 since 2026-11-05. Voice upload in Google Cloud is allow-list only; whether Flow free accounts take our voice as a reference = UNVERIFIED (test).
**This PC has no GPU (Intel HD 5500)** → LatentSync/MuseTalk cannot run here; Hassan PC was offline at 23:xx, GPU UNVERIFIED.

**REJECTED (conflicts with our rules or story):** Gemini's "warm amber sodium streetlights", "clay oil lamp glow" and ChatGPT's "directional firelight" (Flow draws flames → LED/moonlight only); Gemini "Kareem screen-right / Yusuf left" (ours: K LEFT, Y RIGHT); Gemini 0.75x slow-down (owner: no slow motion); tear "rolls down the cheek" (our rule: one small tear already on the cheek, never rolling); invented costumes (navy shirt, grey T-shirt: bible.json only); "8 s Extend" in free Flow (Extend is paid-only).

**Corrected GATE (replaces F):** 1 script freeze → 2 voices (one take per character, owner hears the takes) → 3 radio-play + timing sheet → 4 blocking map + continuity ledger (state IDs) + bible → 5 Flow Characters/Scenes/Ingredients refs (owner OK) → 6 shot list with coverage + performance directions → 7 START/END keyframes (owner OK) → 8 prompt lint → 9 5-shot technical pilot, Omni vs Veo + lip-sync A/B, edited 30 s (owner OK) → 10 batch by scene/state → 11 lip-sync pass if chosen → 12 edit + ambience + grade + A/V sync check → 13 full pilot → 14 picture lock → EN/HI tracks.

Sources: cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1 ; docs.cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide ; docs.cloud.google.com/vertex-ai/generative-ai/docs/video/best-practice ; docs.cloud.google.com/gemini-enterprise-agent-platform/models/video/{extend-videos, generate-videos-from-first-and-last-frames, generate-videos-from-references, responsible-ai-and-usage-guidelines} ; aistudio.google.com/docs/omni ; aistudio.google.com/docs/video ; support.google.com/labs/answer/16935718 ; github.com/cdeistopened/skill-stack ; github.com/LCKuo/veo-3-prompting-guide ; veo3gen.app last-frame-chain guide.

## J. Flow facts checked in the UI (2026-12-05)
- Omni 1.2 Flash: 720p = 3 credits per second, length slider 3–10 s (8 s = 24 cr); 360p 8 s = 8 cr. Frames mode takes START + END frames. Veo 3.1 Lite = 10 cr / 8 s.
- Veo 3.1 Fast, Veo 3.1 Quality and Omni 1.1 Flash are marked "Leaving Dec 7".
- Flow Characters: upload a reference image, "Select a voice" lists the Gemini TTS voices (Algenib, Schedar, ...), name + info. A character is attached to a video prompt with the @ picker (chip). Characters live in one account's project: create them in every account used. Tools: tools/flow_character.js, tools/flow_omni.js.
- S13 pilot result: Omni speaks Tamil with near-exact words and lip-sync in the character's Gemini voice; it needs an END frame for any prop action; Veo Lite speaks slowly in a different voice.
- Free TTS in Flow: Characters > voice panel > Sample dialogue (≤120 chars) + performance style > Preview returns an audio/wav (24 kHz) from flow-content.google — capture it with a page 'response' listener (S13 walkie line 24). Same Gemini voices as AI Studio; no AI Studio quota needed.
- tools/flow_parallel.cjs now runs Omni tasks too: a .frames file with MODE=omni, LEN=, CHARS= uses tools/flow_omni.js; flow_gen.js clears leftover START/END chips first.
- Veo 3.1 Lite clips from these runs had no usable ambience track; add ambience locally.
