# Veo dialogue playbook (lip-sync dialogue shots in Google Flow)

> **2026-12-10: MASTER_CINEMATIC_DIRECTOR.md is the rule authority.** This file is kept as evidence and detail. Where it disagrees with the master (see its §19 superseded register), the master wins.

Status: **MANDATORY for every dialogue shot** (owner, 2026-11-26: "make it your training session, you should not make these kinds of mistakes in future").
Sources: owner's idea (1 s before every line, calculate the exact dialogue seconds, remove lag, then join), ChatGPT (chat https://chatgpt.com/c/6b083f62-15a0-83ee-ba15-bfc51f533264) and Gemini (https://gemini.google.com/app/c4e08140ec7ba625), checked against our EP001 test clips.

## 1. Mistakes made on 2026-11-26 (EP001 S01/S02 test), never repeat
| # | Mistake | What the owner saw | Cause | Rule now |
|---|---|---|---|---|
| M1 | Keyframe D02b asked for "boy's mouth slightly open as if speaking"; D01 had the girl's mouth open | Lip-sync swapped at the join: boy's lips moved on the girl's words, the girl's lips were open on the boy's words | Veo animates towards the End frame, so an open mouth in a keyframe = lips moving | **Every keyframe: ALL mouths closed, neutral listening face** (§3) |
| M2 | Trusted "for the first second nobody speaks" | First syllable of "வேணாம்" cut | Veo ignores plain silence wording and starts speech at frame 0 | **Physical 1 s action beat + timestamps** in the prompt, and a measured QA gate (§5); a clipped clip is regenerated, never "fixed" in the edit |
| M3 | Start frame of clip 2 was not the end of clip 1 | Positions/pose jumped at the join | Clip 1 had no End frame | **Clip N End frame = clip N+1 Start frame** (Frames mode Start + End) |
| M4 | Fixed-coordinate download, image mode left on, failed tile left in the grid | Wasted runs (no credits lost) | Tool assumptions | flow_dl_first.js; run flow_videomode.js before every Veo run; delete Failed tiles first |
| M5 | Said "all 50 credits used" without checking | Wrong status to the owner | Did not read the balance | Run `node tools/flow_credits.cjs snapshot` before stating credits |
| M6 | Uploaded a Veo frame showing children | Flow policy block ("harmful content related to minors") | Flow blocks uploaded child images | Never upload child images; make every child keyframe in Flow (Nano Banana, 0 cr). Never try to bypass |

## 1b. Results of the v5 test (project 8e5f989f-f202-45d6-933a-d41e6432b8f0, 2026-11-26)
- Closed-mouth keyframes + "SPEAKER: X ONLY … lips closed" = **lip-sync swap FIXED** (A_S01 girl, B_S02 / B2_S02 boy; listener lips closed in every 0.5 s frame).
- End-frame chain + measured join (tools/qa/dialogue_join.py) = **pose matches at the cut** (preview_v5_S01_S02.mp4, Telegram 564/565).
- **Timestamps / "silence" / crow + sigh beats do NOT delay speech.** Boy line starting with "வேணாம்": speech at frame 0 in 5 of 5 takes (first-30 ms −14 to −28 dB). Girl line starting with "அண்ணா": 0.15 s onset, word whole. So never rely on a lead beat: assume the first 0.1–0.3 s of the first word can be lost.
- **SOLVED (owner chose (a), 2026-11-26):** "ம்ஹூம், வேணாம்…" → B3_S02 starts silent (0.17 s), hum 0.17–0.72, வேணாம் whole 1.04–1.60; final preview_v5b_S01_S02.mp4 (Telegram 566/567). **Rule: if a line starts with a key word and Veo clips it, propose a natural non-word lead sound (ம்ஹூம், ச்ச், அட, ஐயோ…) to the owner; never change approved text without the owner's OK.**
- Fix candidates considered: (a) put a natural non-word refusal sound first ("ம்ஹூம், வேணாம்…" / "ச்ச், வேணாம்"), which Veo may clip without losing meaning; (b) reorder so the line does not start with the key word.

## 2. Shot rules
1. **One speaker per clip.** The other child is a silent listener: "lips closed, pressed together, listening, no mouth movement".
2. Line length: speech ≤ 6.5 s in an 8 s clip (1 s lead beat + line + ≥ 0.4 s tail). A longer line is split into two clips at a natural pause.
3. Screen direction is fixed for the whole scene (EP001 lane: girl LEFT, boy RIGHT, ONE dog). Every prompt repeats it.
4. Coverage: same-angle two-shot for continuity (owner's choice). Optional later: close-up per speaker + a silent reaction shot, which hides joins and is safest for lip-sync (ChatGPT's and Gemini's preference).
5. All clips of one scene come from ONE Flow account/project (child images can't be moved between accounts).

## 3. Keyframe rules (Nano Banana, 0 credits)
- Make each keyframe from the previous one ("exact same scene, camera, lane, light; same positions; change only: …").
- Every keyframe prompt ends with: **"Both children silent, lips closed, calm breathing, no open mouths."**
- Look at every keyframe before use: mouths closed? positions? one dog? same clothes?
- Chain: K0 (opening) → clip A (A speaks) → K1 → clip B (B speaks) → K2 … Clip X = Start K(n), End K(n+1).

## 4. Veo prompt template (one speaker)
```
Same lane, same light, static camera. <A> stays on the LEFT, <B> on the RIGHT. Only ONE <dog>, no other people or animals.
SPEAKER: <A> ONLY. <B> does not speak, whisper or move his/her lips at any time; <B>'s lips stay closed, he/she reacts only with the eyes.
[00:00-00:01] Silence. Both mouths closed. <A> <does a small physical action: takes a breath / glances at the dog / lifts the hand>.
[00:01-00:0X] <A> speaks in Tamil, <voice: age, pitch, emotion>, natural village Tamil, saying the first word "<first word>" fully:
"<exact line, commas not …>"
[00:0X-00:08] Silence. Both mouths closed. <end pose = next keyframe>.
Audio: only <A>'s voice and quiet village ambience. No music, no background score, no narration, no other voices, no subtitles, no text.
```

## 5. QA gate after every clip (before the owner sees it)
Run `tools/qa/dialogue_join.py check <clip>` (Demucs vocals + measurements):
1. Whisper transcript = the line (first word present).
2. **Onset:** first-30 ms RMS < −35 dB AND speech starts ≥ 0.03 s (2026-11-26: 0.15 s and 0.05 s were too strict; a silent first 30 ms is the real test) → else REGENERATE (the syllable is gone).
3. Speech ends before 7.8 s (not cut at the end).
4. Lip check: face sheet every 0.5 s; the listener's mouth is closed while the speaker talks → else REGENERATE.
5. Pitch fits the age (girl 6 ≈ 300–400 Hz, boy 10 ≈ 250–320 Hz).
6. Positions and dog count match the scene.
7. Log credits: `node tools/flow_credits.cjs gen <u> <clips> <kept> EP00X "<note>"`.

## 6. Edit rule (calculate, trim lag, join)
- Speech times come from the generated audio (VAD on the Demucs vocals), never from the script.
- Keep 0.15 s before the first syllable and 0.25 s after the last one; the silence between two speakers totals ~0.5–0.7 s (natural reply gap).
- The clip that ends on the shared keyframe keeps its tail up to that frame where possible, so the poses match. Trim the lag from the next clip's silent lead beat.
- Clean cuts between dialogue clips (no audio crossfade over speech); a ≤ 4-frame video dissolve only if the framing shifts.
- Veo music: always remove with Demucs (`tools/venv_demucs`, `--two-stems=vocals`), then voice only or our humming bed, as the owner chooses.
- The whole join is done by `tools/qa/dialogue_join.py join` (§5 checks + cut times printed).

## 7. Before spending credits (checklist)
☐ Line final and approved ☐ One speaker per clip ☐ Speech ≤ 6.5 s ☐ Keyframes made, mouths closed, positions checked ☐ End frame = next Start ☐ Prompt has the SPEAKER/listener lock, timestamps, the 1 s action beat, the no-music line ☐ Flow in video mode, Veo 3.1 Lite, 10 cr shown ☐ Credits read with snapshot ☐ Account = the scene's account ☐ ChatGPT/Gemini review of the prompts done for a new shot type

## 8. Continuity bible + chain for the WHOLE film (owner 2026-11-26: "maintain the chain between each clip, no confusion in house/background from beginning to end")
Mandatory for every episode, before the first keyframe:
1. `episodes/<EP>/04_continuity/bible.json`: fixed text blocks for style, light (direction + exposure + white balance), every set (house, door, roof, props and where they stand), every character/wardrobe, the dog(s), fixed positions/screen direction per set, voices, the account per content type.
2. `04_continuity/shots.json`: every keyframe (id, refs, same_as, action only) and every clip (start key -> end key, line, speaker, listeners, lead action, end pose), plus edit notes for each cut between setups.
3. `python3 tools/build_prompts.py episodes/<EP>` writes ALL prompts from those blocks. Never type a description by hand; change the bible and rebuild.
4. ChatGPT reviews bible + shot list as a continuity supervisor before any credit (EP001: 15 fixes, e.g. the clay pot's journey, tumbler filled on camera, no ping-pong keyframes, man LEFT / dog RIGHT, khuff shown from the first frame).
5. Images first (0 cr) for the whole chain; check each one: positions, props, one dog, mouths closed, the man's face never visible (zoom in!). EP001 H6 was remade twice (khuff on the back like a bag = wrong per the hadith; side view showed cheek and nose = wrong); top-down solved it.
6. `tools/run_clips.sh <EP> <u> <clip ids…>` generates clips in order, logs credits and runs the QA check on each. **Run ONE clip of every new shot type first and check it (owner 2026-11-26, credit waste); only then the rest. Use accounts in refresh order so no credits expire.**
7. Accounts: everything with the children stays in the account where they were made; content with no children (the hadith flashback) goes to another account in ONE project.
8. Flow UI in a new account: close the welcome dialog, close the Agent side panel, and switch the spark (Flow Agent) toggle OFF before running tools.
9. **Figures whose face must never be seen (the man in a hadith):** Veo turned him round mid-clip in V03 and V04 (face fully visible) although both the start and end frames were back views, because the clip asked for a big movement in between (climbing out, turning to the dog). Rules: (a) start and end frame in the SAME back/top pose, small movement only; (b) the prompt says "he never turns around, never looks up or towards the camera, his face is never visible"; (c) split big actions into several small clips or use a still with a slow camera move; (d) check every 0.5 s frame by eye (tools/qa/no_face.py is only advisory); (e) a clip that shows the face is cut to its safe range or regenerated, never used whole.

## 2026-11-28 EP002 (C1 3D animated style) results
- The "ப்ச்… / ம்…" lead fixed the frame-0 onset for Rafi (C01) and the V.O. C05, but NOT for Abba C08 (Veo dropped the hum and spoke at frame 0 again). In both C08 takes Whisper heard the first word complete → accept when Whisper has the first word; don't burn a third take.
- Wide shots with a walk (C14 K12→K13): Veo invented a FIFTH person walking in from the yard + extra spoken words. Prompt must say "EXACTLY N PEOPLE… nobody enters… says ONLY the given line once".
- Veo may improve blocking on its own (C15: Kabir stood up and joined the two on the step); accept when it is still the same cast and tells the story better.
- An account's first upload shows the Rights dialog (u/3) → only the owner clicks it; the runner must skip that account (RIGHTS DIALOG) and move on.
