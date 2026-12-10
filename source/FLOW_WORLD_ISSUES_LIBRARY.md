# Google Flow / Veo / Omni / Nano Banana: problems other users face, and their SOLUTIONS (world library)

> **2026-12-10: MASTER_CINEMATIC_DIRECTOR.md is the rule authority.** This file is kept as evidence and detail. Where it disagrees with the master (see its §19 superseded register), the master wins.

Written 2026-12-07 at the owner's request: "all kinds of Google Flow mistakes other users faced based on their videos, not only ours", and "I also need the solution for each issue; that is the main matter".

**Sources:**
- Reddit: 194 problem posts with their comments (r/GoogleFlow, r/VEO3, r/Bard, last 12 months), read through Chrome on 2026-12-07. The posts are cited by their Reddit id, e.g. `1xib4y0` = reddit.com/comments/1xib4y0.
- The Google AI developer forum.
- Google's help and documentation pages.
- Journalists, published tests and vendor blogs (full list at the end).

Our own failures are kept separately in MISTAKES_LIBRARY.md and FLOW_PROMPT_LIBRARY.md.

**How to read each row:**
- **Problem**: what users saw.
- **Others' solution**: the workaround users or Google give.
  - **[worked]**: a user says it worked.
  - **[suggested]**: advice only.
  - **[none]**: nobody found a fix.
- **Our action**: what we do. Where no fix exists, we AVOID the shot or HIDE it in the edit.

We do **not** adopt tricks meant to slip past Google's safety filters (VPN or proxy to dodge rules, phonetic spellings, adversarial "jailbreak" wording). We only reword when a harmless scene is wrongly blocked.

---

## 1. Character identity and consistency (the most-reported problem)

| # | Problem | Others' solution | Our action |
|---|---|---|---|
| C1 | The face, age, body size, clothes, shoes or hair change between clips, even with the same references (`1x3s1ql`, `1wz5fes`, `1qja46m`) | Make the **START frame in Nano Banana for every clip** and use Frames-to-video, not text or ingredients alone [worked `1xhrpdx`, `1xdg16s`]. Make full-body turnaround sheets first, then face close-ups; a portrait-only sheet loses the shoes [suggested `1ud0os2`]. Test the character on ~50 images before a long project [suggested `1x9tqye`] | Already our method (START/END keyframes). Add: a full-body REF plus a face REF per character; re-anchor every START to the REF |
| C2 | Characters age up (18–25 becomes 45+), or race is swapped (`1x3qvd5`, `1wqkp9w`) | Pick the best image, then edit it repeatedly with "keep appearance 100%, change only pose/location" [suggested `1wqkp9w`] | Ages come from the REF image, never from text (also our S6 rule) |
| C3 | The reference is ignored, or it changes the whole scene; Omni invents a new person (`1umctx5`, `1uoyyg2`, `1tjhidu`, `1umecnj`) | Use **Veo 3.1 with frames** when references matter; Omni ignores references more often [suggested `1uoyyg2`, `1tjhidu`]. Re-attach the images on every take: Flow sometimes drops a reference or sends a different one [suggested `1ye2wpc`]. Enable History in Labs settings (labs.google/fx → My Library → ⋮ → Enable History); it affects Frames-to-video [worked `1qc07ck`] | Check our History setting on all 22 accounts. The runner checks that the uploaded frame thumbnails really appear before generating |
| C4 | Flow "remembers" only 2 references, and tagging does not help (`1xhrpdx`) | Make the frame for each shot first, then animate 4–6 s [worked] | One START frame plus at most 2 characters per clip |
| C5 | Extend or Jump changes the style and the character (a cartoon dog totally changed) (`1xdg16s`, `1u17z87`) | Do not extend; make stills for each scene and animate them [worked] | We never use Extend |
| C6 | Saved characters vanish after a day, or "@" references stop working (`1w8s8aw`) | — [none] | REF images stay on disk; re-create the character when it is missing |
| C7 | Posture resets to the original pose when clips are joined (`1w6nnxs`) | Use the last frame of a clip as the next reference [partly worked; it changed the voice] | Use the cleanest late frame as the next START (our rule); check the voice (§4) |
| C8 | The model warps faces when upscaled; the upscaled Veo 1080p video is shaky (`1xvf0ia`, `1u9x2ez`, `1wjt0px`) | — [none] | Keep 720p and do our own scaling in ffmpeg |

## 2. Prompt not followed, extra things, over-animation

| # | Problem | Others' solution | Our action |
|---|---|---|---|
| P1 | **Veo over-animates, especially DOORS**; unrequested effects, sounds and people appear; a walk from top to bottom failed hundreds of times even with exact frames (`1t5j82d`); "walk a few steps to a door" fails and items vanish (`1sgwtkn`) | Users moved those shots to another model (Seedance) [worked]. Inside Flow: cut before the unstable moment and do not regenerate a longer clip; change one variable at a time [suggested `1wuxq2g`] | **Door shots: the door is closed, out of frame, or the motion is cut in the edit.** Plan walks as short clips with big START→END distance; else hide the walk (cut from the start position to the end position) |
| P2 | Long, detailed prompts make results MORE random (`1wuxq2g`) | Short, focused prompts: subject, action, camera, one constraint [suggested]; but very short prompts pass filters better too [worked `1wot8x5`] | Our 60–130-word limit; remove re-description |
| P3 | Opposite action, twins (a cloned person), dropped script words (`1x1syjq`, `1xt2by6`) | Save every take, edit the best parts [suggested `1xt2by6`]; re-run an old working prompt to see whether the model changed [suggested] | Keep a "control prompt" per model and re-run it after each Flow update |
| P4 | Unwanted objects keep coming back (a foreground desk; phones and laptops in Omni even with JSON negatives) (`1tze7cc`, `1y3hurs`) | — [none] | Show the wanted empty space in the START/END frames; crop in the edit |
| P5 | The camera moves although "perfect still camera" was asked (`1wjt0px`) | — [none] | Stabilise or crop in ffmpeg; cut short |
| P6 | Veo with START+END animates only the **middle 3–4 s** of an 8 s clip; the first and last seconds are nearly static and the action is slow (`1rplkxf` thread) | Use 4–6 s clips [suggested]; speed up in post [suggested]; trim the start [suggested] | Use 4–6 s for quick actions; trim the static ends (we already speed up ×1.15–1.3) |
| P7 | 8 s only suits slow scenes; 4–6 s works better (`1raf3fn`) | Timestamped beats "0–2 s: … 2–4 s: …" (JSON) [suggested] | Test timestamp beats at 360p (FLOW_PROMPT_LIBRARY §6) |
| P8 | Generic default motion ("noodle-like swaying" instead of dancing) | Ask Gemini or ChatGPT to write the precise motion [suggested `1r4jfgg`] | Describe body mechanics plainly |
| P9 | Wrong size (bed bugs became cockroach-sized) (bed-bug post) | Scale the surrounding objects up instead [suggested]; ultra close-up [suggested] | Set the scale in the keyframe |
| P10 | Fights, punches and fast action fail (20+ takes) (`1qa3yy6`, `1skfi57`, `1q9w0vh`) | Describe the physics in plain words ("closed fist accelerates…") instead of "punch" [suggested] | Not our content; any sudden event is made in the edit (standard S14) |
| P11 | Too theatrical acting; mouths over-exaggerated; cartoon lip-sync (wide mouth, teeth) (`1r9zevr`, `1qby2s0`, `1rkf538`) | Write "says, matter-of-factly", "quiet, calm" [suggested]; format as `Name (quiet, calm): line` [suggested] | Add a delivery word to every line ("quietly, matter-of-fact") |
| P12 | Herbivores turn violent; "dazzling" light effects appear | Another model for that shot [worked] | — |
| P13 | Clock and watch hands melt (`1pyzohi`) | — [none] | Avoid moving fine mechanisms; static insert |
| P14 | Omni 15 s clips do a "wipe" mid-clip and change the character (`1xplc2k`) | Keep Omni to 8–10 s (Flow's own advice) [suggested] | Omni ≤10 s (we are free-tier anyway) |
| P15 | Omni ignores edit instructions and adds things; video-to-video returns the same clip and charges (`1tze7cc`, forum 173729) | — [none] | No Omni edits or video-to-video |

## 3. Continuity between clips (joins)

| # | Problem | Others' solution | Our action |
|---|---|---|---|
| J1 | Continuity breaks across cuts (geography, performance, momentum) (`1qohxuh`) | Use Veo as a "camera restaging device": hold the characters still, move the camera, grab the frame that matches the next setup, rebuild it in Nano Banana [worked] | Useful for new angles of the same moment (covering dialogue) |
| J2 | A seamless loop stutters at the join | Cut one extra frame; a fast crossfade [worked]. **The Flow editor sometimes shows the WRONG last frame**: extract it yourself [suggested] | We take the last frame with ffmpeg (already) |
| J3 | Ocean or water speed changes between clips | Make the background once; key the subject in post [suggested] | One ambience plate per location |
| J4 | Quality falls with every extension (`1rhjlnu`) | — | No Extend |
| J5 | Stitching clips is painful | Build an **animatic first**: frames on the timeline over the audio before animating [worked `1x9tqye`]; plan the shot list, test one shot, rough cut early [suggested `1wuxq2g`] | Our M1 (animatic before credits); do it for S15 |

## 4. Voice, speech, audio

| # | Problem | Others' solution | Our action |
|---|---|---|---|
| V1 | **The wrong person says the line**; long dialogue split between two characters; the character speaks the narrator's lines; one person says all the lines in mirrored cuts (`1qlrkg3`, `1q4i3w9`, `1x0frg6`) | Name each speaker by clothing and colours [suggested `1xgbndz`]; shoot coverage, one speaker per clip, close-ups and reverses in batches [suggested `1qlrkg3`]; narrator never in the Veo prompt; add it in post [suggested] | One speaker per clip; singles or over-the-shoulder; speaker = look + side; narrator only in the edit (already) |
| V2 | The voice changes between clips; an accent appears (the 3rd clip goes Australian) (`1xc5cry`, `1r8sz6q`, `1rja63d`) | Name the character AND describe the voice (age, gender, style) the same way each time [~95% for one user `1r8sz6q`]; generate several takes and pick the closest [suggested]; voice-to-voice in post (ElevenLabs) keeps the timing and lip-sync [suggested] | Fixed voice sentence per character in the bible; compare pitch per line; fallback: our own voice over a reaction shot |
| V3 | Omni keeps the voice only when NO reference image is supplied (`1w6nnxs`) | — (conflicting reports) | Test it before relying on it |
| V4 | Custom voices ignored (a generic accent instead) (`1vn74av`) | Re-create the character in a new project with the same voice text [worked] | Note for when we use @Voice |
| V5 | Script not followed: different sentences spoken; "what?!" refused; the cadence became robotic after an update (`1rplkxf`) | — [none] | Short lines; Whisper per line; retake |
| V6 | **Unwanted background music** despite "no music" (`1u17z87`, `1um81pi`, `1qjaaaj`) | A detailed "Audio requirements" block listing the wanted ambience [worked for 3 videos, then failed]; **describe a quiet ambience instead of negatives** [suggested]; mute or separate in post [worked] | `Ambient noise:` line; Demucs vocals only (already) |
| V7 | Audio ends abruptly (Omni); audio errors on long clips; "Audio generation failed" | "Return silent videos"; retry later [suggested] | Speech lock line; ≥0.5 s tail; check the last word |
| V8 | Lines break across clips | End a sentence with "..." where Veo should pause, and continue in the next clip [suggested `1r8sz6q`] | Split lines at natural pauses |

## 5. Refusals and policy false-positives

| # | Problem | Others' solution (legitimate rewording only) | Our action |
|---|---|---|---|
| R1 | **"Prominent people" on characters made in Flow itself** or on your own face, ~44% of takes for one user (`1tlighz`, `1w7wi68`, `1xpjrco`) | Say the characters are fictional and made up [worked for some]; zoom out slightly on the source image [worked `1vmnz7c`]; Veo passed where Omni failed [worked] | Our JPEG re-save; keep faces fictional; try Veo Lite when Omni refuses |
| R2 | A real-sounding NAME in the dialogue triggers a block (`1xib4y0`, `1tze7cc`) | Change the name to a generic label ("The Keeper") [worked] | **Character names in spoken lines are short and common; never a real person's full name** |
| R3 | Adults flagged as minors; "girl" triggers it (`1wwv4fb`, `1xgbndz`, `1wqkp9w`) | Use "woman/man", state that all are adults, describe neutrally [suggested]; JSON-structured prompts (−95% failures for one user) [worked `1xgbndz`] | No age words for teens ("young man", not "boy"); children small and calm (12-05 rule) |
| R4 | A harmless action is read as dangerous ("digging a hole" blocked) | Add the benign purpose: "digging a hole to plant a tree" [worked `1usxbjy`] | Give each action its everyday purpose |
| R5 | Something that passed yesterday is blocked today; the same prompt passes 1 in 15 (`1tqx7qm`, `1s8o47s`) | Retry [worked sometimes]; the Retry button on a fully blocked batch [worked `1wqkp9w`]; 1 image per prompt, not 4 [worked `1wot8x5`] | Retry once, then reword; never loop retries (it triggers "unusual activity", `1t5j82d`) |
| R6 | "Third-party content" (copyright) on close-ups of original characters (`1wisgp4`) | Veo instead of Omni [suggested] | — |
| R7 | One blocked frame kills the whole batch (`1wqe5yo`, `1wppavw`) | Stop using the agent; run shots one by one [suggested] | Our runner is one-by-one (already) |
| R8 | Words in file names can trigger filters ("woman" in an image file name) (`1rct77x`) | Rename the files neutrally [suggested] | **Upload frames with neutral names (K04e.jpg; already)** |

## 6. Platform, credits, rate limits

| # | Problem | Others' solution | Our action |
|---|---|---|---|
| L1 | "Unusual activity" / "requesting too quickly" / forced logout, even for Ultra users (`1udf18y`, `1wpl43j`, `1tifnvj`) | Clear the Flow site cookies [worked ~95%], or all Google cookies and log in again [worked]; **queue max 2 generations, start the 3rd only when one reaches 50%** [suggested `1qgsl7w`]; wait 1–2 min between generations [suggested] | Our ≤3/account/run + 60–90 s pauses; add a cookie-clear step for flagged accounts |
| L2 | Fails at 1–4% or 99%; "taking longer than expected" (`1vu2kpu`, `1qc07ck`, `1ryw1qz`) | Enable History in Labs [worked]; **switch to Veo Lite when Fast stalls** [worked]; leave the project and come back: the render is often already there [worked `1svj0be`, `1sg2wq0`]; refresh [worked sometimes] | Runner: on a 99% stall, reopen the project and look for the tile before retrying (saves credits) |
| L3 | Credits charged for failed takes | Refunds within an hour, sometimes days; complain with screenshots [worked `1wotfzi`] | Log every take (flow_credits) |
| L4 | Blank or black video with no audio after charging (Vids/Flow) (`1rcdatw`) | — [none] | Check every download (duration, non-black) at once |
| L5 | Billed length differs (11 s gives 10 s; 15 s Omni = 60 credits) (`1y66shn`, `1xpnahq`) | — | Read the cost text before generating (flow_videomode check, already) |
| L6 | Media upload fails for days ("something went wrong loading your media") (`1szifls`) | Re-save as JPEG/PNG [suggested]; Safari: paste the image into the prompt box [worked `1tjn7u9`] | JPEG q95 uploads (already) |
| L7 | Aspect ratio flips when editing (landscape ↔ portrait) (`1vwtsxz`, `1vt4y5c`) | — [none] | Check 9:16 on every download |
| L8 | Upscale fails or comes out shaky; a daily upscale quota of ~150 (HTTP 429) | Wait or refresh [worked] | No Flow upscaling |
| L9 | No seed: a good 360p test cannot be re-made in HD (`1xpnahq`) | — [none] | A 360p test is only a test; the keeper is generated fresh |
| L10 | Prompts that worked on Omni 1.1 fail on 1.2 (`1xru0ua`, `1xqkgmw`) | Save the working prompts and outputs [suggested] | Keep a control prompt per model (P3) |
| L11 | Agent mode loops, rewrites scenes, burns credits (`1wjt0px`, `1wi0xsp`) | Turn the agent off [worked] | flow_agent_off (already) |
| L12 | New accounts show "You don't have access" (`1wso7fr`) | Age verification, or wait 1–2 weeks [suggested] | — |
| L13 | **Free Omni via Google Vids** (workspace.google.com): reported 50 free videos/month with a Gemini watermark | UNVERIFIED [suggested `1yaxpmk`] | Worth a test later (owner decides) |

## 7. Nano Banana (keyframes)

| # | Problem | Others' solution | Our action |
|---|---|---|---|
| N1 | 2.1 rewrites the prompt ("Modifying prompt"), ignores or reverses instructions, ages faces, plastic look (`1x0frg6`, `1xdg16s`, `1y2k6bh`) | **NB 2 Lite is the most faithful to references** [suggested `1x82gvj`]; NB Pro for photoreal style [suggested]; Gemini with minimal thinking does not rewrite [suggested] | Test Lite vs 2.1 on one S15 edit; keep the best per job |
| N2 | Many references confuse it | Fewer references, and point at them: "the window looks exactly as in the third reference image" [suggested]; one body image (face hidden) plus front and 3/4 face images [suggested] | Name which reference is for what |
| N3 | Test a reference: if ChatGPT cannot describe it clearly, Nano cannot use it [suggested] | — | Quick check for unclear REFs |
| N4 | Long edit chains degrade quality; compression on edits | Go back to the original image when quality slips [suggested] | Edit from the approved frame, never a chain of many edits |
| N5 | A 15° camera change ruined the image; new aspect ratios only on 2.1 | — | Keep camera changes for new keyframes, not edits |

## 8. Physics and objects (from tests and blogs)

| # | Problem | Solution | Our action |
|---|---|---|---|
| X1 | Pouring liquids fails in every model (TEST novoads) | Show before/after | No pour shots |
| X2 | Hands cannot grasp; objects pass through; two-person contact fails | START = before contact, END = after; intercut singles | Towel/glass hand-offs as 2 shots |
| X3 | Wheels float; cars follow impossible paths | Simple motion; vehicle small | Scooter shots static or short |
| X4 | Animals glide; legs change | Side view, short | For animal stories |
| X5 | Text, signs and logos turn to gibberish; subtitles appear | Text added in the edit; colon dialogue | Already our rule |

## 9. Workflow tips users say work (no problem attached)

- Use Veo Lite as the workhorse; Omni 720p only for key shots (`1y66shn`).
- Stills first, video second, moving back and forth (several posts).
- Use Gemini (no credits) to refine prompts before Flow (`1wqe5yo`).
- Animatic on the music or voice first (`1x9tqye`).
- Expect ~3–15 takes per usable shot (one user: ~15 takes per shot over 20+ min of video). Budget for it.
- Segment-to-segment prompt tweaks are faster and more consistent than rewriting (`1wqe5yo`).
- Prompt order: style → camera → timing/environment → static objects → interactive objects → characters (`1ud0os2`).

## 10. Top changes for us from this research (to do, owner OK needed)

1. **Doors:** Veo over-animates them (P1). Every door is shut and still, out of frame, or the shot cuts before it moves. (This is S15's lift and door problem.)
2. **Wrong-speaker fix (V1):** singles or over-the-shoulder shots, one speaker per clip, speaker = clothes + side, narrator never in a prompt.
3. **Short clips (P6, P7):** 4–6 s for actions, so the middle part is not the only part that moves.
4. **Runner fixes:**
   - On a 99% stall, re-open the project and look for the tile (L2).
   - Check that the frames and chips are really attached (C3).
   - Check every download for black or wrong aspect ratio (L4, L7).
   - Enable History on all accounts (C3, L2).
5. **Names in speech (R2):** never a real full name; neutral file names (R8).
6. **Voice bible (V2):** one fixed voice sentence per character, the same in every clip.
7. **Test Nano Banana 2 Lite** for keyframe edits (N1).
8. **Animatic before credits** (J5) for the S15 redo.

## Sources

**Reddit posts** (reddit.com/comments/<id>), read 2026-12-07:
1xib4y0, 1tqx7qm, 1xfun0y, 1w847iq, 1xvf0ia, 1wwv4fb, 1xru0ua, 1x3w8ho, 1x82gvj, 1ultfv3, 1wde2hx, 1xgrbdf, 1udf18y, 1y2h234, 1q9w0vh, 1sgwtkn, 1tze7cc, 1qohxuh, 1r9zevr, 1qja46m, 1skfi57, 1tjhidu, 1qa3yy6, 1qby2s0, 1w8s8aw, 1wrx6pu, 1y0w0x0, 1u1f6no, 1x3qvd5, 1x3s1ql, 1wnxj97, 1tlighz, 1y2k6bh, 1wisgp4, 1xctk1w, 1y66shn, 1umctx5, 1wpl43j, 1wso7fr, 1tjn7u9, 1tifhad, 1uoyyg2, 1ulrfkh, 1xt2by6, 1t3z4fj, 1wspibz, 1vl46c7, 1vcdwlz, 1w9fnh3, 1vt4y5c, 1sio2lx, 1umecnj, 1w9uhtk, 1vn74av, 1w7wi68, 1xpjrco, 1x1syjq, 1u9x2ez, 1wjt0px, 1ycmih7, 1xpnahq, 1ye2wpc, 1ws5m2g, 1tifnvj, 1xrcvcu, 1yaxpmk, 1xsqqdp, 1vwf5p3, 1vgb44j, 1va1zp8, 1v5hn1s, 1ufjy31, 1vxos8o, 1tlu16h, 1vwtsxz, 1y6kwhw, 1wi0xsp, 1wahd46, 1xgbndz, 1wako8l, 1xhrpdx, 1uzcd9k, 1u9wy0k, 1xplc2k, 1xdg16s, 1x9tqye, 1wqe5yo, 1w6nnxs, 1xc5cry, 1xp57pb, 1wp35nx, 1qlrkg3, 1rplkxf, 1v4rohu, 1vy8u74, 1w4ivif, 1vu2kpu, 1qjaaaj, 1sg2wq0, 1rftbk8, 1svj0be, 1u31mwu, 1vana1v, 1ust23u, 1wuxq2g, 1wz5fes, 1q1vubk, 1x9tivy, 1vn953j, 1ud0os2, 1u17z87, 1um81pi, 1pyzohi, 1r77fzv, 1s58ccc, 1r7c097, 1t2o3kn, 1rhjlnu, 1qc07ck, 1ryw1qz, 1tkeofj, 1rkf538, 1rblm3y, 1r73lxb, 1pkur9w, 1szifls, 1rcdatw, 1s8o47s, 1ry0kog, 1q4i3w9, 1rct77x, 1rja63d, 1r8sz6q, 1tv571d, 1xqkgmw, 1x3eiqm, 1x7nydb, 1xqz3g6, 1ub2449, 1vkqh16, 1xwnvtj, 1wotfzi, 1ya56v1, 1raf3fn, 1qgsl7w, 1x0frg6, 1wot8x5, 1wqkp9w, 1x1y49m, 1wppavw, 1xv58e1, 1xv3pae, 1v41gez, 1vmnz7c, 1usxbjy, 1y3hurs, 1xuj2vm, 1t5j82d, 1q5fqhq

**Google forum** (discuss.ai.google.dev/t/…): 147374, 146264, 173729, 173721, 173328, 107599, 107902

**Google official:** support.google.com/flow/answer/16353334, /16352836 · Vertex video best-practice, prompt guide, first-and-last-frames · cloud.google.com Veo 3.1 prompting guide · deepmind.google Omni and Veo prompt guides

**Journalists, tests, blogs:**
- technologyreview.com 2025-07-15 (subtitles)
- novoads.ai physics test
- arxiv 2512.14691 (MMGR)
- kinetix.tech
- aimensa.com
- invideo.io (contact)
- imaginary.app (errors)
- dramapixel.ai
- eachlabs.ai
- hackernoon (9:16)
- community.adobe.com (Premiere decode)
- github.com/ulmeanuadrian/kie-mcp/issues/1 (accent)

**Evidence warning:** Reddit and forum posts are single users' reports. "[worked]" means one user said so; it is not a controlled test.
