---
name: ilm-video-studio
description: "The owner's complete, current video playbook (updated 2026-12-08 after S15 'A Good Word' was approved and posted): Tamil hadith Shorts in projects/islamic-asmr made with Google Flow/Veo clips from our own keyframes, Gemini TTS voices, nasheed bed + foley, a 3-language hadith card, English platform end card, a Tamil safe poster and posting to 5 platforms. One load = all rules, steps, tools, accounts and the never-repeat list, so memory need not be searched each time. Use for ANY video request: a new Short/episode (S16+), hadith or Quran videos, promo Shorts or ads, kids or animation videos, dubs (EN/HI/TA), posters, publishing, 'make a new video', 'use veo', 'flow', and whenever the owner sends feedback on a video pilot. ALWAYS load it first, automatically, whenever the owner wants to make, fix, dub or post any video (also in Tamil: 'வீடியோ', 'புது வீடியோ', 'அடுத்த வீடியோ', 'ஷார்ட்ஸ்')."
---

# ILM video studio playbook (current: S15 method, 2026-12-08)

Owner goal from 2026-12-08: **as fast as possible, no repeated mistakes, no repeated AI work.**
The repo is the source of truth; this skill tells you what to read and do in order.
Old Nov-2025 nature/ASMR pipeline (plates, growth renderer): `references/legacy_pipeline_2026-11.md` (only for no-human nature videos).

## 0. Start of every video task (5 min, in this order)
0. **`projects/islamic-asmr/docs/studio/MASTER_CINEMATIC_DIRECTOR.md` FIRST (2026-12-10): the one rule authority; older rule files are evidence; its §19 lists superseded rules, §6 the shot card, §12 the START→END→NEXT START gate.**
1. `projects/islamic-asmr/docs/studio/ERROR_LOG.md` (owner ORDER 2026-12-07: read first, log every new error the same day).
1b. `docs/studio/FLOW_SITUATION_RULES.md` (owner 2026-12-09: situation → defect → working wording; lint S20–S27 enforce it) — read before writing ANY prompt.
2. `docs/studio/MISTAKES_LIBRARY.md` (every owner correction) and `docs/studio/EPISODES.md` (never repeat a concept / setting / incident).
3. `docs/ai/00_MEMORY.md` last ~15 lines (state + next step).
4. `docs/studio/PIPELINE_SPEED_PLAN.md` (target 2–2.5 h per film).
5. Template episode = `episodes/S15-good-word/v2/` (copy its scripts, never re-invent).

## 1. Content rules (hard)
- Format: Tamil narrated cinematic Short, ~35–65 s, 9:16. Structure: present-day emotion/conflict → kind act or lesson → hadith flashback or hadith line → change. Never a lecture.
- Concept = how Islam benefits personal + public life NOW, not only the hereafter. **Owner pattern 2026-12-08: a Muslim PRACTISES one teaching, a non-Muslim (friend/shopkeeper/colleague) sees the benefit and asks "why?", the hadith is the answer, the non-Muslim's view changes. Goal: non-Muslims learn what Islam is.** **MAIN MOTIVE (owner 2026-12-08): prove Islam is NOT an old/outdated religion — a 1400-year-old teaching solves a MODERN problem (social media, trolling, rumours, epidemics, worker rights, stress); a non-Muslim voices the "old religion" doubt and the story disproves it; close line: "1400 ஆண்டுகளுக்கு முன் சொன்னது… இன்றும் புதியது."** **Emotional format (owner 2026-12-08): PARALLEL TIMELINES — the "what if" bad path first (he drinks → accident → loses legs, job, marriage; aftermath only, no crash/blood), rewind at the decision moment, the Muslim friend stops him, the good path, then his realisation + hadith.** Always present DEVELOPED stories (hook, beats, Tamil lines, shots), not one-liners.
- Hadith: Muttafaq ʿalayh only (Bukhari AND Muslim), verified wording at source (sunnah.com EN, published Tamil translation); visual details must match the narrations. **Every video ends with the hadith.**
- Never depict the Prophet ﷺ, Companions, angels, Allah, Paradise/Hell. Flashback people from behind.
- Cast: young adults 18+ ("young adult, 18" in prompts; Flow blocks minors). 2–3 people, max 2 per shot. India = right-hand drive.
- Look: realistic animated VIDEO (Veo clips) always; stills are only keyframes. Not childish, not slow, no silences ≥0.6 s.
- No burned-in subtitles/text in the film (multi-language). Only the hadith card + end card.
- **Show the FULL script (every spoken line + every shot + cards + sound) in the reply and get an explicit OK on that version before any image/voice/Flow work.**

## 2. Production steps (S15 method)
1. **Script + shot list** from the S15 template: `SCRIPT_v8_owner_order.md`. Per line: who speaks, whose mouth is visible, shot type (WIDE knee-up / OTS waist-up / SINGLE chest-up). Emotional lines = visible speaking face with acting.
2. **Owner OK on script.**
3. **Refs + locations:** **every positive Muslim young man = the OWNER'S OWN FACE (owner 2026-12-08): upload `assets/cast/owner_hero/owner_portrait.jpg` + `owner_full_1.jpg`, prompt starts "Use the uploaded photos as the exact identity of this man…"; never for a negative role.** One character ref per person on a plain background, one master plate per location (Flow Nano Banana, 0 cr). Save Flow characters so voices stay the same.
4. **Keyframes** made directly from the location master (avoid long chains), 3 Chromes in parallel. Run `python3 tools/keyframe_inspect.py`, fill `docs/studio/KEYFRAME_GATE.md` (zoom every face, hand, door, text). Rejected images → `rejected/` + `tools/flow_rejected_list.txt`.
5. **Owner OK on the keyframe sheet** (one sheet, Telegram).
6. **Clips** (Veo/Omni, 720p) across the 3 Chromes, outside 19:30–22:30 IST (`tools/flow_peak_guard.cjs`). Prompts pass `tools/flow_prompt_lint.py` (motion-only, START/END frames, "Ambient noise:" line, 1 s silent lead, ≥1 s spare length). Check each clip at once: first frame = START, Whisper of the line, 4 fps frame sheet (no extra people, bindi, burned text, morphing, gestures). Log every take: `node tools/flow_credits.cjs gen <acct> <n> <kept> <project>`.
7. **Voices:** Flow character voices for on-screen lines (keep the clip voice if the owner liked it); narrator = Gemini TTS "Knox storyteller" (voice D). AI Studio: one tab per voice, loop lines, never a tab per line; heavy load → Hassan PC CDP 9422.
8. **Build:** copy `08_production/build_v8.py` (SEG shot list, speed map 1.10–1.12x on busy speech, flashback narration 1.0x, speech-pause middles 2x, foley tied to visible events, nasheed beds 499776/499783 sidechain-ducked). Render once from originals with one speed map, never chained re-encodes. Check ffmpeg return codes and measure the output.
9. **Hadith card over the video** (EN + TA + HI, header/reference English): `EXTRA=0 DIM=0.75 CUT=<end> NOCTA=1 python3 09_poster/make_endcard_3lang.py in.mp4 base.mp4 <start_s>`. ﷺ in NotoNaskhArabic; Tamil writes (ஸல்).
10. **Platform end card** (channel name + like/share/subscribe, English only): `brand/endcards/endcard_<p>_en.png` → `10_publish/make_platform_files.sh` → `<name>_{yt,fb,ig,x,th}.mp4`. Nasheed under the card, −17 LUFS, peak ≤ −1.5 dB.
11. **QA before sending:** run `tools/qa/clip_gate.py` (on Hassan PC) + `tools/qa/gemini_judge.py` on every clip and the final film; nothing FAIL is sent. Whisper every line in the FINAL file, A/V sync per line (speaker on screen, gap ≤0.3 s), frame sheet by yourself. Send ONE complete film (never samples) to Telegram for OK.
12. **Poster** (Tamil only, S13 layout): top tilted line = black ribbon white text + yellow box; Nabimozhi seal right; bottom red ribbon then yellow ribbon; yellow source line. Title = advice line, not a question. Make ≥5 text-free candidate images from the film's frames for the owner to pick. Cover for YT/FB/IG = `_ig_safe` version (text y≈300–1560); full-height only as X/Threads first 0.5 s. Scripts: `09_poster/v8/add_title_s15_ref.py`, `make_poster_final.py`.
13. **Text files** in `10_publish/`: YT title + description in ta/en/hi; FB/IG/Threads/X caption Tamil; every description says "no music, only nasheed (voice humming)"; tags; pinned comment.
14. **Publish only on owner OK.** Tick `docs/PREPOST_CHECKLIST.md`. Tools: `yt_upload_islam.cjs`, `yt_finish_islam.cjs` (altered content = yes, not made for kids), `yt_set_thumb.cjs` (safe poster), `yt_lang_title.cjs` (EN+HI title/desc), `yt_comment_pin.cjs`, `islam_post.cjs` (FB cover BEFORE sharing: it cannot be changed later; IG AI label on, never Escape in IG composer). Save links to `10_publish/posted.json` + 00_MEMORY.
15. **Hindi/English dub** (when asked): bed from the original build stems warped with the same speed map (never Demucs no_vocals), long lines continuous, tempo ≤1.3, gap check vs Tamil track. S15 scripts: `11_dub/`.

## 3. Flow accounts and credits
- 22 accounts ≈ 1100 cr/day: u/0–9 (Chrome 9336), p2/1–8 (Chrome 9338, `~/.config/ilm-flow2-chrome`), h/0–4 (Hassan PC via CDP 9422 tunnel). Nano Banana images = 0 cr; Veo Lite ~10 cr/clip; Omni 1 cr/s at 360p, 3 cr/s at 720p.
- Owner says "flow balance" → `node tools/flow_credits.cjs balance`; show only accounts with credits now. Never browse to check.
- Pacing: ≤3 clips per account per run, 60–90 s between submits, stop an account that shows "unusual activity". New accounts: 1 clip on day one.
- Before saying "wait for tomorrow", check every account that holds the episode's characters.

## 4. Browser rules (owner ORDER)
- Background CDP tabs only, never focus the window. Open a tab only when needed, **max 3 tabs per Chrome**, one per account; close each job's tab when done (log URLs in `docs/studio/closed_tabs_YYYYMMDD.txt`). Never close the last tab. Count tabs before and after each batch. The tab janitor timer runs every 5 min.

## 5. Talking to the owner
- Reply in Tamil, short; greet with "Assalamu alaikum". Questions while away → Telegram in Tamil (`ilm_tg_html.sh`); no summaries to Telegram. Reminders go to `ilm_reminders.py`, not into replies.
- Owner reviews the videos; no ChatGPT/Gemini review loops. ChatGPT/Gemini = advice only, Claude decides. Always say SAMPLE vs FULL film.

## 6. Self-update rule (owner 2026-12-08, standing)
Every error, mistake or owner correction found during any video work is written the SAME DAY to:
1. `docs/studio/ERROR_LOG.md` + `MISTAKES_LIBRARY.md` (full detail), AND
2. **this SKILL.md**: one line in the right section (or in §7 below if no section fits); change a step when the method changes. Keep it short; detail stays in the repo docs.
Do it at once when captured, not at the end of the session.

## 7. New lessons (one line each, newest last)
- 2026-12-08: owner-voice chain = Demucs vocals → UVR DeEcho on the SOURCE → Seed-VC (Hassan, ~17 min per 8 s line) → matching EQ (cut 400–500 Hz, add 5–6 kHz) → remix; dereverb AFTER conversion = robotic (E15). Flow prompts: close dry dialogue, no echo.
- 2026-12-08: review joins = concat FILTER re-encode, never `-c copy` of mixed clips, no black screens (E14).
- 2026-12-08: OpenVoice v2 owner-voice clone REJECTED ("not like my voice", E13) → use Seed-VC; always A/B with his real take.
- 2026-12-08 S16: owner first said no mother face (voice + hands only); 2026-12-09 owner CHANGED: "Allow moms face" → the mother may be shown on screen (keep modest saree, face natural). Still ask before showing any other woman's face.
- 2026-12-08: NO music ever (owner). Party/celebration scenes = small gathering with real ambience (talk, laughter, clinks, traffic); humming bed off there, only on emotional beats.
- 2026-12-08: before any ChatGPT step run `gpt_text.cjs check`; ChatGPT on 9336 can be logged out → ask the owner to sign in (ERROR_LOG E12).
- 2026-12-09 owner hero look: olive green shirt; HAIR = his own natural medium thick hair, NEVER fade/undercut/shaved sides ("military hair cutting" rejected twice: plain short side-part, then side-part+low fade). Offer 2–3 natural-hair options (0 cr) and get a pick.
- 2026-12-09 (E16): over-the-shoulder shots → give ONLY the facing actor's face ref (else Flow swaps roles/garlands); stains = "pale golden water-mark, NOT brown/red".
- 2026-12-09 owner: NO wedding/new-costume scenes for the owner-face hero (face drifts) → endings in a proven location + costume; clips SIMPLE (one action, static/slow camera); voice CLARITY first (owner clone only if as clear as the Flow voice).
- 2026-12-09 (E18): when the owner removes a topic ("no marriage"), grep the WHOLE script: every image AND every line with it goes, not only the obvious scene.
- 2026-12-09 owner: NO hugging / arm-round-shoulder (any touch between characters); show friendship with a look, smile, nod, side by side.
- 2026-12-09 (E22) S16v1 REJECTED "not cinematic, no starting emotion, one-by-one scenes": every script needs an attachment beat in 0–10 s (life worth protecting), coverage per line (speaker + listener reaction + insert), establishing shot per location, match cuts/sound bridges, one action per clip, story resolves BEFORE the hadith card; pass the silent-film test + checklist in docs/studio/reviews/S16v1_chatgpt_director_review_2026-12-09.txt before the owner OK.
- 2026-12-09 (E23): free Google Colab BLOCKS voice-clone training (runtime disconnected, "disallowed in free tier"); never retry there.
- 2026-12-09 owner: tears = glassy red-rimmed eyes, wet lashes, max ONE thin slow tear on one cheek, face dry (never "tap water"); no crowd/background people; one purposeful action per shot; build the script with ChatGPT scene by scene into a production bible (S16/SCRIPT_v8_production_bible.md = template); ChatGPT long answers get cut → ask short reviews, grab with tools/gpt_last.cjs.
- 2026-12-09 owner: write an ACTION TIMELINE per shot (every person's head/eyes/mouth/hands/body, props, background, camera, per second) and put all of it in the Flow prompt + "Everything else in the frame stays still."; no gesture without a story reason (template S16/SCRIPT_v8_action_timeline.md).
- 2026-12-09 S16 hospital redo: each location gets a LAYOUT file + 2 masters first (v8/HOSPITAL_LAYOUT.md); Omni lines: measure the gap inside the line and cut it; low-credit approved character → shorten the line to fit (Amma16 4 s = 12 cr) rather than re-make it; FLOW_SITUATION_RULES rows 32–36.

## 8. Done = 
Skill updated (§6), new errors in ERROR_LOG + MISTAKES_LIBRARY, EPISODES.md row, 00_MEMORY state + next step, reminder added/ticked, tabs closed.

- 2026-12-10 owner ORDER (final): no clip or film goes to Telegram before the QA gate passes: script diff + word gaps (WhisperX), lip offset (SyncNet), face (ArcFace ≥0.6), freeze/black (ffmpeg), Gemini judge vs action timeline; before spending credits, a 0-cr animatic (keyframes + TTS) gets the owner OK.
- 2026-12-10 owner ORDER: ALWAYS put heavy jobs (QA gate, SyncNet/ArcFace/Whisper, ffmpeg batches, Seed-VC, Flow tabs) on Hassan PC first, this PC stays light; never wait to be asked.
- 2026-12-10 owner ORDER: never run keyframes as a blind batch; after EACH image check positions vs the layout, door hinge/handle, who holds what, and ArcFace (tools/qa/key_gate.py) before making the next; POV/OTS from a character needs a reverse-view master first.
- 2026-12-10 owner (repeat): every question to the owner = AskUserQuestion prompt + Telegram (ilm_tg_html.sh), never only in reply text.
- 2026-12-10 owner: cross-check EVERY new image side by side with the master + layout + neighbouring shots (beside/opposite, depth, facing, doors, props); two people on one sofa = never an over-the-shoulder shot.
References: `references/commands.md`, `references/lessons.md`, `references/flow_pipeline.md`, `references/short_30s.md` (older but still valid details); repo docs `FLOW_VEO_PLAYBOOK.md`, `VEO_DIALOGUE_PLAYBOOK.md`, `FLOW_PROMPT_LIBRARY.md`, `docs/FLOW_PROMPT_STANDARD.md`.
- 2026-12-09 (E24): .frames START/END = existing keyframe files (no _c copy needed); `ls` them before every clip run.
- 2026-12-09 owner: police/officials must look INDIAN (TN light-khaki shirt, white lanyard, white jeep + red-blue dome beacon, sodium lights); back-side view preferred.
- 2026-12-09 owner: ALWAYS send every review clip to Telegram (`~/.local/bin/ilm_tg_video.sh file "caption"`), one by one.
- 2026-12-09 (E25): characters are per Flow PROJECT (recreate after NEW=1); Omni lines without "…" + "in one breath without pauses"; Omni only on accounts ≥30 cr.
- 2026-12-09 owner: radio/phone shots carry real speech (report + reply); wake-up/shock lines = strong acting, one sentence per Omni clip (continuity START = last frame).
- 2026-12-09 owner: police/older men = mature deep TTS voice (≈150 Hz, never Fenrir); walkie = PTT squelch before+after + light static; no extra radio reply, siren follows.
- 2026-12-09 owner: a speaker turns his head and looks at the person he addresses (write the turn + side in the prompt).
- 2026-12-09 owner: sorrow stare = no blinking + HOLD tear drop on the lower lid; Veo FALL tears turn into long streaks, "glassy red-rimmed" → glowing red eyes (use "faint redness at the rims").
- 2026-12-09 (E28): owner "left" = the character's own left (face-up top-down: screen-right); check clip corners for the sparkle and delogo it.
- 2026-12-09 owner: police voice = BOLD mature (TTS + rubberband pitch 0.89 + 140 Hz boost + compressor).
- 2026-12-09 owner: an arriving character OPENS the door and enters (closed-door START + END). Sorrow wording that works in Veo: "eyelids relaxed and slightly lowered, brows drawn up in the middle, eyes wet and glistening along the lower lids, cheeks dry, does not blink"; never "tear drop" (cartoon drop) or "eyes stay open" (stare).
- 2026-12-09 owner: teaser opens on SOUNDS only (walkie squelch → siren → bike), no police voice; intro fast (1.2x). Never pitch-shift TTS to fake a bold voice. Measure LUFS per section (siren -5 LUFS once).
- 2026-12-09 owner: locations MODERN by default (hospital, house, office) — never old lodge-type buildings unless the story asks; hospital = v8/keys/LOC_HOSP_MODERN.png, one bed only.
- 2026-12-09 owner: reactions must be FAST and visible (rush in, chest heaving, worry on the face); Veo "shock/mouth open" = cartoon wide eyes, write worry wording instead.
- 2026-12-09 owner: keep an approved character take (face+voice) — a re-made Flow character in another account changes both; never redo it only to change the background.
- 2026-12-09 owner: END keyframe pose must follow naturally from START (no hand on a door the START has closed); expressions subtle (calm quiet worry), never over-acting.
- 2026-12-09 owner: doors = hinge on one edge, handle on the free edge, handles on both faces; write hinge + handle side in door keyframes and check START/END agree.
- 2026-12-09 owner: one LAYOUT file + 2 bright master views per location before any keyframe; positions by the character's own side + screen side per camera; owner face = his photos every time; refs as absolute paths (bare names pick old tiles).
- 2026-12-09 owner (E31): 2-person dialogue = two-shot/OTS with BOTH faces, never singles; vehicles RUNNING with tracking camera (front 3/4 or side), same position across shots; cinematic moving camera, not "album" stills; hand-offs with faces; avoid numbers Flow mispronounces ("1400" in Tamil).
- 2026-12-09 owner ORDER: every review (script, keyframes, prompts, clips) = artifact page with images + per-item ok/change comment (db) via `tools/review_page.py`; read answers with db_list `comments`.
- 2026-12-09 owner (S16 G2): a scene with 3 seated people = ONE master of the seating (who sits where, all visible) and every shot an edit of it; owner prefers all present people in frame over the max-2 rule; refusals without a smile.
- 2026-12-09: a refusal = refuser's hands on his own body + "clear gap 30–40 cm, fingers never touch the glass"; a hand under/near an offered object reads as taking it.
- 2026-12-10 REJECTED (E34, owner 'face totally damaged'): NEVER use the inswapper face lock (~/ilm-tools/faceswap) on final clips — it kills lip-sync and skin. Was: run swap_video.py on every clip with the owner-face hero (role ref crop + other actors' refs) before the build; Flow balance tool can be wrong (E32). OWNER ORDER 12-10: owner-face character ONLY from his real photo (ImranO), every keyframe refs his photos first, never an AI frame as his face source.
