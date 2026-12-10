# Issue inventory: every problem met in every film (2026-12-10)

Built from ERROR_LOG, MISTAKES_LIBRARY (3 parts), FLOW_SITUATION_RULES, FLOW_PROMPT_STANDARD + VEO_DIALOGUE_PLAYBOOK and the memory rejection notes (EP002, EP003, S08, S09, S13 v20, closing-hadith). Extraction and first mapping by DeepSeek, reviewed by Claude. STATUS = coverage by MASTER_CINEMATIC_DIRECTOR.md v1 (before the gap fix). N/A = tool/account bug, not a film rule.

| ID | Film | Category | Problem | Fix stated in source | Status v1 | Master § |
|---|---|---|---|---|---|---|
| I001 | E24 | KEYFRAME_PROCESS | START pointed to missing `_c` file → "TILE NOT FOUND" | Point START/END at real files (flow_parallel cleans them); `ls` first | N/A | - |
| I002 | E27 | PLATFORM_TOOLS | Closing the last Chrome tab kills that Chrome | Open the new tab first, then close the old one | N/A | - |
| I003 | EP001 | ACTION_EXPRESSION | FB1d tears close-up = tap-water stream again | Never use a "tears" close-up from Flow | COVERED | §10 |
| I004 | EP001 | ACTION_EXPRESSION | FB3d: giver put hand to face/beard while speaking = unrelated action | Cut before it (EDL weights) | PARTIAL | §10 |
| I005 | EP001 | ACTION_EXPRESSION | Kareem looked like he was LAUGHING (open grin) on a sad/puzzled line | Sad/puzzled lines need 'face stays sad and serious, brows drawn together' + Avoid 'smiling, laughing, grinning'; check every take's mouth | COVERED | §10 |
| I006 | EP001 | ACTION_EXPRESSION | Listener does not react: Imran frozen while Faisal speaks (S6) | Every dialogue clip needs listener action in prompt (turns head/body, eye contact, small nod) and frame check pose changes | PARTIAL | §10 |
| I007 | EP001 | ACTION_EXPRESSION | No emotion on faces, no lip-sync; characters only sit/stand/look/touch | Emotional acting in every shot; speaker's face visible and speaking on emotional lines | COVERED | §10 |
| I008 | EP001 | ACTION_EXPRESSION | Rain falls INSIDE the covered apartment corridor from start to end | Every prompt needs "no rain indoors, ceiling dry"; frame check for streaks under ceiling light | PARTIAL | §8 |
| I009 | EP001 | ACTION_EXPRESSION | S1: Imran odd finger motion, proportions too tall vs lift, lift looks like it works when pressed | Prompt: lift door stays shut and dark, call button lamp does not light, nothing moves; rider height below door top; press once with normal finger; check frame by frame | PARTIAL | §8 |
| I010 | EP001 | ACTION_EXPRESSION | Surprise lines played with wide-eyed exclamation | Surprise lines: slow head turn + sad eyes, no wide-eyed exclamation | COVERED | §10 |
| I011 | EP001 | ACTION_EXPRESSION | Talking while walking far away; no close-up coverage | Add close-up coverage; don't talk while walking far away | PARTIAL | §9 |
| I012 | EP001 | ACTION_EXPRESSION | "tears of thanks" + kneeling made Veo pour water from his hands like a tap | Never write "tears"/"crying" for Veo; write the face; add flowing water/liquid to Avoid | COVERED | §10 |
| I013 | EP001 | ACTION_EXPRESSION | Veo tear looked 'like a tap', not crying from the eye | Frames with wet eyes + ONE tiny tear on cheek; never ask Veo to make a tear roll | PARTIAL | §10 |
| I014 | EP001 | ACTION_EXPRESSION | Veo turned seated dua into standing arms-overhead, not dua posture | Use only seated seconds for dua | PARTIAL | §10 |
| I015 | EP001 | ACTION_EXPRESSION | Yusuf asking "நீயா?" had no emotion (surprise + concern missing) | Play the required emotion (surprise + concern) on each line | COVERED | §10 |
| I016 | EP001 | DOORS_LOCATION | Doors not opposite (geography wrong) | Neighbour's flat is the SAME apartment, door IDENTICAL and directly OPPOSITE | COVERED | §8 |
| I017 | EP001 | DOORS_LOCATION | Faisal's door darker than the identical doors | Identical doors must match in look | COVERED | §8 |
| I018 | EP001 | IDENTITY | Child hands/limbs scale wrong in hug/carry frames | Check child hands/limbs for scale in every hug/carry frame | PARTIAL | §12 |
| I019 | EP001 | IDENTITY | Faisal's face drifted | Keep character face consistent across frames | COVERED | §7,§12 |
| I020 | EP001 | IDENTITY | Yusuf shown as police/lifeguard instead of fire department | Yusuf works in the FIRE DEPARTMENT per script | MISSING | - |
| I021 | EP001 | KEYFRAME_PROCESS | AI badge + sparkle left on frames | Clean frames per §6 before use | COVERED | §11, §16 |
| I022 | EP001 | KEYFRAME_PROCESS | END frame generated separately from START (different background) made Omni/Veo cut to it mid-clip | Make every END frame by EDITING the START image or the clip's own last frame | COVERED | §11 |
| I023 | EP001 | KEYFRAME_PROCESS | Keyframes not chained from previous; clothes, dog count, positions could differ | Make each keyframe from the previous one; check mouths, positions, one dog | COVERED | §11, §12 |
| I024 | EP001 | KEYFRAME_PROCESS | No END frames | Every clip needs an END frame | COVERED | §6, §12 |
| I025 | EP001 | KEYFRAME_PROCESS | No frame of Faisal coming out with the towel (one image per beat) | One image per beat | PARTIAL | §5 |
| I026 | EP001 | KEYFRAME_PROCESS | Overwrote 9 vetted keyframes with OLD frames via `[ -f ] //` guard on raw/ | Before cleaning, mv existing raw/X to rejected/ or keep dated copy, then copy NEW file, then clean; LOOK at contact sheet | PARTIAL | §11 |
| I027 | EP001 | KEYFRAME_PROCESS | Silent overwrite of vetted frames undetected | Keep preview + checksum (md5sum keys/*.png > keys/MD5.txt) for every vetted frame | PARTIAL | §11 |
| I028 | EP001 | KEYFRAME_PROCESS | Start frame of clip 2 was not the end of clip 1; positions jumped at join | Clip N End frame = clip N+1 Start frame (Frames mode Start + End) | COVERED | §12 |
| I029 | EP001 | KEYFRAME_PROCESS | START = previous END rule not in library; gate row G9 let "clean cut same state" through | Rule 0b: END(n-1) must equal START(n); G9 has no loophole and needs a printed strip; rebuild keys as one edit chain | COVERED | §12 |
| I030 | EP001 | KEYFRAME_PROCESS | V3e camera changed from V3s (END not an edit) | END must be an edit of START | COVERED | §11 |
| I031 | EP001 | KEYFRAME_PROCESS | Video credits spent before owner approved pace and shots | Build an animatic (keyframes + radio play) and get owner's OK BEFORE any video credit | COVERED | §5 |
| I032 | EP001 | KEYFRAME_PROCESS | Wide shot edits: asking "hand on shoulder / step closer" made Nano Banana zoom and move people | Ask only for the object change and add "this is a WIDE shot, do not zoom, nobody moves" | COVERED | §11 |
| I033 | EP001 | LIGHT_LOOK | Apartment and people lacked royal look (old plain building) | Apartment AND people must have a ROYAL look (luxury marble, elegant clothes) | MISSING | - |
| I034 | EP001 | LIGHT_LOOK | Faces and grandfather blurred in v2 | Faces and grandfather must be sharp; speaker talks TO the listener on screen | PARTIAL | §12 |
| I035 | EP001 | LIGHT_LOOK | Jamaat looked like an office, not a mosque setting | Places must look like what they are: mosque setting, elder in Islamic dress | MISSING | - |
| I036 | EP001 | LIGHT_LOOK | Keyframe 04s had a pale diagonal sky beam/streak despite NO warm beam spec | Check every keyframe sky for streaks/beams before Veo | PARTIAL | §16 |
| I037 | EP001 | LIGHT_LOOK | "Royal" interpreted as five-star hotel (chandeliers, gold, carved doors) | Royal = NEW modern premium residential apartment | MISSING | - |
| I038 | EP001 | OWNER_COMMUNICATION | Did not say whether a file was a sample/pilot or the full video | Always state whether a file is a sample/pilot or the full video | COVERED | §18 |
| I039 | EP001 | OWNER_COMMUNICATION | Said "all 50 credits used" without checking; wrong status to owner | Run flow_credits.cjs snapshot before stating credits | N/A | - |
| I040 | EP001 | OWNER_COMMUNICATION | Sent keyframes/clips before owner OK on references | FIRST send all person + environment/apartment reference images to Telegram for OK | PARTIAL | §5 |
| I041 | EP001 | OWNER_COMMUNICATION | Sent long prose blocks the owner found irritating | Every script/dialogue goes as ONE clean markdown table (# / time / picture / speaker / line) | COVERED | §5 |
| I042 | EP001 | PACE_EDIT | Held shots 5.3 s average (11 per minute) vs reference 2.9 s | Use best 2.5–4 s of each clip; only establishing wides 5–6 s | COVERED | §9 |
| I043 | EP001 | PACE_EDIT | Lag and silence between speakers not calculated from generated audio | Take speech times from VAD on Demucs vocals; keep 0.15 s before, 0.25 s after | PARTIAL | §15 |
| I044 | EP001 | PACE_EDIT | Long lag between the two voices made viewers leave | Dialogue answers come fast (≤0.3 s gap), conversation pace, no padding | COVERED | §15 |
| I045 | EP001 | PLATFORM_TOOLS | Clip downloads lost (download.saveAs ENOENT) on CDP 9338 from second client | Never connect another script to a CDP browser while a clip run is active; recover with flow_dl_first.js | N/A | - |
| I046 | EP001 | PLATFORM_TOOLS | Fixed-coordinate download, image mode left on, failed tile left in grid wasted runs | Use flow_dl_first.js; run flow_videomode.js; delete Failed tiles first | N/A | - |
| I047 | EP001 | PLATFORM_TOOLS | Flow refused adult face/body in contact with child; runner only showed locator.click Timeout | Read Flow page text for "Failed ... policies" before retrying; describe adult's expression only, don't name child | N/A | - |
| I048 | EP001 | PLATFORM_TOOLS | Flow refused Man B's frame as "prominent people" on upload and in clips | Upload every frame/reference as a PIL JPEG q95; avoid "Allah" and child-distress wording | N/A | - |
| I049 | EP001 | POSITION | After "ask with your good deeds" Kareem stands up in surprise | Keep body positions stable until the story event that changes them | COVERED | §10 |
| I050 | EP001 | POSITION | Body positions changed for a line (standing up/leaning in) | Keep body positions stable for a whole scene until the story event changes them | COVERED | §10 |
| I051 | EP001 | POSITION | Characters popped in at frame 1 instead of entering | Characters ENTER the frame by walking in; never pop in at frame 1 | COVERED | §10 |
| I052 | EP001 | POSITION | Screen direction not repeated; positions could drift between clips | Fix screen direction for the whole scene and repeat it in every prompt | COVERED | §9 |
| I053 | EP001 | POSITION | Standing man's hand on seated man's shoulder drifted to the face in Nano Banana | Bring people to the same height (kneel) for touch | MISSING | - |
| I054 | EP001 | POSITION | Veo picked the wrong man for "only the man on the left raises his hands" | For a specific person, frame him alone or closer | PARTIAL | §9 |
| I055 | EP001 | POSITION | Veo stood Kareem up during the dua (shot 04) | Kareem stays SEATED through all his duas; Yusuf stands beside, hand on shoulder | MISSING | - |
| I056 | EP001 | PROMPT_WORDING | Omni speaking prompts lacked silence/voice-cut instruction and visual speaker tag | End with "says only these words, then stays silent. No voice cut at the end."; name speaker by visual tag | PARTIAL | §13 |
| I057 | EP001 | PROPS | B26: sea appears next to Kareem when he rises (continuity break); leaves phone on sand | Cut after his cry; remake prompts: one "Kareem", no sea, he grabs the phone | MISSING | - |
| I058 | EP001 | PROPS | "Child hidden by his body" still showed boy's face over the shoulder | Cover with a shawl and zoom-check | MISSING | - |
| I059 | EP001 | PROPS | Delivery boy in helmet and rain jacket but given a towel — mismatch | Check every costume/prop against every story beat (towel → no raincoat, no helmet, wet hair) | MISSING | - |
| I060 | EP001 | PROPS | Hand holding a light/prop gestured during speech, read as "take this" | Set the prop down first or keep that hand still during speech | MISSING | - |
| I061 | EP001 | PROPS | Omni without END frame ignored prop action (bottle never put down; held flashlight) | Every prop action needs an END frame showing the prop in its final place | COVERED | §8 |
| I062 | EP001 | PROPS | Water bottle put down and picked up again; too far from Kareem, never taken | Prop action must match script: put down once, within reach, he takes it | MISSING | - |
| I063 | EP001 | QA_PROCESS | Checked 19-frame sheet by eye from memory, not rule by rule | Fill KEYFRAME_GATE.md before any send | COVERED | §12 |
| I064 | EP001 | QA_PROCESS | Checked only frames + Whisper, never watched picture against voice | Every pilot gets an A/V sync check per line before sending | COVERED | §17 |
| I065 | EP001 | QA_PROCESS | Shipped full film with v19 B09 clip owner had already said must be replaced | A clip the owner rejected must never return as a fallback; use seated still/cut or state it in delivery note | PARTIAL | §18 |
| I066 | EP001 | QA_PROCESS | Whisper alone used as pass/fail for Tamil (≈49 % WER) | Add forced alignment against the script; Whisper alone is not proof | PARTIAL | §17 |
| I067 | EP001 | QA_PROCESS | Whisper on whole mixed film garbles lines that are fine per clip | Always Whisper per slot | COVERED | §17 |
| I068 | EP001 | RELIGION_CONTENT | Character voiced false harsh ruling "giving a dog anything is haram" | No character voices a false or harsh Islamic ruling even if corrected later | COVERED | §3 |
| I069 | EP001 | RELIGION_CONTENT | Child moments (H27) showed father's and son's faces | Child moments = no faces; hug images from behind / hands close-up / silhouette, made in ChatGPT not Flow | MISSING | - |
| I070 | EP001 | RELIGION_CONTENT | Man's face visible in hadith flashback; khuff shown wrong; Veo turned him round (V03, V04) | Same back/top pose start and end, small movement, "face never visible", check every 0.5 s | PARTIAL | §3 |
| I071 | EP001 | RELIGION_CONTENT | No human religious review before publishing | Get human religious review before publishing | COVERED | §3 |
| I072 | EP001 | RELIGION_CONTENT | P06 (Kareem's dua for his son) hit Flow minors filter on u/9 | Rephrase prompts to avoid minors filter triggers | N/A | - |
| I073 | EP001 | RELIGION_CONTENT | Uploaded a Veo frame showing children; Flow policy block on minors | Never upload child images; make every child keyframe in Flow; never bypass | MISSING | - |
| I074 | EP001 | SOUND_MUSIC | Bed loop had 25 s of silence at end | A bed loop must have no edge silence | COVERED | §15 |
| I075 | EP001 | SOUND_MUSIC | Nasheed-only file loudness-normalized (−19.7 LUFS) = as loud as voices | Lower it ~12 dB before ducking when reusing it | PARTIAL | §15 |
| I076 | EP001 | SOUND_MUSIC | Prompt said "night sea waves" but no sea in frame = sound with no picture | Sound line = ONLY what the frame shows | COVERED | §13 |
| I077 | EP001 | SOUND_MUSIC | Same-artist choir beds at -27 dB read as one nasheed | Beds must SOUND different (different artists/character), audible changes; send a bed-only file | MISSING | - |
| I078 | EP001 | SOUND_MUSIC | Veo music in dialogue clips | Always remove with Demucs, then voice only or humming bed as owner chooses | COVERED | §15 |
| I079 | EP001 | SPEECH_LIPSYNC | After editing a take, later boundaries were not re-derived | Re-derive ALL later boundaries from the edited file | MISSING | - |
| I080 | EP001 | SPEECH_LIPSYNC | B25: "Kareem" said twice; last word clipped by clip end | Start at the 2nd; give 1 s spare beyond line length | PARTIAL | §13 |
| I081 | EP001 | SPEECH_LIPSYNC | Clip shorter than the line dropped or cut last words (B12b, B10 at 4 s) | Length = recorded line × 1.25 rounded up; Whisper the clip's LAST second | PARTIAL | §13 |
| I082 | EP001 | SPEECH_LIPSYNC | ffmpeg -ss unreliable on AI Studio WAVs; -to applies after atempo, clips line ends | Cut with atrim inside filter, assert each line's length, re-Whisper every line file | MISSING | - |
| I083 | EP001 | SPEECH_LIPSYNC | Gemini TTS long take repeated a short line; whole-take Whisper missed it | Check long takes segment by segment for repeats as well as missing words | MISSING | - |
| I084 | EP001 | SPEECH_LIPSYNC | Keyframe asked for "mouth slightly open as if speaking"; lip-sync swapped at the join | Every keyframe: all mouths closed, neutral listening face | COVERED | §11 |
| I085 | EP001 | SPEECH_LIPSYNC | Line 1a not heard: said "அயான்" and rest was missing | Verify each line's full words are heard before delivery | MISSING | - |
| I086 | EP001 | SPEECH_LIPSYNC | Line starting with key word "வேணாம்" clipped; owner chose natural non-word lead "ம்ஹூம்" | Propose a natural non-word lead sound to owner; never change approved text without OK | PARTIAL | §13 |
| I087 | EP001 | SPEECH_LIPSYNC | Lip-sync must be natural but language-independent | Maximise shots without a visible mouth; speaking faces only where story needs it | PARTIAL | §9 |
| I088 | EP001 | SPEECH_LIPSYNC | Narrator was plain written Tamil; owner ordered normal spoken Tamil | Use normal spoken Tamil narration (supersedes S11 plain written Tamil) | COVERED | §15 |
| I089 | EP001 | SPEECH_LIPSYNC | Pitch/formant-shifting one TTS voice to fake others sounds funny and robotic | Never shift pitch; use a different real TTS voice per character | COVERED | §15 |
| I090 | EP001 | SPEECH_LIPSYNC | Speech longer than 6.5 s in an 8 s clip leaves no lead beat or tail | Keep speech ≤ 6.5 s; split longer lines at a natural pause | PARTIAL | §13 |
| I091 | EP001 | SPEECH_LIPSYNC | Timestamps, "silence" and lead beats do not delay speech; first 0.1–0.3 s of first word lost | Assume first word onset can be lost; never rely on a lead beat | MISSING | - |
| I092 | EP001 | SPEECH_LIPSYNC | Trusted "for the first second nobody speaks"; first syllable of "வேணாம்" cut | Use physical 1 s action beat plus timestamps; regenerate a clipped clip, never fix in edit | PARTIAL | §13 |
| I093 | EP001 | SPEECH_LIPSYNC | Voice in video did not match the audition the owner approved | Take used in film must be the approved take, or owner hears new take first | COVERED | §15 |
| I094 | EP001 | SPEECH_LIPSYNC | Whisper garbled correct Omni Tamil lines (S3, S4 wrong words, first word cut) | Omni/TTS Tamil lines = Gemini listen first, Whisper only for timing; never accept/reject on Whisper text alone | PARTIAL | §17 |
| I095 | EP001 | STORY_SCRIPT | Changed the owner's dialogue wording | Script must follow the owner's narration (spoken Tamil, "டா" friendship tone) | COVERED | §3 |
| I096 | EP001 | STORY_SCRIPT | Character said what he cannot know yet (Faisal "climbed six floors" before lift mentioned) | A character must not say what he cannot know yet | MISSING | - |
| I097 | EP001 | STORY_SCRIPT | Flashbacks showed backs and a few stills, not the narration | Flashbacks need faces and every action of the narration | PARTIAL | §3 |
| I098 | EP001 | STORY_SCRIPT | Hadith line dropped when line 19 was cut; every video must end with it | Every video ends with the hadith line — never skip | COVERED | §3 |
| I099 | EP001 | STORY_SCRIPT | No continuity bible; house/background confusion from beginning to end | Build bible.json and shots.json; build all prompts with build_prompts.py | MISSING | - |
| I100 | EP001 | STORY_SCRIPT | Owner built an image film (stills + camera moves) instead of realistic animated video | Every video = realistic animated video (Veo clips); images only as keyframes | COVERED | §1 |
| I101 | EP001 | STORY_SCRIPT | Reunion lacked its emotional word after the hug | Kareem says 'அல்ஹம்துலில்லாஹ்' after the hug (boy never shown) | MISSING | - |
| I102 | EP001 | STORY_SCRIPT | "Tape across the lift door" illogical: Imran sees tape yet still presses | Stage real behaviour: press, nothing happens, look around, see the board; check "would a real person do this?" | COVERED | §10 |
| I103 | EP001 | STORY_SCRIPT | Took owner's idea line directly without improving it | Improve idea lines and offer best wording; use owner's FINAL line verbatim; ask if unclear | PARTIAL | §5 |
| I104 | EP002 | IDENTITY | Kabir looked ~12 (child look) | Keep adult 18+ proportions in every keyframe | COVERED | §3 |
| I105 | EP002 | IDENTITY | Kabir looked about 12 | Present-day characters are 18 or older; Flow blocks images of minors | COVERED | §3 |
| I106 | EP002 | LIGHT_LOOK | Realistic faces "not good", faceless figures "no expression" | Use C1 3D animated-film style: adult proportions, expressive eyes, mature, not chibi | MISSING | - |
| I107 | EP002 | PACE_EDIT | Lag: one short line per 8 s clip, 4–8 s per line, 2–3 s silences; 16 lines took 120 s | Max ~3 s per line on screen; 2–3 lines per clip; no silences >0.5 s; target 45–60 s | COVERED | §9, §15 |
| I108 | EP002 | PLATFORM_TOOLS | An account's first upload shows the Rights dialog (u/3) | Only the owner clicks it; runner skips that account and moves on | N/A | - |
| I109 | EP002 | POSITION | Jumps between shots | One master wide plate per location fixes seats, material colours and background; every shot is crop or edit of it | COVERED | §5,§8 |
| I110 | EP002 | POSITION | Keyframes made separately: Rafi jumped steps/right/centre, Abba appeared, Anas swapped sides, 5th man appeared | ONE master wide plate first; every shot a crop with fixed seats; check contact sheet of ALL keyframes before credits | COVERED | §5,§12 |
| I111 | EP002 | POSITION | Wide shot with walk (C14) invented a fifth person and extra spoken words | Prompt "EXACTLY N PEOPLE, nobody enters, says ONLY the given line once" | PARTIAL | §13 |
| I112 | EP002 | QA_PROCESS | Whisper "PRESENT" pass treated as quality | Watch full film as a viewer (pace, positions) before sending | PARTIAL | §17 |
| I113 | EP002 | SOUND_MUSIC | Door thud was 1.3 s early | Anchor every SFX to measured event (onsets or frame brightness) ±0.05 s | COVERED | §15 |
| I114 | EP002 | SPEECH_LIPSYNC | Audible "hmm/ப்ச்/உச்சே" lead sound on every line | Never leave a lead sound audible; trim in edit or don't use it | COVERED | §15 |
| I115 | EP002 | SPEECH_LIPSYNC | Child TTS voices all rejected | Do not use child TTS voices | MISSING | - |
| I116 | EP002 | SPEECH_LIPSYNC | Lead "hmm" audible at start and end of lines | Never leave a lead "hmm" audible | COVERED | §15 |
| I117 | EP002 | SPEECH_LIPSYNC | Lines don't answer each other on screen; listener reaction missing | Show listener reactions; each line must answer the previous one | PARTIAL | §10 |
| I118 | EP002 | SPEECH_LIPSYNC | Veo cut first word at frame 0 | Use 1 s action lead | COVERED | §13 |
| I119 | EP002 | SPEECH_LIPSYNC | "ப்ச்… / ம்…" lead fixed onset for Rafi and V.O. but not Abba C08 | Accept when Whisper has the first word; don't burn a third take | MISSING | - |
| I120 | EP002 | STORY_SCRIPT | Father lecture in middle + 30 s V.O. flashback = talk, not drama | Story = conflict + action; hadith in short flashback beats, never sitting explanation | COVERED | §3 |
| I121 | EP002 | STORY_SCRIPT | Opened on nature text card, hook rated 4/10 | Open with emotion: a person in trouble saying one line | PARTIAL | §5 |
| I122 | EP002 | STORY_SCRIPT | Rain/three-lands concept not interesting; owner asked concept change | Drop concept; pitch suspense/twist concepts with short spoken lines, no sermon | MISSING | - |
| I123 | EP002 | STORY_SCRIPT | Ustadh lectured in v1, rejected | Never a lecture; use present-day story with hadith as short flashback, no sitting explanations | COVERED | §3 |
| I124 | EP003 | ACTION_EXPRESSION | Characters jumped from lobby to inside lift without being seen walking in | Show characters walking into the lift | COVERED | §10 |
| I125 | EP003 | ACTION_EXPRESSION | Jolt in one Veo clip made walls slide in, Arshad blurred, debris on floor | Generate calm BEFORE and frozen AFTER as states; make the event in the edit | COVERED | §13 |
| I126 | EP003 | ACTION_EXPRESSION | "Jolt" prompts made debris fly | Add "nothing falls, no debris" | PARTIAL | §13 |
| I127 | EP003 | ACTION_EXPRESSION | Lift door opened/closing behind them; breakdown unclear | No door opening behind them; breakdown = crack sound + shake + light turns RED emergency | PARTIAL | §8 |
| I128 | EP003 | ACTION_EXPRESSION | Non-speaker had hand near face, Veo put line in that person's mouth | Non-speakers keep hands down and still | COVERED | §10 |
| I129 | EP003 | CAMERA | 45° "open book" corner view made lift cabin read as a triangle | Use rectangular box seen slightly off-axis; back wall plain panels, no framed panel looking like a door | MISSING | - |
| I130 | EP003 | CAMERA | Inside-cabin wide shots: Veo slid the camera-side door panel in from frame edge | Crop or push in in the edit, or frame the shot away from the doors | MISSING | - |
| I131 | EP003 | DOORS_LOCATION | 8 s clip with only 3 s of action; doors reopened after 4.6 s despite "remain shut" | Put the action at the END of the clip or plan to cut right after it | MISSING | - |
| I132 | EP003 | DOORS_LOCATION | Background shapes read as extra doors or exits | Background shapes must not read as extra doors or exits; inside vs watching from outside must be clear | MISSING | - |
| I133 | EP003 | IDENTITY | Different watchman (blue uniform, moustache) appeared when doors opened; person hidden in START re-invented | Never reveal a person hidden in START; show him from the first frame or reuse a clip | MISSING | - |
| I134 | EP003 | IDENTITY | Face/age descriptors (beard, glasses, moustache, "18-year-old") caused "prominent people" block 3 times | Refer to people by screen position or pronoun; avoid face and age | MISSING | - |
| I135 | EP003 | KEYFRAME_PROCESS | Chained shots edited from an older plate instead of the previous frame | Edit chained shots (warm→red, before→after) from the previous frame only | COVERED | §11 |
| I136 | EP003 | KEYFRAME_PROCESS | Credit waste from generating before plan approved | Build v6 production bible, review with ChatGPT, share inch by inch, create scenes one by one with owner OK before credits | COVERED | §5 |
| I137 | EP003 | KEYFRAME_PROCESS | Nano Banana sparkle watermark stuck on screen through the whole clip (P3/P36) | Run keyframe_clean.py on every START/END frame and upload the cleaned copy | COVERED | §11 |
| I138 | EP003 | KEYFRAME_PROCESS | No feasibility check; subject could not reach end-frame position in 8 s without teleporting | Confirm subject can reach end frame within 8 s before generating | PARTIAL | §12 |
| I139 | EP003 | KEYFRAME_PROCESS | No image check before credits; room geometry, door size, props differed between pair | Overlay or side-by-side the pair; only the intended change may differ | COVERED | §12 |
| I140 | EP003 | KEYFRAME_PROCESS | Owner disliked previous video clips | Regenerate ALL clips from scratch; keyframes stay unless owner says otherwise | PARTIAL | §18 |
| I141 | EP003 | KEYFRAME_PROCESS | START and END frames generated separately; lobby/lift geometry differed; Veo morphed, 4–5 men appeared | Make one frame then edit the other from it; make the complex state first | COVERED | §11 |
| I142 | EP003 | KEYFRAME_PROCESS | Start frame only, end state free; Veo chose its own ending (faced camera, phone gone) | Use START + END frames whenever final composition or continuity matters | COVERED | §13 |
| I143 | EP003 | LIGHT_LOOK | Ceiling light turned back ON | Prompt "ceiling panel stays completely DARK"; check every clip at 4 fps | PARTIAL | §13 |
| I144 | EP003 | LIGHT_LOOK | Veo switched dark ceiling light back ON | Every prompt says "ceiling panel stays completely DARK" | PARTIAL | §13 |
| I145 | EP003 | OWNER_COMMUNICATION | Owner wants script readable as screenplay first | Show script as scene + dialogue screenplay before any technical detail | PARTIAL | §5 |
| I146 | EP003 | PACE_EDIT | Film 160 s vs ~90 s target; flashback mostly stills under narration; Veo voices differ shot to shot | Keep films ≤90 s; prefer motion over stills; show 20–30 s look/voice test + one-page plan first | PARTIAL | §9 |
| I147 | EP003 | PACE_EDIT | Start and end frames only one step apart left 8 s idle; Veo invented motion, walked toward camera, duplicate Sameer | Match motion to clip length; use 4 s clip or frames further apart | COVERED | §9, §10 |
| I148 | EP003 | PLATFORM_TOOLS | All 3 gens failed "Start button not found"; Flow tab left in image mode | Run flow_videomode.js before every Veo run | N/A | - |
| I149 | EP003 | PLATFORM_TOOLS | download.saveAs ENOENT: clip made but file lost; several CDP clients on one Chrome | Use cdp_lock.cjs; one job per Chrome; all tools take the same lock | N/A | - |
| I150 | EP003 | PLATFORM_TOOLS | Flow had 4 tiles with same name; Veo picked wrong start frame | Give every regenerated tile a NEW name; upload Veo start frames from disk, never by duplicated tile name | N/A | - |
| I151 | EP003 | PLATFORM_TOOLS | Nano Banana "You've reached your usage limit" during keyframes | Spread keyframes over accounts; fill_missing.sh re-runs only missing images | N/A | - |
| I152 | EP003 | PLATFORM_TOOLS | Only account holding E3K tiles can animate without upload | Other accounts need owner's one-time Rights "I agree" | N/A | - |
| I153 | EP003 | PLATFORM_TOOLS | Repeated attempts on a failing account wasted time | Put failed account in BAD and move on to another account | N/A | - |
| I154 | EP003 | POSITION | Gold vs silver lift inconsistency | One master wide plate per location; every shot is crop or edit of it | COVERED | §5,§8 |
| I155 | EP003 | POSITION | Group walk into lift: doors closed early, bag taken off, one man walked away | Prefer an elliptical cut to a group-entry clip | MISSING | - |
| I156 | EP003 | POSITION | Inside lift all three faced the camera | Corner camera; they face the doors/each other | MISSING | - |
| I157 | EP003 | POSITION | Lobby keys 1–3 character position not good; old ref forced watchman beside lift door | Keep lift order in lobby (Sameer L, Irfan M, Arshad R) walking to lift; watchman seated ~3 m away by stairs | MISSING | - |
| I158 | EP003 | POSITION | Wide reveal of small group added a 4th man (blue shirt); watchman turned to camera | Reveal from closer framing or keep group visible in both frames | MISSING | - |
| I159 | EP003 | PROMPT_WORDING | 450–560-word prompts re-described people, room and light already in the start frame | Image-to-video prompt motion only; never re-describe the frame | COVERED | §13 |
| I160 | EP003 | PROMPT_WORDING | Dozens of "no X / never X" lines planted the idea; Veo did the forbidden thing | Describe the wanted state positively; few targeted exclusions at the end | COVERED | §13 |
| I161 | EP003 | PROMPT_WORDING | Long prompts caused drift, invented floor lamp and "prominent people" policy blocks | Keep prompt 60–130 words; keyframes carry the picture | COVERED | §13 |
| I162 | EP003 | PROPS | Arshad's bag in frame in V06 | Keep bag out of frame | MISSING | - |
| I163 | EP003 | PROPS | Critical prop not checked in middle frames; props changed between frames | Define prop owner, hand and final state; auto QA checks middle frames | COVERED | §8,§12 |
| I164 | EP003 | PROPS | Debris appeared | Prompt "nothing falls"; check every clip at 4 fps | MISSING | - |
| I165 | EP003 | PROPS | Second bag with brand-like logo floated in from right edge (P9r) | Plan to use only the stable part of a clip; write edit in/out points before generating | MISSING | - |
| I166 | EP003 | PROPS | "Torch" read as flaming torch with smoke (A8, P36) | Use US prop words: "flashlight", never "torch"; linter flags it | COVERED | §8 |
| I167 | EP003 | QA_PROCESS | ChatGPT reviewed prompt text only and every review added words; prompts got longer and weaker | ChatGPT reviews prompt + both frames; may only replace words, never add | PARTIAL | §13 |
| I168 | EP003 | SOUND_MUSIC | "Audio generation failed" on silent clips (E6b, 35Cw, A7) | One simple sound in the Audio line ("quiet breathing"); retry once | MISSING | - |
| I169 | EP003 | SOUND_MUSIC | Flow "Audio generation failed" twice on "Nobody speaks" + footsteps audio line | Keep the Audio line short; simplify it and delete the failed tile before retry | MISSING | - |
| I170 | EP003 | SPEECH_LIPSYNC | Flashback narration at "slow pace with pauses" ran 98 s instead of planned 60 s | Default pace for narration; measure narration length before promising film length | PARTIAL | §15 |
| I171 | EP003 | SPEECH_LIPSYNC | Speaking while holding a phone read as a call; Sameer raised phone to ear | Lower or pocket the phone before speaking, or split the line into another clip | MISSING | - |
| I172 | EP003 | SPEECH_LIPSYNC | Start frame with non-speaker's hand near face made Veo put line in his mouth | Non-speakers' hands down and still in start frames | COVERED | §10 |
| I173 | EP003 | SPEECH_LIPSYNC | Tamil speech longer than about 5 s is dropped by Veo | Keep speech short enough to fit about 5 s at natural pace | PARTIAL | §13 |
| I174 | EP003 | STORY_SCRIPT | 3–4 beats in one 8 s clip (ring, speak, tap, walk) gave muddled or incomplete clips | One clip = one moment; at most 2 timed beats, 1 speaker | COVERED | §9 |
| I175 | EP003 | STORY_SCRIPT | Dialogue order and lines not as owner specified | Follow owner's dialogue order exactly (script_v5_short_ta.md) | COVERED | §2 |
| I176 | EP003 | STORY_SCRIPT | Flashback story 2 showed lift listeners 9 s; caller screen blank; film too slow | Every narration beat gets its own story picture; shorten pauses, atempo 1.10 | PARTIAL | §9 |
| I177 | EP003 | STORY_SCRIPT | Owner rejected a watchman reply line | Watchman smiles silently, no reply line | MISSING | - |
| I178 | EP003 | STORY_SCRIPT | Sameer's "எப்படி? சொல்லு!" rejected as not professional | Use "அவங்க எப்படி துஆ செஞ்சாங்க? எங்களுக்கும் சொல்லு, இர்ஃபான்." | MISSING | - |
| I179 | EP003 | STORY_SCRIPT | Unexplained side action (Irfan + old man had no reason) | Every scene must have a reason in the story | COVERED | §3 |
| I180 | EP003 | STORY_SCRIPT | Watchman said "the lift is not working" instead of "the lift has some issue, take the stairs" | Use exact owner wording for lines | COVERED | §2 |
| I181 | GENERAL | ACTION_EXPRESSION | Drops falling indoors; wet man looked up | Wet people keep their eyes level indoors; no window | COVERED | §8 |
| I182 | GENERAL | ACTION_EXPRESSION | Veo animated states like jolt or flicker | Veo animates states; real events (jolt, flicker) made in the edit | COVERED | §13 |
| I183 | GENERAL | ACTION_EXPRESSION | Walking in place on stairs; START and END frames almost same place | START and END positions far apart; camera behind the walker | COVERED | §10 |
| I184 | GENERAL | CAMERA | Rider small and far in single-person frames; "same camera as" far master beat distance | Never say "same camera as" a far master; give new camera distance and % frame height; start new shot from master | COVERED | §9 |
| I185 | GENERAL | DOORS_LOCATION | Door leaf opening toward camera, person hidden behind it | Doors open INTO the flat; leaf visible inside, never in the corridor | COVERED | §8 |
| I186 | GENERAL | DOORS_LOCATION | Lift doors opened in V02; new keyframe showed doors but clip prompt did not mention them | When a keyframe changes, re-read its clip prompt and state every door or object in new frame (shut, still) | MISSING | - |
| I187 | GENERAL | DOORS_LOCATION | Neighbour's door removed from corridor although he lives OPPOSITE | Story geography wins: show every door the story needs, keep it CLOSED and say so; solve animation with cuts | COVERED | §8 |
| I188 | GENERAL | DOORS_LOCATION | Person came out from BEHIND door leaf instead of through doorway | START frame shows person already IN doorway, fully visible, leaf swung open inside; prompt "walks straight out through middle" | COVERED | §8 |
| I189 | GENERAL | DOORS_LOCATION | Veo drew a door leaf in empty doorway when someone walked through | Nobody walks through a doorway on screen; enter and exit at frame EDGE, or cut on a door sound | COVERED | §8 |
| I190 | GENERAL | IDENTITY | Flow blocks ANY image of minors, even made by us | Use 18–19-year-old "young adult, 18" teens; child face only where necessary, else from behind | COVERED | §3 |
| I191 | GENERAL | IDENTITY | Rider's face changed into older man in long edit chain; rider became barefoot | Add person's REF as LAST reference in every frame of chain longer than 2 edits; name footwear in every frame | COVERED | §7 |
| I192 | GENERAL | KEYFRAME_PROCESS | AI badge removal by painting left seams | Remove AI badge by tools/keyframe_clean.py or paste corner from clean sibling image | COVERED | §11 |
| I193 | GENERAL | KEYFRAME_PROCESS | Batched untested shot type | Gate before credit: lint → owner OK on image sheet → ONE test clip per new shot type → then batch | COVERED | §5 |
| I194 | GENERAL | KEYFRAME_PROCESS | ChatGPT drew 8 spikes instead of 7 | Count objects in AI edits and fix them in code | PARTIAL | §11 |
| I195 | GENERAL | KEYFRAME_PROCESS | Clip started from OLD image; account had upload with same file name | Unique upload names per version (S15v7_K03s.jpg) | COVERED | §11 |
| I196 | GENERAL | KEYFRAME_PROCESS | Flow credits spent before voices/timing/continuity settled | Before ANY Flow credit pass the 14-step gate in FLOW_VEO_PLAYBOOK.md §I | COVERED | §5 |
| I197 | GENERAL | KEYFRAME_PROCESS | Image could read as anatomical | Nothing that could read as anatomical | COVERED | §16 |
| I198 | GENERAL | KEYFRAME_PROCESS | Image sheets sent without gate check | Every image sheet passes KEYFRAME_GATE.md (14 rows, PASS/FAIL per frame, zoomed) before sending | COVERED | §12 |
| I199 | GENERAL | KEYFRAME_PROCESS | Keyframes had open mouths, extra people, wrong sleeves, AI badge | Every keyframe: mouths closed, face rules, nobody extra, correct sleeves/shoes/text, AI badge and sparkle removed | COVERED | §11, §16 |
| I200 | GENERAL | KEYFRAME_PROCESS | Keyframe sheet left out whole scenes: no rain shot, no stairs, lift as bare wall panel | Before a sheet: list every START/END file named in clip runner and check each exists in NEW key folder | PARTIAL | §12 |
| I201 | GENERAL | KEYFRAME_PROCESS | Never upload child frames; one speaker per clip; closed-mouth keyframes | End frame = next Start; 1 s action lead; hard first word → lead with ம்ஹூம்/ஹை | COVERED | §12, §13 |
| I202 | GENERAL | KEYFRAME_PROCESS | People far apart, small, far from camera; prompts never stated distance or framing | Every two-person frame: "less than one metre apart" plus framing; person height at least 2/3 of frame in wides | COVERED | §9 |
| I203 | GENERAL | KEYFRAME_PROCESS | Person reference brought its own background (old window and door returned) | LOCK sentence in every frame using a person ref: location is exactly the master plate; refs only for face, body, clothes | COVERED | §7 |
| I204 | GENERAL | KEYFRAME_PROCESS | Prompts typed by hand caused continuity errors | Build all prompts with tools/build_prompts.py; keep bible.json + POSITIONS.md + shots.json | PARTIAL | §13 |
| I205 | GENERAL | KEYFRAME_PROCESS | Put motion details in Veo prompt instead of images | Put almost every detail (position, gap, direction, doors, text, props, patch) INTO images; Veo prompt only says motion | COVERED | §11, §13 |
| I206 | GENERAL | KEYFRAME_PROCESS | Rejected images could be reused in Flow | Block rejected images via flow_reject_guard.cjs (rejected/ folders + flow_rejected_list.txt) | COVERED | §11 |
| I207 | GENERAL | KEYFRAME_PROCESS | Reused background or signature prop from another video | New locations for every video; never reuse background or signature prop | PARTIAL | §8 |
| I208 | GENERAL | KEYFRAME_PROCESS | Separate START and END frames caused morphs and extra people | Make START and END by editing one from the other | COVERED | §11 |
| I209 | GENERAL | KEYFRAME_PROCESS | Video made before owner saw the keyframes | Keyframe sheet → owner OK → credits | COVERED | §5 |
| I210 | GENERAL | LIGHT_LOOK | Childish, cartoon, mascot or game look | Use photoreal 3D camera depth | PARTIAL | §1 |
| I211 | GENERAL | LIGHT_LOOK | No end card per platform | Add end card per platform (YT like/subscribe/bell; FB follow; IG save) clear of Reels UI zones | PARTIAL | §3 |
| I212 | GENERAL | LIGHT_LOOK | Poster used inside video | Poster is cover/thumbnail only, never inside video; big colourful Tamil text added locally plus crop-safe IG version | PARTIAL | §3 |
| I213 | GENERAL | LIGHT_LOOK | Window in indoor scene, which Veo turns into "rain inside" | No window in indoor plates of a rainy story | COVERED | §8 |
| I214 | GENERAL | OWNER_COMMUNICATION | Didn't explain in plain words when asked | Explain what I'm doing in plain words when asked | MISSING | - |
| I215 | GENERAL | OWNER_COMMUNICATION | Didn't wait when owner said "ask before" | When owner says "ask before", explain understanding, ask, and wait | MISSING | - |
| I216 | GENERAL | OWNER_COMMUNICATION | No progress line during long work | Give short progress line during long work | MISSING | - |
| I217 | GENERAL | OWNER_COMMUNICATION | Owner "continue from v6" meant v6 IMAGES + new order + v6 voices; I kept old film and replaced voices | When instruction can mean two things, restate in one line and ASK before building; list what stays and changes | MISSING | - |
| I218 | GENERAL | OWNER_COMMUNICATION | Owner notes not recorded same day | Record each owner note in episode tracker same day and add new rules to this library | COVERED | §2 |
| I219 | GENERAL | OWNER_COMMUNICATION | Posted on social media without owner OK | Telegram only for reviews; never post on social media without owner OK; no task notes on Telegram | COVERED | §18 |
| I220 | GENERAL | OWNER_COMMUNICATION | Promised a time, then did not watch progress | Check logs while waiting; report a stall at once | MISSING | - |
| I221 | GENERAL | OWNER_COMMUNICATION | Publishing without approval | Never publish without the owner's OK | COVERED | §18 |
| I222 | GENERAL | OWNER_COMMUNICATION | Re-asked what was decided | Ask all questions first then work fast; don't re-ask what was decided | MISSING | - |
| I223 | GENERAL | OWNER_COMMUNICATION | Reply not in English or missing Reminders list | Every reply in English and ends with Reminders list | MISSING | - |
| I224 | GENERAL | OWNER_COMMUNICATION | Said "done/PASS" on a partial check | Name what was checked and what was not | MISSING | - |
| I225 | GENERAL | OWNER_COMMUNICATION | Samples/placeholders ("coming") sent instead of complete films | Send only complete films; send one pilot for OK before any batch | PARTIAL | §18 |
| I226 | GENERAL | OWNER_COMMUNICATION | Skipped ChatGPT + Gemini analysis the owner asked for (Chrome down) | Cover EVERY listed source or say clearly which one is missing before moving on | MISSING | - |
| I227 | GENERAL | OWNER_COMMUNICATION | Treated vague positive as approval of everything | Don't treat vague positive ("Ok but not 100%, proceed") as approval; note what is still open | MISSING | - |
| I228 | GENERAL | PACE_EDIT | Content too slow: slow-mo and silences | No slow-mo, no silences; smooth growth with no stage swaps | COVERED | §9, §15 |
| I229 | GENERAL | PACE_EDIT | Sped opening (rain 2x, stairs 2.5x) to hit 55 s target; owner: "too much speed while starting" | Never speed establishing scenes above ~1.3x; tell owner real minimum and let him choose | COVERED | §15 |
| I230 | GENERAL | PLATFORM_TOOLS | Balance computed before refunds arrived was wrong | Compute balance after refunds arrive (within 1 hour) | N/A | - |
| I231 | GENERAL | PLATFORM_TOOLS | Bash `${4:+END=...}` in front of a command is not an assignment (rc=127) | Build the value first (E=...) then pass END="$E" | N/A | - |
| I232 | GENERAL | PLATFORM_TOOLS | Big uploads failed | Use CDP DOM.setFileInputFiles; never press Escape in IG composer | N/A | - |
| I233 | GENERAL | PLATFORM_TOOLS | Browser focused or raised | Background only: headless or CDP background tab; never focus or raise browser; Chrome only | N/A | - |
| I234 | GENERAL | PLATFORM_TOOLS | Browser work stole focus from owner | Do all in background browser; headless Chromium or Target.createTarget {background:true}, never bringToFront | N/A | - |
| I235 | GENERAL | PLATFORM_TOOLS | CDP 9336 "Browser context management is not supported" = Default profile has no open tab | Never close the last Default-profile tab; open one Default window if it happens | N/A | - |
| I236 | GENERAL | PLATFORM_TOOLS | CDP 9336 "Browser context management is not supported" = no open Default tab | Open one Default-profile window; never close the last Default tab | N/A | - |
| I237 | GENERAL | PLATFORM_TOOLS | Character not found; characters belong to a project; NEW=1 makes new project | Create characters in every new project before an Omni clip; chip gate (exit 6) | N/A | - |
| I238 | GENERAL | PLATFORM_TOOLS | ChatGPT key with a new face refused as "prominent people" again | Flow reads the old-worker look, not one face; use consistent vetted faces | N/A | - |
| I239 | GENERAL | PLATFORM_TOOLS | ChatGPT tab left on chatgpt.com/ after failed attach made later connectOverCDP time out | Close that tab via /json/close/ID | N/A | - |
| I240 | GENERAL | PLATFORM_TOOLS | Chrome 9338 quit when flow_close_others.cjs closed its only tab; chain died ECONNREFUSED | flow_close_others.cjs opens about:blank tab first when no tab kept; relaunch with remote-debugging-port | N/A | - |
| I241 | GENERAL | PLATFORM_TOOLS | Closed tab a running chain needed; 30 min lost unnoticed | Close tabs only between jobs; runner opens own tab if missing; read logs every 5–10 min while chain runs | N/A | - |
| I242 | GENERAL | PLATFORM_TOOLS | Credit balance checked by browser | Compute credits with node tools/flow_credits.cjs balance, never by browser checks | N/A | - |
| I243 | GENERAL | PLATFORM_TOOLS | Credits expired unused | Log every take; plan by refresh times so no credit expires unused; report waste honestly | N/A | - |
| I244 | GENERAL | PLATFORM_TOOLS | Credits wasted, balance wrong; balance computed, takes not logged | Spend credits only after owner OKs keyframe sheet; read real balance; log every take | N/A | - |
| I245 | GENERAL | PLATFORM_TOOLS | Credit waste from batch runs without testing | Run 1 test clip per new shot type before the batch; compute credits, don't guess | N/A | - |
| I246 | GENERAL | PLATFORM_TOOLS | Download ENOENT; 2nd CDP client connected during download | Never connect to a Chrome while its flow_page lock is held; wait for /tmp/flow_cdp_PORT.lock | N/A | - |
| I247 | GENERAL | PLATFORM_TOOLS | download.saveAs ENOENT = two runners alive | Before EVERY start confirm ps shows no flow_parallel; start one, save $!, monitor that PID only | N/A | - |
| I248 | GENERAL | PLATFORM_TOOLS | Flow credit balance tool said 50 cr on u/4 and u/5, Flow showed "info" not enough; R5/R5c FAIL EXIT 8 | Probe with DRY=1 or expect EXIT 8; keep spare account with character; create character on fresh account | N/A | - |
| I249 | GENERAL | PLATFORM_TOOLS | flow_credits.cjs balance stale (accounts showed credits but had 0) | Trust the account panel, not the computed number, after a day of runs | N/A | - |
| I250 | GENERAL | PLATFORM_TOOLS | Flow free accounts may be blocked from video 2–5 PM UTC | Never plan a batch in the 19:30–22:30 IST window | N/A | - |
| I251 | GENERAL | PLATFORM_TOOLS | Flow marked accounts "unusual activity" after many image jobs + 5 character creations on same Chrome | On that FAIL screenshot tile, STOP account for run, move shot to account not run today; ≥75 s between generations, ≤3 per account per run, alternate accounts | N/A | - |
| I252 | GENERAL | PLATFORM_TOOLS | flow_parallel_images tile registry keyed only by account number; 9336 u/4 and 9338 p2/4 shared key "4"; "REF NOT FOUND" | Key = CDP:account:projectId (tools/flow_parallel_images.cjs RK) | N/A | - |
| I253 | GENERAL | PLATFORM_TOOLS | flow_reject_guard.cjs joined absolute paths onto ROOT, reported "missing" | Fix with path.resolve | N/A | - |
| I254 | GENERAL | PLATFORM_TOOLS | Flow tabs left open | Close Flow tabs after each job; say how many tabs a job will open | N/A | - |
| I255 | GENERAL | PLATFORM_TOOLS | FLOW_U=N is p2/N in flow_credits on CDP 9338; computed balance wrong by up to 40 cr | Real credits = avatar panel text "N Google Flow credits"; read it then CLOSE the panel | N/A | - |
| I256 | GENERAL | PLATFORM_TOOLS | Flow "What's new" changelog dialog blocks every click on fresh accounts | Press Escape / remove the modal overlay from the DOM | N/A | - |
| I257 | GENERAL | PLATFORM_TOOLS | Fresh Flow tabs show "What's new" modal with Get started disabled; timers stall in background | flow_dismiss.cjs removes modal overlay from DOM; Veo snippet clicks "720p" | N/A | - |
| I258 | GENERAL | PLATFORM_TOOLS | Freshly created background tab generated image but Download menu never opened | Use a tab that has already downloaded once; if a tab fails twice, switch tabs, do not retry blindly | N/A | - |
| I259 | GENERAL | PLATFORM_TOOLS | Generate failed after 30 s wait; "Not enough credits" shows info icon, no arrow | Tools exit 8 "NOT ENOUGH CREDITS" | N/A | - |
| I260 | GENERAL | PLATFORM_TOOLS | Google account panel left open on Flow tab gives submit locator.click Timeout | Run closepanel.cjs before a run | N/A | - |
| I261 | GENERAL | PLATFORM_TOOLS | Image chain sent to tab on Flow HOME page (no project), '+' button missing | One tab per account, must be a /project/ tab; close home tabs | N/A | - |
| I262 | GENERAL | PLATFORM_TOOLS | Job's first ref was not the previous END in the chain | Re-read the job refs before starting; first ref = previous END | N/A | - |
| I263 | GENERAL | PLATFORM_TOOLS | Killed owner's tabs | Kill only my own processes; never touch owner's tabs | N/A | - |
| I264 | GENERAL | PLATFORM_TOOLS | Killed own shell 3rd time with pgrep -f pattern in own command; Monitor until-loop never ends | Find runner PID once, then kill/wait on that PID only | N/A | - |
| I265 | GENERAL | PLATFORM_TOOLS | Killed own shell; pkill -f pattern matched own command | Use pgrep -f "run_video7_[W]\.sh" bracket trick, kill by PID; never kill and restart same runner in one command | N/A | - |
| I266 | GENERAL | PLATFORM_TOOLS | locator.click Timeout on every item = Google account popup open over Flow page | Screenshot tab with no runner active, close popup, then rerun | N/A | - |
| I267 | GENERAL | PLATFORM_TOOLS | Music claims on nasheed beds | Run unlisted YouTube test for music claims before posting publicly | N/A | - |
| I268 | GENERAL | PLATFORM_TOOLS | Old button:has-text("add").last() hit "Create tool" | Use button[aria-label="Add ingredients to the prompt box"] | N/A | - |
| I269 | GENERAL | PLATFORM_TOOLS | Omni character chips live per account; picked accounts by credits | Pick Omni accounts by character, not credits ("CHARACTER NOT FOUND" exits before credit spent) | N/A | - |
| I270 | GENERAL | PLATFORM_TOOLS | Only YouTube linked in profiles | Every profile links ALL platforms; when platform added add link everywhere; where only one link allowed (X) list platforms in bio | N/A | - |
| I271 | GENERAL | PLATFORM_TOOLS | `pgrep -f "x"` inside a while loop matches its own shell | Never wait on a pattern that is in your own command | N/A | - |
| I272 | GENERAL | PLATFORM_TOOLS | pip install insightface hung 30+ min (build deps) | Use ~/ilm-tools/faceswap (onnxruntime port, models in models/) | N/A | - |
| I273 | GENERAL | PLATFORM_TOOLS | Pixabay play button aria-label="paused" and play fires no .mp3 request; mp3 null for every track | Click button[aria-label="paused"] + fallback to page's cdn.pixabay.com/download/audio/…<id>.mp3 link | N/A | - |
| I274 | GENERAL | PLATFORM_TOOLS | `pkill -f` pattern in own command line killed the shell | Use pgrep and check with ps; kill by PID only | N/A | - |
| I275 | GENERAL | PLATFORM_TOOLS | Playwright setInputFiles hangs on big uploads | Use CDP DOM.setFileInputFiles; never press Escape in IG composer; turn AI label on everywhere | N/A | - |
| I276 | GENERAL | PLATFORM_TOOLS | Playwright setInputFiles timed out on hidden "Attach files" input in background tab | Use CDP DOM.setFileInputFiles; no bringToFront | N/A | - |
| I277 | GENERAL | PLATFORM_TOOLS | `rc=$?` after `/ tail` is tail's status | Judge by the log line (characters:/saved), not rc | N/A | - |
| I278 | GENERAL | PLATFORM_TOOLS | Runner FAIL regex read OLD failed tiles (false FAIL while clip generated and charged) | Only a NEW failed message counts, newest = first in page text; if FAIL but credits dropped, download newest tile | N/A | - |
| I279 | GENERAL | PLATFORM_TOOLS | Said 'wait until tomorrow' while u/4 had 50 fresh credits and the characters | Before saying 'no account', check EVERY account holding the characters for open tab on RIGHT project and real credits | N/A | - |
| I280 | GENERAL | PLATFORM_TOOLS | Second CDP client during flow_parallel made every download fail with ENOENT | Nothing else may connect to that Chrome while a batch runs; fetch with flow_dl_first.js | N/A | - |
| I281 | GENERAL | PLATFORM_TOOLS | Second CDP client (screenshots/inspection) during Flow runner breaks download.saveAs | Inspect only after run ends; read document.body.innerText for background tabs | N/A | - |
| I282 | GENERAL | PLATFORM_TOOLS | Setup could not click "New project"; promo dialog covered page; --start-minimized does not render | flow_setup_account_bg.cjs closes promo first and DOM-clicks; never start automation Chrome with --start-minimized | N/A | - |
| I283 | GENERAL | PLATFORM_TOOLS | Sparkle left on START/END refs | Run keyframe_clean.py before the JPEG upload | N/A | - |
| I284 | GENERAL | PLATFORM_TOOLS | Started next image run while previous runner still exiting; old client disconnected, downloads failed | Before starting a Flow run, wait with no cap and confirm ps shows no flow runner | N/A | - |
| I285 | GENERAL | PLATFORM_TOOLS | Stored laptop password in memory | Never store laptop password in memory | N/A | - |
| I286 | GENERAL | PLATFORM_TOOLS | Telegram 50 MB limit | Send _tg copy (crf 24 veryfast) with scene labels | N/A | - |
| I287 | GENERAL | PLATFORM_TOOLS | Tested new Omni shot type at 720p (3 cr/s) first | Test a new Omni shot type at 360p (1 cr/s) before 720p | N/A | - |
| I288 | GENERAL | PLATFORM_TOOLS | Tracker note said Kareem/Yusuf on u/0 but u/0 had no Kareem | Verify character presence per account before planning | N/A | - |
| I289 | GENERAL | PLATFORM_TOOLS | Two Flow/CDP jobs at once caused click timeouts | Never run two Flow/CDP jobs at once; run one job with all accounts | N/A | - |
| I290 | GENERAL | PLATFORM_TOOLS | u/7 flagged "unusual activity" | Stop flagged accounts for the run; move shots to accounts not run today | N/A | - |
| I291 | GENERAL | PLATFORM_TOOLS | "Unusual activity", 3 accounts flagged; 4 chains parallel, 24 open tabs | Max 2 chains per PC; max 3 tabs per Chrome; run flow_close_others.cjs before each account | N/A | - |
| I292 | GENERAL | PLATFORM_TOOLS | "Unusual activity" blocks | ≤3 clips per account per run, 60-90 s pauses, ~5 accounts at once max, plain prompts no violence words, stop flagged account for day | N/A | - |
| I293 | GENERAL | PLATFORM_TOOLS | Uploaded same kind of images to Flow again and again | Every file ref uploaded ONCE per account project; reuse tile by name (flow_tiles_registry.json) | N/A | - |
| I294 | GENERAL | PLATFORM_TOOLS | Veo (flow_gen.js) does not set the mode | A tab on Flow home page gives "waiting for getByText('Start')": close home tab, use project tab | N/A | - |
| I295 | GENERAL | PLATFORM_TOOLS | Veo refuses faces resembling a real actor ("prominent people") | Use Omni with the saved Character (silent) for such shots | N/A | - |
| I296 | GENERAL | PLATFORM_TOOLS | Videos 19:30–22:30 blocked; Flow peak block | Plan videos outside the block; images are fine | N/A | - |
| I297 | GENERAL | POSITION | Customer not in his doorway; geometry not stated front-on | Say where the camera looks and where each person stands (threshold, wall, side) | MISSING | - |
| I298 | GENERAL | POSITION | K05s showed customer's door front-on at END of corridor but door is on LEFT wall | Keep master's camera axis for every frame; place people relative to master walls; never "front-on" to side-wall door | COVERED | §8 |
| I299 | GENERAL | POSITION | Screen sides swapped between shots; 180° rule broken; gate checked frames alone | One side map per scene written into every prompt; gate G24 compares wide and OTS side by side | COVERED | §9,§12 |
| I300 | GENERAL | PROMPT_WORDING | Keyframe and clip prompts in one folder with same names overwrote each other | Keep keyframe prompts in prompts_keys/ | MISSING | - |
| I301 | GENERAL | PROMPT_WORDING | Lift doors opened; Avoid line named the unwanted action | Never name an unwanted action; state the wanted state positively | COVERED | §13 |
| I302 | GENERAL | PROMPT_WORDING | Prompt not motion-only or too long | Prompt standard: motion only, 60-130 words, one moment and one speaker per clip, positive wording, lint PASS | COVERED | §13 |
| I303 | GENERAL | PROPS | Black bag instead of the white bag; prop not named in new location frame | Name every prop with colour in every frame | COVERED | §8 |
| I304 | GENERAL | PROPS | No platform end card | Add end card per platform (YT like/share/subscribe/bell; FB follow; IG save) clear of Reels UI zones | MISSING | - |
| I305 | GENERAL | PROPS | Poster used as cover inside the video | Poster is cover/thumbnail only, never inside the video | MISSING | - |
| I306 | GENERAL | PROPS | Prop continuity broken: C7 ends with towel AND glass handed over, C8 started from older frame | Within continuous scene, START of next clip = LAST frame of previous clip; keep prop ledger per shot | COVERED | §9,§12 |
| I307 | GENERAL | PROPS | Tamil text needed on poster; ChatGPT can't write Tamil | Very big colourful Tamil text added locally; keep crop-safe version for IG grid | N/A | - |
| I308 | GENERAL | QA_PROCESS | A running chain broke with syntax error; edited bash script while it ran | Copy the runner (run_x_W.sh) and run the copy; never edit a running file | PARTIAL | §17 |
| I309 | GENERAL | QA_PROCESS | Called something "validated" without zooming in | Don't call validated without zooming in; Whisper "PRESENT" does not mean good quality | COVERED | §12 |
| I310 | GENERAL | QA_PROCESS | ChatGPT treated as decision-maker | ChatGPT = advice only; Claude decides | COVERED | §2 |
| I311 | GENERAL | QA_PROCESS | Checked a sheet at thumbnail size | Inspect each frame full size, in tiles (faces, hands, doors, edges, props) | COVERED | §12, §16 |
| I312 | GENERAL | QA_PROCESS | Dialogue lines missing or unverified in final file | Whisper every dialogue line per slot in FINAL file + ChatGPT TEXT cross-check | COVERED | §17 |
| I313 | GENERAL | QA_PROCESS | Didn't tick pre-post checklist | Tick docs/PREPOST_CHECKLIST.md before posting: PJ/TNTJ, strict wording, kids setting off, AI labels, IG 9:16, pinned comment | COVERED | §18 |
| I314 | GENERAL | QA_PROCESS | Owner corrections not recorded | Save every owner correction (scripts/formats too) to MISTAKES_LIBRARY.md at once | COVERED | §2 |
| I315 | GENERAL | QA_PROCESS | Rendered and ran Chrome Flow at same time on 8 GB RAM | Don't render and run Chrome Flow at same time | N/A | - |
| I316 | GENERAL | QA_PROCESS | Reused an old clip that breaks a new rule (V04 outward door) | When a rule changes, re-check EVERY clip in the cut, reused ones too | COVERED | §2 |
| I317 | GENERAL | QA_PROCESS | Sent samples or placeholders | Never send samples or placeholders; send complete films, one pilot before batch | COVERED | §18 |
| I318 | GENERAL | QA_PROCESS | Third person or animal walking in, headscarf coming off, face turning, morphing | Check every take on a 0.25–0.5 s frame sheet | COVERED | §17 |
| I319 | GENERAL | QA_PROCESS | This PC slept 01:10-06:55 during render | Keep this PC awake during render | N/A | - |
| I320 | GENERAL | QA_PROCESS | Yesterday's analysis saved in files + memory, not in a Claude artifact | Library links the method: feedback_s13_v20_approved_method.md | N/A | - |
| I321 | GENERAL | RELIGION_CONTENT | Closing message was self-made slogan | Closing message is exact ayah or hadith line, never self-made slogan | COVERED | §3 |
| I322 | GENERAL | RELIGION_CONTENT | Didn't check order of hadith verification | Check sunnah.com + published Tamil translation → onlinepj → TNTJ → rejection check; if rejected DROP and tell owner | COVERED | §3 |
| I323 | GENERAL | RELIGION_CONTENT | Hadith not Muttafaq ʿalayh or story not authentic | Use only Bukhari AND Muslim hadith plus the true story | COVERED | §3 |
| I324 | GENERAL | RELIGION_CONTENT | Invented visual detail (a rock) not in narrations; Muslim 2747 says a tree | Check Arabic of ALL parallel narrations before keyframes | COVERED | §3 |
| I325 | GENERAL | RELIGION_CONTENT | Risk of depicting Prophet, Companions, angels, Allah, Paradise, Hell | Never depict Prophet ﷺ, Companions, angels, Allah, Paradise, Hell or unseen; flashback imam shown from behind | COVERED | §3 |
| I326 | GENERAL | RELIGION_CONTENT | Risk of depicting Prophet, Companions, angels, Allah, Paradise, Hell | Never depict them; flashback people from behind, face never seen | COVERED | §3 |
| I327 | GENERAL | SOUND_MUSIC | "Audio generation failed" 3x; Google audio filter | Settings "Return silent videos" ON for silent clips (flow_silent_on.js) | N/A | - |
| I328 | GENERAL | SOUND_MUSIC | Boy's/girl's pitch differed across clips; Tamil runs ~30% longer than English | Match pitch across clips (rubberband); budget Tamil length | PARTIAL | §15 |
| I329 | GENERAL | SOUND_MUSIC | Filtered-noise beds, hiss, whooshes sounded like sea waves | Never use filtered-noise beds, hiss or whooshes | COVERED | §15 |
| I330 | GENERAL | SOUND_MUSIC | Hindi v2 jumped to 13 s on play; audio stream began at 13.33 s; amix had no silent base | Every dub/mix: silent base (anullsrc, full length) in voice amix; ffprobe BOTH streams start_time≈0 and duration≈film | COVERED | §17 |
| I331 | GENERAL | SOUND_MUSIC | Kept Veo music and SFX | Veo music and SFX never kept; Demucs takes vocals only | COVERED | §15 |
| I332 | GENERAL | SOUND_MUSIC | Loudness not set | Loudness −16 LUFS, peak ≤ −1.5 dBFS | COVERED | §15 |
| I333 | GENERAL | SOUND_MUSIC | Synthesised scratchy or cartoon SFX (boings, plucks) | Use real recorded foley only, each sound tied to a visible event | COVERED | §15 |
| I334 | GENERAL | SOUND_MUSIC | Synth scratch/hiss; bed loop had 25 s edge silence (EP001) | Use humming bed (no instruments) + real foley; bed loop must have no edge silence | COVERED | §15 |
| I335 | GENERAL | SOUND_MUSIC | Veo music/SFX/BGM kept in edit | Remove Veo music with Demucs; never keep Veo SFX/BGM | COVERED | §15 |
| I336 | GENERAL | SPEECH_LIPSYNC | Brackets in Tamil translation are translator additions | Never speak bracketed translator additions as hadith | COVERED | §3 |
| I337 | GENERAL | SPEECH_LIPSYNC | Child TTS voices all rejected (Edge, AI Studio, Sarvam+Praat, ElevenLabs) | Use Veo's own voice + lip-sync (option A) | MISSING | - |
| I338 | GENERAL | SPEECH_LIPSYNC | Google preset voices and child TTS rejected | Tamil narrator = voice D (Inworld Aarav → OpenVoice → Grayson tone); characters = Veo's own voice; match pitch across clips | PARTIAL | §15 |
| I339 | GENERAL | SPEECH_LIPSYNC | Hindi dub placed each WHOLE line at clip start; Hindi sentences drifted from Tamil mouths | Dub sentence by sentence: cut takes at pauses, start each Hindi sentence where Tamil starts, tempo 1.0–1.25 | MISSING | - |
| I340 | GENERAL | SPEECH_LIPSYNC | Picture and vocals cut with different windows | Cut picture and Demucs vocals with SAME windows and speed, then run cross-correlation sync check on every line | MISSING | - |
| I341 | GENERAL | SPEECH_LIPSYNC | Tamil lip-sync officially unsupported | Plan around it; use `X says:` colon not quotes | PARTIAL | §13 |
| I342 | GENERAL | SPEECH_LIPSYNC | Voice not on visible speaker | Plan shot list per line: each character line gets own shot of that speaker talking; narrator only over closed mouths | COVERED | §13 |
| I343 | GENERAL | SPEECH_LIPSYNC | Wrong speaker; two faces visible; speaker named only by name | One speaker per clip, OTS or single so only speaker's face visible; speaker = clothes + side | COVERED | §13 |
| I344 | GENERAL | STORY_SCRIPT | "Asked new, you followed old" (Infinite Grain) | New video must be new: new source text, view, palette and locations | MISSING | - |
| I345 | GENERAL | STORY_SCRIPT | Didn't show complete script before production | Show COMPLETE script word for word with source, every shot, cards and sound before production | COVERED | §5 |
| I346 | GENERAL | STORY_SCRIPT | Hadith episode became a lecture instead of story | Present-day story + dialogue → elder tells → hadith flashback → change | COVERED | §3 |
| I347 | GENERAL | STORY_SCRIPT | Old concept reused with new colour or background | Check EPISODES.md and video-dead-ends format list before planning | MISSING | - |
| I348 | GENERAL | STORY_SCRIPT | Story opened with explanation text instead of emotion | Open with emotion (sorrow, question, excitement), then the Islamic answer | COVERED | §5 |
| I349 | GENERAL | STORY_SCRIPT | v7 re-ordered OLD v6 clips; AI voice-over mixed with Veo voices; owner: "need to recreate all scenes" | When story order changes, write NEW shot list, make new keyframes and clips; never force old clips into new structure | MISSING | - |
| I350 | S01 | RELIGION_CONTENT | Invented a rock; Muslim 2747 says a tree | Every visual detail must come from narrations; check Arabic of all parallel narrations | COVERED | §3 |
| I351 | S06 | SPEECH_LIPSYNC | Added hook words and invented narration to hadith line | Every spoken hadith line = published Tamil translation with small language tweaks only | COVERED | §3 |
| I352 | S08 | IDENTITY | Bare forearm, patterned sleeve and bangles on woman | Women modest: sleeves to wrists, hijab covering neck where hijab worn | COVERED | §3 |
| I353 | S08 | IDENTITY | Face hidden in start frame made Veo invent a new face | Use face-visible start frames (K01b) | MISSING | - |
| I354 | S08 | IDENTITY | Faces not in the Flow account that made keyframes | Faces stay in the Flow account that made keyframes; for other accounts remake from REF_* uploads | MISSING | - |
| I355 | S08 | LIGHT_LOOK | Sparkle watermark on keyframes | Clean with keyframe_clean.py and upload cleaned copies | COVERED | §11 |
| I356 | S08 | PLATFORM_TOOLS | Connecting 2nd CDP client during Flow generation caused download ENOENT | Never connect a 2nd CDP client while a Flow clip is generating | N/A | - |
| I357 | S08 | PLATFORM_TOOLS | Keyframe uploads/moves between accounts wasted time | Generate keyframes in the account with full credits that will make that clip | N/A | - |
| I358 | S08 | PLATFORM_TOOLS | u/0 returned "unusual activity" Failed (not charged) | Run clips on other accounts with uploaded start frames; u/5 agent toggle must be OFF | N/A | - |
| I359 | S08 | PROPS | Cloth over faces looked ghost-like | No cloth over faces | MISSING | - |
| I360 | S08 | PROPS | Man peeking from a door in C06 | No extra or unknown people in frame | COVERED | §3 |
| I361 | S08 | PROPS | Veo swapped tiffin to pot and left spoon inside closed kulambu box | Prompt: small vessel stays, spoon lifted OUT and laid on counter before lid closes; check prop continuity on frame sheet | MISSING | - |
| I362 | S08 | QA_PROCESS | Film sent to Telegram without Gemini/ChatGPT review, per-slot Whisper, watermark check | Before ANY send: Gemini video review + ChatGPT text check + Whisper final per slot + watch full film | COVERED | §17, §18 |
| I363 | S08 | QA_PROCESS | Whisper on whole file hallucinated | Verify per split segment | COVERED | §17 |
| I364 | S08 | RELIGION_CONTENT | Used hadith only on hadithanswers (Muslim 2624) | Muttafaq ʿalayh only: in BOTH Bukhari and Muslim with connected chain; no muʿallaq | COVERED | §3 |
| I365 | S08 | SOUND_MUSIC | Narrating voice too slow, boring | Make narrating voice a little faster (~3 words/s for Knox) | COVERED | §15 |
| I366 | S08 | SPEECH_LIPSYNC | Voice not in sync with character, no lipsync, slow, improper dialogue, wrong character choice | Test Veo native dialogue+lipsync on 2–3 clips with Gemini review each step | PARTIAL | §13 |
| I367 | S09 | ACTION_EXPRESSION | Accident keyframes started with bike already touching car; no collision seen | Show before, contact, after; action must be seen before its sound | COVERED | §10 |
| I368 | S09 | ACTION_EXPRESSION | Accident never shown | Action must be SEEN before its sound: before→contact→after keyframes | COVERED | §10 |
| I369 | S09 | PACE_EDIT | Long static shots under narration (7.4 s wide crowd, 8 s close-up) | No static shot >4 s under narration; use short reaction inserts | COVERED | §9 |
| I370 | S09 | POSITION | Damage changed side between shots | Vehicles RHD; driver uses RIGHT door; damage stays on same side in every shot | COVERED | §8 |
| I371 | S09 | POSITION | Hit happened away from damage; people moved from where they ended; vehicle reversed | Write POSITIONS before keyframes: travel direction, each person/vehicle side, damaged side | MISSING | - |
| I372 | S09 | POSITION | India is right-hand drive; driver door/side and damage side unclear | Every car prompt states RHD + which door/side; check driver enters/exits RIGHT door; damage same side every shot | COVERED | §8 |
| I373 | S09 | POSITION | Many persons/objects made Veo mix up positions | Keep cast to 2–3 people, max 2 in any shot, no crowds, few moving objects | PARTIAL | §3 |
| I374 | S09 | POSITION | Mirror detail kept failing | When a detail keeps failing, HIDE it with framing or crop instead of regenerating again and again | MISSING | - |
| I375 | S09 | PROPS | Broken mirror kept drawn whole by Flow | Hide the failing detail (body, framing, crop) instead of regenerating repeatedly | MISSING | - |
| I376 | S09 | PROPS | Two women appeared in K4 | No extra or unknown people | COVERED | §3 |
| I377 | S09 | QA_PROCESS | Pilot sent without ChatGPT review | Run ChatGPT review before every pilot | COVERED | §5 |
| I378 | S09 | SPEECH_LIPSYNC | Character lines played over shots where that speaker is not visibly talking | Each character line gets its own on-screen speaker shot, face visible | COVERED | §13 |
| I379 | S09 | SPEECH_LIPSYNC | "அதாவது" was spoken but not in hadith | Never speak words not in the hadith translation | COVERED | §3 |
| I380 | S09 | STORY_SCRIPT | India shown with wrong-hand-drive cars | Real-world facts must be right: India = right-hand-drive cars | COVERED | §8 |
| I381 | S09 | STORY_SCRIPT | Sorry or luck looked like the cause of change | Islamic act must be visible turning point; raise stakes then change happens ON the dua or deed | MISSING | - |
| I382 | S09 | STORY_SCRIPT | "The Ashes" Bukhari 3481 dropped because it only showed Jannah/forgiveness | Every video shows how Islam shapes life AND its benefit in this world, not only Jannah | MISSING | - |
| I383 | S09 | STORY_SCRIPT | v6 had crowds | Keep cast small: 2-3 people, at most 2 in a shot, no crowds | COVERED | §3 |
| I384 | S09 | STORY_SCRIPT | v6 had "no logic and continuation" | Story logic must read as cause→effect with clear continuation | MISSING | - |
| I385 | S10 | SPEECH_LIPSYNC | Used "திருப்தி" and "உதாரணம்" instead of correct Tamil Muslim usage | Use "அல்லாஹ்வின் பொருத்தம்" not "திருப்தி"; "உவமை" not "உதாரணம்"; elder says உனக்கு to younger | MISSING | - |
| I386 | S10 | STORY_SCRIPT | Crammed story into 30 s | Owner sets length per episode; never cram a story into 30 s | COVERED | §19 |
| I387 | S10 | STORY_SCRIPT | Thorn moving a branch was "not weightage" | Story needs real sacrifice for a stranger in visible need that removes a struggle (before→work→after) | MISSING | - |
| I388 | S11 | STORY_SCRIPT | B2442 "a Muslim is a brother of a Muslim" dropped | Videos are for public: use hadiths about mercy to all people of any religion | MISSING | - |
| I389 | S11 | STORY_SCRIPT | Narrator text not plain written Tamil | Narrator text stays in plain written Tamil; show jokes on screen never narrate them | MISSING | - |
| I390 | S12 | ACTION_EXPRESSION | He turned to her before "அண்ணா" | He turns to her only after "அண்ணா"; she faces him not the receptionist | PARTIAL | §10 |
| I391 | S12 | ACTION_EXPRESSION | Joined palms (namaste) appeared in M6, M10 and v9 end | No joined palms; cut before the gesture | COVERED | §10 |
| I392 | S12 | ACTION_EXPRESSION | Running picture and running down stairs | No running picture; rushed arrival told by running-footstep sound only | PARTIAL | §10 |
| I393 | S12 | ACTION_EXPRESSION | She looked at door instead of him at end | Eyes go to the thing they react to; at end she watches HIM with joyful cry not the door | PARTIAL | §10 |
| I394 | S12 | ACTION_EXPRESSION | She touched his arm in T7 first take | Unrelated man and woman never look like a couple: 1-3 m gap, angled bodies, no touching; hands stay pressed on chest | COVERED | §3 |
| I395 | S12 | DOORS_LOCATION | Door colour or darkness changed (KB7 dark door) | Never change the door's colour or darkness | COVERED | §8 |
| I396 | S12 | DOORS_LOCATION | Door opened by itself | No door opens by itself | MISSING | - |
| I397 | S12 | DOORS_LOCATION | He touched other doors and waited at door | He pushes ONE leaf of wide theatre double door once and walks straight in; doesn't touch other doors or wait | MISSING | - |
| I398 | S12 | DOORS_LOCATION | New door added near camera (KB5) | Never add a new door near the camera | MISSING | - |
| I399 | S12 | IDENTITY | No hijab because only young man shows religion through cap, beard, T-shirt | Only the young man shows religion through cap, beard and T-shirt; woman no hijab | MISSING | - |
| I400 | S12 | IDENTITY | Veo added bindi from wide start frame in M1a | No bindi or red forehead dot; start lip-sync clips from close clean face | COVERED | §3 |
| I401 | S12 | KEYFRAME_PROCESS | Built new image from frame of a shot owner rejected (KM5s from old M5) | Never build new image from a rejected shot's frame | COVERED | §11 |
| I402 | S12 | KEYFRAME_PROCESS | Cotton patch looked like blood splash or sponge | Tight zoom check every image before sending: arms, hands, T-shirt text, doors, feet, patches, badges | COVERED | §16 |
| I403 | S12 | KEYFRAME_PROCESS | He wore sandals instead of black shoes | Zoom into feet before sending; shoes must be black shoes not sandals | COVERED | §7, §16 |
| I404 | S12 | KEYFRAME_PROCESS | KM5s was cut from rejected old M5 shot and used again | When owner rejects an image, move to rejected/ or add to list immediately; never reuse | COVERED | §11 |
| I405 | S12 | KEYFRAME_PROCESS | New stairs/entrance images disliked | Don't redo images owner liked; keep the liked view when building new part | PARTIAL | §11 |
| I406 | S12 | KEYFRAME_PROCESS | Spent long time mirroring close-ups and repainting T-shirt text without asking owner | Confirm plan with owner before any non-simple fix; give 3-5 options simplest first with cost and time | PARTIAL | §18 |
| I407 | S12 | KEYFRAME_PROCESS | Too few images caused confusion | Create as many images as needed to avoid confusion: one image per beat | COVERED | §5 |
| I408 | S12 | KEYFRAME_PROCESS | T-shirt read "TI THERS" | Zoom into T-shirt text before sending; turn him three-quarter to camera, never mirror shots with text | COVERED | §16 |
| I409 | S12 | LIGHT_LOOK | Blur frame (smaller picture inside out-of-focus frame) rejected | No blur frame; for faces too close use proper two-shot | MISSING | - |
| I410 | S12 | LIGHT_LOOK | Broad detection mask smeared her dress on poster D | Paint out only mark itself in tight boxes | PARTIAL | §16 |
| I411 | S12 | LIGHT_LOOK | Poster showed hero smiling instead of emotional person | Poster shows emotional person: girl crying not hero smiling | MISSING | - |
| I412 | S12 | LIGHT_LOOK | Seal named wrong source (நபிமொழி instead of குர்ஆன் for verse) | Seal must name right source: குர்ஆன் for verse | MISSING | - |
| I413 | S12 | LIGHT_LOOK | Title didn't create urgency or curiosity | Title must create urgency and curiosity without spoiling end or using death word | MISSING | - |
| I414 | S12 | LIGHT_LOOK | Veo added red bindi to woman from wide start frame, burned-in subtitles, joined palms after line | Check every clip's face, chest, hands at 4 fps; start lip-sync from close clean face; cut before gesture | PARTIAL | §16 |
| I415 | S12 | LIGHT_LOOK | Veo/Flow sparkle and "Veo" marks on poster stills | Remove marks; paint out only mark pixels in tight boxes; copying block leaves visible patch | PARTIAL | §11 |
| I416 | S12 | PACE_EDIT | Changed liked parts when making new version | Keep liked parts exactly; when owner says "take v9 0:44 to end" reuse those clips and windows, change only what named | PARTIAL | §18 |
| I417 | S12 | PACE_EDIT | Door wait too long | Remove door scene (S12 v11) | COVERED | §9 |
| I418 | S12 | PACE_EDIT | Ended abruptly | Don't end abruptly; let last shot breathe with fade and card | PARTIAL | §9 |
| I419 | S12 | PACE_EDIT | His 3 s walk from theatre door to her too long (0:43-0:46) | Remove long walks; S12 v11 removed it | COVERED | §9 |
| I420 | S12 | PACE_EDIT | Silences ≥ 0.6 s between lines and slow-motion stretches | No silences ≥ 0.6 s between lines, no slow-motion except where owner asks | COVERED | §15 |
| I421 | S12 | PACE_EDIT | Static shot longer than 3-4 s under narration | No static shot longer than 3-4 s under narration; cut long walks and waits | COVERED | §9 |
| I422 | S12 | PACE_EDIT | Walk too long | Speed up walk (1.6×) or cut | COVERED | §15 |
| I423 | S12 | PLATFORM_TOOLS | "Audio generation failed" sometimes still charged | Try simpler Audio line, silent mode for no-speech clips, delete failed tiles, another start frame or account | N/A | - |
| I424 | S12 | PLATFORM_TOOLS | T5 failed 4× on KT1c | Switch start frame or account (worked from KO4c) | N/A | - |
| I425 | S12 | POSITION | He came from operation theatre | He must never come from operation theatre; arrives by footstep SOUND only in fixed reception view | MISSING | - |
| I426 | S12 | POSITION | M6 and M8 had him looking wrong way (180° rule) | Write POSITIONS before keyframes; if she left and he right in wide, his close-ups look LEFT and hers RIGHT | COVERED | §9 |
| I427 | S12 | POSITION | Over-the-shoulder shots across desk looked awkward | Put them side by side same side of desk: she left, he right, about 3 ft apart | MISSING | - |
| I428 | S12 | POSITION | She stood in new spot in v9 O1 | People stay where they ended up; after donation she stands at the bench where she was sitting | COVERED | §10 |
| I429 | S12 | PROMPT_WORDING | Burned reference text labels into video | Do not burn scene labels into video; owner said remove reference text from view | COVERED | §3 |
| I430 | S12 | PROPS | Big white dressing read as splash or sponge | Never big white dressing; neat small cotton ball with tape | MISSING | - |
| I431 | S12 | PROPS | Flow kept drawing donor patch on right arm | Donor patch: neat small cotton ball with tape on LEFT inner elbow; paste locally if Flow keeps drawing right arm | MISSING | - |
| I432 | S12 | PROPS | Stranger at frame edge in M7, cropped | No extra or unknown people; crop out strangers | COVERED | §3 |
| I433 | S12 | PROPS | T-shirt text broke in profile ("TI THERS") | Turn him three-quarter to camera so BE KIND / TO / OTHERS reads | MISSING | - |
| I434 | S12 | PROPS | T-shirt text broke in profile | Turn him three-quarter to camera so "BE KIND / TO / OTHERS" on 3 lines reads correctly | MISSING | - |
| I435 | S12 | PROPS | Veo added burned-in subtitles in M10 | Crop off burned-in subtitles | MISSING | - |
| I436 | S12 | PROPS | Veo added person picking something from wall during donation | Check every clip at 4 fps; only use calm part | MISSING | - |
| I437 | S12 | PROPS | Veo added text on back of T-shirt in B5 | Check every clip at 4 fps for added text before edit | MISSING | - |
| I438 | S12 | PROPS | White cotton/tape patch on donor's arm read as blood splash/sponge | No dressing on the arm at all | MISSING | - |
| I439 | S12 | QA_PROCESS | Owner rejected what I "validated" too fast | Zoom into every image (arms, hands, text, doors) BEFORE sending | COVERED | §12, §16 |
| I440 | S12 | QA_PROCESS | render_s12_v9.py --dry started full render because script only knows --plan | Read a script's usage line before passing flags | N/A | - |
| I441 | S12 | QA_PROCESS | X/Threads first build dropped end card: video stopped 74.6 s, audio 76.8 s | Check stream lengths of every built file (ffprobe video AND audio); build in two steps and check last frame | COVERED | §17 |
| I442 | S12 | RELIGION_CONTENT | Quran card text not exact | Quran card = Jan Trust exact text with NFC-normalised match | COVERED | §3 |
| I443 | S12 | RELIGION_CONTENT | Wrote that giving blood breaks the fast | Never write that giving blood breaks the fast; he ATE before donating, Ramadan not named | MISSING | - |
| I444 | S12 | SOUND_MUSIC | Missing natural environment sound | Add natural environment sound where owner asks; murmur goes in ducked group because it masked lines | PARTIAL | §15 |
| I445 | S12 | SOUND_MUSIC | Nasheed BGM not matched to situation | Nasheed BGM by situation: worry→hope→gratitude with end rising; human voice only no instruments; ducked under every voice with sidechain | PARTIAL | §15 |
| I446 | S12 | SOUND_MUSIC | Walk lacked proper footstep sounds | His walk needs proper footstep sounds | MISSING | - |
| I447 | S12 | SPEECH_LIPSYNC | Veo lines about 6 s of speech | Keep each Veo line under 5 s of speech | COVERED | §13 |
| I448 | S12 | SPEECH_LIPSYNC | Veo put male voice on first word of woman's clip (124 Hz vs 300) | 1 s silent lead in every lip-sync prompt; pitch-check the first word | COVERED | §13 |
| I449 | S12 | SPEECH_LIPSYNC | Veo put MALE voice on woman's first word (120 Hz instead of 300 Hz) | Prevent with 1 s silent lead in prompt then pitch-check first word; fix by pasting her own word | COVERED | §13 |
| I450 | S12 | STORY_SCRIPT | Blood collected during operation, wrong | Real-world facts must be right: blood collected BEFORE operation | COVERED | §8 |
| I451 | S12 | STORY_SCRIPT | Dialogue didn't sound like natural pairs | Dialogue must sound natural, each line answering the previous one | MISSING | - |
| I452 | S12 | STORY_SCRIPT | Repeated same phrase or idea twice | No repeated dialogue: same phrase or idea only once | MISSING | - |
| I453 | S12 | STORY_SCRIPT | Thank-you lines written as questions | Thank-you lines are statements, not questions | MISSING | - |
| I454 | S12 | STORY_SCRIPT | Used death words | No death words in script | MISSING | - |
| I455 | S12 | STORY_SCRIPT | v3 "not engaging, words not everyday" | Use everyday Tamil everyone understands and engaging lines | MISSING | - |
| I456 | S13 | ACTION_EXPRESSION | After 2.25 s a dissolve-zoom morph, mouth opens; near-identical START/END | Use 0–2.25 s plus a cutaway | PARTIAL | §9 |
| I457 | S13 | ACTION_EXPRESSION | Flashback shot had man moving mouth or touching face over narration | Drop such flashback shots | PARTIAL | §10 |
| I458 | S13 | ACTION_EXPRESSION | Flow "tears" came out as tap-water stream | Drop crying close-ups | COVERED | §10 |
| I459 | S13 | ACTION_EXPRESSION | Grieving father broke into a broad smile while listening ("small hopeful look") | Say "face stays sad and worried, no smile, faint uncertain hope" | COVERED | §10 |
| I460 | S13 | ACTION_EXPRESSION | Sad lines read wrong | Write "face stays sad and serious, brows drawn together"; smiling/laughing on Avoid list | COVERED | §10 |
| I461 | S13 | DOORS_LOCATION | Sea appeared in a stalls scene; props/ambient didn't match frame | Location continuity; props follow story (he takes his phone); ambient matches what is in frame | COVERED | §8 |
| I462 | S13 | LIGHT_LOOK | Burned Tamil captions and Tamil end card in picture | NO text of any language in picture; subtitles = SRT per language in YouTube Studio; closing hadith line spoken not written | COVERED | §3 |
| I463 | S13 | LIGHT_LOOK | Closing hadith banner needs text in all languages | Exception: closing hadith banner may carry text when showing ALL video's languages together (TA+EN+HI) | COVERED | §3 |
| I464 | S13 | PACE_EDIT | Film needed shortening without chained re-encodes | Speed 1.12x except flashback narration 1.0x; middle of speech pauses 2x; render from ORIGINAL with one speed map | COVERED | §15 |
| I465 | S13 | PACE_EDIT | Long voice lines over one still broke 3-4 s rule | Render a second angle (_b) and cut | COVERED | §9 |
| I466 | S13 | PACE_EDIT | Rejected shot kept as fallback | Cut it or cover audio with a no-lips shot (cry over run seen from behind) | PARTIAL | §18 |
| I467 | S13 | PLATFORM_TOOLS | AI Studio TTS and Flow on same Chrome caused connect timeouts and Flow download ENOENT | Run AI Studio TTS and Flow one after the other, never at same time | N/A | - |
| I468 | S13 | PLATFORM_TOOLS | Killed TTS takes left AI Studio tabs open (22 tabs, Chrome choked) | Ensure take.cjs closes its tab on error/SIGTERM | N/A | - |
| I469 | S13 | PLATFORM_TOOLS | "No audio" mistaken for quota | Only the quota message marks an account bad | N/A | - |
| I470 | S13 | PLATFORM_TOOLS | pkill -f/pgrep -f pattern killed the shell containing the pattern | Kill by PID or pid file, not by pattern | N/A | - |
| I471 | S13 | PLATFORM_TOOLS | Said "wait until tomorrow" without checking accounts | Check every account holding characters for credits and open tab on right project | N/A | - |
| I472 | S13 | POSITION | 4th robed man walked in close to camera 1–2.75 s in group shot | Use 3–8 s of the clip | MISSING | - |
| I473 | S13 | POSITION | 4th robed man walked in from left edge 1.75–6 s (slow dolly, wide group) | Static camera plus "only these three men, slopes stay empty"; use first 1.5 s | MISSING | - |
| I474 | S13 | PROMPT_WORDING | "Torch" plus "warm light" made Flow draw fire torches or flames | Write "modern LED flashlight, cool white beam"; never use words torch or warm light for present-day scenes | COVERED | §8 |
| I475 | S13 | QA_PROCESS | Checking frames + Whisper alone missed A/V sync faults | Per line check: speaker on screen, action matches words, gap between speakers ≤0.3 s | COVERED | §17 |
| I476 | S13 | QA_PROCESS | Groq turbo model hit rate limit | Switch to whisper-large-v3 | N/A | - |
| I477 | S13 | SPEECH_LIPSYNC | Auditioned narrator only on short dialogue line | Audition narrator voice on a long narration line; pick voice viewer can listen to for minutes | MISSING | - |
| I478 | S13 | SPEECH_LIPSYNC | Character's voice changed from line to line (Gemini TTS drifts) | Record each character's lines as ONE continuous take with ONE fixed direction, then cut per line; never per-line takes with different directions | COVERED | §15 |
| I479 | S13 | SPEECH_LIPSYNC | Helper/adviser voice not mature | Helper/adviser voice must sound MATURE (deep, weighty, slower) | MISSING | - |
| I480 | S13 | SPEECH_LIPSYNC | Kareem's voice "very mild", not a father who lost his son | For desperate parent use direct raw fear (voice cracking, short breath, near sobbing, NOT calm NOT mild); audition several voices | MISSING | - |
| I481 | S13 | SPEECH_LIPSYNC | Narrator formal/pure Tamil, too old, too slow | Narrator = normal spoken Tamil, friend's age not elder, brisk conversational speed | COVERED | §15 |
| I482 | S13 | SPEECH_LIPSYNC | Newer AI Studio voices (Cruz/Neno/Knox/Finn style) robotic | Use K2 Algenib (classic set) which is natural | MISSING | - |
| I483 | S13 | SPEECH_LIPSYNC | No-mouth approach went too far: no lip-sync, no emotion on face | Emotional dialogue lines need visible speaking face with acting | COVERED | §10 |
| I484 | S13 | SPEECH_LIPSYNC | Omni last word clipped | Give speaker at least 1 s spare in LEN; one name call is enough | COVERED | §13 |
| I485 | S13 | SPEECH_LIPSYNC | Omni picked random voice without saved Flow characters | Attach saved Flow characters so voice stays same | MISSING | - |
| I486 | S13 | STORY_SCRIPT | Child lost on beach staged at water's edge implying drowning | Stage search in crowd and stalls on dry sand | MISSING | - |
| I487 | S13 | STORY_SCRIPT | Closing hadith line removed when owner cut line 19 | Every video ENDS with the spoken hadith line + reference in subtitles/description/pinned comment | COVERED | §3 |
| I488 | S13 | STORY_SCRIPT | Hidden-charity line said "I paid it all myself" | Hidden-charity line = "I helped" (modest) | MISSING | - |
| I489 | S13 | STORY_SCRIPT | Same comfort word appeared twice ("கவலைப்படாதே" in beats 5 and 7) | Keep comfort word on the line where it carries most weight | MISSING | - |
| I490 | S15 | ACTION_EXPRESSION | Apologising customer bowed to the rider | Apology = upright, head level, hand on chest; no bowing to a person | COVERED | §10 |
| I491 | S15 | ACTION_EXPRESSION | Listener shook his head while neighbour spoke | Listener stays still; write "does not nod/shake head/move lips" in every speaking clip prompt + avoid list | COVERED | §10 |
| I492 | S15 | ACTION_EXPRESSION | Looking up with wet hair made water fall indoors | Keep wet characters' eyes level indoors | COVERED | §8 |
| I493 | S15 | ACTION_EXPRESSION | "Neighbour steps into doorway, takes towel" ambiguous; rider seemed to take from house | Split into go-inside / come-out-and-hand clips and name WHO dries | PARTIAL | §8 |
| I494 | S15 | ACTION_EXPRESSION | Unwanted head shake / hand near head appeared | Add "no head shake / no hand near head" to retake prompts | PARTIAL | §10 |
| I495 | S15 | ACTION_EXPRESSION | Wet person looking up indoors made drops fall | Keep wet person not looking up indoors | COVERED | §8 |
| I496 | S15 | CAMERA | ~30 s of same static wide corridor angle, three men standing still | Vary angle with close-ups for each speaker | COVERED | §9 |
| I497 | S15 | CAMERA | Facing-camera climb looks like descending | Use low camera looking up for stairs; avoid facing-camera climb | MISSING | - |
| I498 | S15 | CAMERA | High camera on stairs reads as going down | Low camera looking up | MISSING | - |
| I499 | S15 | CAMERA | OTS shots had speakers 3–4 m apart; wides had small people far from camera | Every two-person prompt states "less than one metre apart" and framing (waist-up/knee-up); gate G23 | COVERED | §9 |
| I500 | S15 | CAMERA | Single wide angle lacked variety | Speaker push-in close-ups via zoompan (prescale x3, smoothstep) | MISSING | - |
| I501 | S15 | DOORS_LOCATION | Door opens toward camera, leaf hides doorway, neighbour appears from behind it | Door opens inward (away from camera) so doorway is visible | COVERED | §8 |
| I502 | S15 | DOORS_LOCATION | Door side/owner/state unclear | Every door = side + owner + state | COVERED | §8 |
| I503 | S15 | DOORS_LOCATION | Every door must open INTO the flat (customer's too); fixed only 6B, reused v5 V04 with outward door | Check a new rule on EVERY clip in the cut, reused ones included | COVERED | §2 |
| I504 | S15 | DOORS_LOCATION | Invite gesture opened customer's door; two doors, ownership not stated | Name doors by screen side and owner every time ("customer's door on the LEFT stays shut") | COVERED | §8 |
| I505 | S15 | DOORS_LOCATION | Lift sign at button height; he pressed sign and doors opened (contradiction) | Sign ON the doors, call panel separate, END frame with doors shut | MISSING | - |
| I506 | S15 | DOORS_LOCATION | Owner: door should open inside house not into corridor; reused V04 clip not checked against new rule | When a rule changes, re-check EVERY clip (new AND reused) with per-shot state table before build | COVERED | §2 |
| I507 | S15 | DOORS_LOCATION | Prompt never said where neighbour stays after giving towel | Every clip states the end position of every person | COVERED | §10 |
| I508 | S15 | DOORS_LOCATION | Veo draws a door leaf in an empty doorway when person walks in/out | Safest: show nobody entering/leaving a doorway; cut on a door sound | COVERED | §8 |
| I509 | S15 | DOORS_LOCATION | Veo drew a door leaf when someone walked through empty doorway | Avoid showing entries; cut on a door sound | COVERED | §8 |
| I510 | S15 | IDENTITY | Character scale not judged before chain | Always make character REF stand in front of door/lift to judge scale | COVERED | §5 |
| I511 | S15 | IDENTITY | Delivery boy too tall and finger look wrong | New REF short ~165 cm, round face, five natural short fingers, head below door top | COVERED | §7 |
| I512 | S15 | IDENTITY | Finger count/length not checked on REF | Check hands at zoom on every REF | MISSING | - |
| I513 | S15 | KEYFRAME_PROCESS | Keyframes start/end had different wall content (painted 6 appeared mid-clip) | Keyframes start/end must share the same wall content | COVERED | §8, §12 |
| I514 | S15 | KEYFRAME_PROCESS | Person reference image brings its OWN background into keyframe | Every frame using a person ref carries a LOCK sentence (location as master plate; refs only for face/body/clothes) | COVERED | §7 |
| I515 | S15 | KEYFRAME_PROCESS | Same upload file name made Flow re-use OLD image | Upload names must be unique per version; check first frame of every clip against its START | COVERED | §11 |
| I516 | S15 | KEYFRAME_PROCESS | START/END frames too close in position; slow wording made walking in place | Rider enters bottom-left and leaves top-right, or camera tilts up; check START-END distance before generating | COVERED | §10 |
| I517 | S15 | OWNER_COMMUNICATION | Owner said "no ok" after repeated retakes; kept patching clips | When owner says no ok, rebuild shot list from owner story line by line, ChatGPT-check, get OK first | MISSING | - |
| I518 | S15 | OWNER_COMMUNICATION | Owner said "not mentioning video on card, mentioning description"; I changed the video hadith card | When owner line can mean two things, ask before changing approved part; restate in one line first | MISSING | - |
| I519 | S15 | OWNER_COMMUNICATION | Rebuilt without asking owner what failed | Ask owner what failed before rebuilding | MISSING | - |
| I520 | S15 | PACE_EDIT | 2.6–3.3x speed-ups on walking/handing gave fast-forward look | No speed-up above ~1.3x on any human motion; cut instead | COVERED | §15 |
| I521 | S15 | PACE_EDIT | Silent clips sped 2.6–3.3x fast-forward | Silent clips max 1.3x, trimmed to action window | COVERED | §15 |
| I522 | S15 | PLATFORM_TOOLS | "arrow_forward" missing = not enough credits; "Audio generation failed" | Check credits; turn silent videos ON | N/A | - |
| I523 | S15 | PLATFORM_TOOLS | Clip download failed (ENOENT) after Flow generated it | Re-download with tools/flow_dl_nth.js (NTH=0), do not regenerate | N/A | - |
| I524 | S15 | PLATFORM_TOOLS | Computed "608 cr" figure; v5 takes never logged, accounts already empty | Read real balance in browser before run, log every take, spend only after keyframe gate passes | N/A | - |
| I525 | S15 | PLATFORM_TOOLS | Computed credit balance said 50 but Flow showed "Not enough credits" | Before batch, check real button state per account (info vs arrow_forward) | N/A | - |
| I526 | S15 | PLATFORM_TOOLS | Computed Flow balance is stale | Read real balance from avatar panel (cr2.cjs) | N/A | - |
| I527 | S15 | PLATFORM_TOOLS | flow_omni.js prints "chips []" because regex lists only old names; chip binding never checked | Fix regex to use CHARS | N/A | - |
| I528 | S15 | PLATFORM_TOOLS | Flow reused an old upload with the same file name | Use unique upload file names per version | N/A | - |
| I529 | S15 | PLATFORM_TOOLS | Idle ChatGPT tabs cause tool failures | Tab janitor closes idle ChatGPT tabs; tools needing ChatGPT use mode new | N/A | - |
| I530 | S15 | PLATFORM_TOOLS | Max 2 Flow chains per machine | Limit to 2 Flow chains per machine | N/A | - |
| I531 | S15 | PLATFORM_TOOLS | More than 2 chains on one machine triggered "unusual activity" | Max 2 chains, stop a flagged account | N/A | - |
| I532 | S15 | PLATFORM_TOOLS | Tab left on Characters page hides generate button | Check real button state per account before batch | N/A | - |
| I533 | S15 | PLATFORM_TOOLS | Used full-height poster as YT thumbnail + FB cover; channel grids crop top/bottom | Safe poster (_ig_safe) for YT/FB/IG covers, always set before Share (PREPOST C) | N/A | - |
| I534 | S15 | PLATFORM_TOOLS | "waiting for arrow_forward" = Not enough credits; computed balance wrong because gens not logged | Log every take; tools stop with clear message for overlays | N/A | - |
| I535 | S15 | PLATFORM_TOOLS | YT first Publish click left Short as private draft; pinned comment failed on private video; FB cover step failed twice | After Publish, open Studio edit page and confirm Visibility = Public; FB cover fixed in islam_post.cjs | N/A | - |
| I536 | S15 | POSITION | End positions unspecified | State END position for everyone | COVERED | §10 |
| I537 | S15 | POSITION | People far apart and far from camera in v7 keys | State distance (<1 m) and framing (waist-up/knee-up) in every keyframe prompt; gate G23 | COVERED | §9 |
| I538 | S15 | POSITION | Person look/screen side didn't match the chip | Each person = look + screen side matching the chip | MISSING | - |
| I539 | S15 | PROMPT_WORDING | "Avoid: lift doors opening" named the action; Veo has no negative prompt | Never name unwanted action; describe doors as fixed state (taped shut), short clip, cut before move | COVERED | §13 |
| I540 | S15 | PROMPT_WORDING | Each keyframe re-described "completely soaked + water drops", wetness grew per edit | Write one wet level once and copy word for word | COVERED | §7 |
| I541 | S15 | PROMPT_WORDING | Flow prompts written from memory, not the library; 7 picture errors | Every Flow prompt follows FLOW_PROMPT_LIBRARY.md; lint + chip check before any credit | COVERED | §14 |
| I542 | S15 | PROMPT_WORDING | Named unwanted action under Avoid; Flow has no negative field | Never name an unwanted ACTION, even under Avoid | COVERED | §13 |
| I543 | S15 | PROMPT_WORDING | Naming unwanted action in prompt or Avoid line made model draw it | Never name unwanted action; describe only wanted pose positively | COVERED | §13 |
| I544 | S15 | PROMPT_WORDING | Press-button shots show hand awkwardly | Press-button shots: hand mostly out of frame or side view | MISSING | - |
| I545 | S15 | PROMPT_WORDING | Prompt "holds" shows no action | Say wipes his face / drinks instead of holds | MISSING | - |
| I546 | S15 | PROMPT_WORDING | "Rain indoors" in Avoid primed rain indoors | Never write "rain" in an indoor prompt | COVERED | §8 |
| I547 | S15 | PROMPT_WORDING | Retake prompt did not state exact object flow | State exact object flow (customer TAKES parcel and carries it in; never hands back) | PARTIAL | §8 |
| I548 | S15 | PROMPT_WORDING | Two-person edit prompt did not name people by clothes/side | Two-person edit prompt: name people by clothes and side, add "do not swap the two men" | COVERED | §7 |
| I549 | S15 | PROMPT_WORDING | Viewer logic items not written as explicit negatives in prompts | Put physics, scale, object state, listener reaction, gestures as explicit negatives in each prompt | PARTIAL | §13 |
| I550 | S15 | PROMPT_WORDING | Wet/continuity line changed between prompts | Paste one wet/continuity line unchanged | COVERED | §7 |
| I551 | S15 | PROMPT_WORDING | Writing "one nod" when nod not wanted caused nod | Never write an action like "one nod" if not wanted | PARTIAL | §10 |
| I552 | S15 | PROPS | Helmet taken off and vanished | Every prop that leaves a body must stay visible; simplest = keep it on | COVERED | §8 |
| I553 | S15 | PROPS | Rider shirt not wet; "slightly damp" too weak | Write "soaked, clinging" | MISSING | - |
| I554 | S15 | QA_PROCESS | Autosend of unchecked clips wasted credits | Check frames BEFORE sending to owner | COVERED | §12 |
| I555 | S15 | QA_PROCESS | Clips not checked for story logic (who does what, cause→effect) before sending | Check every clip for story logic before sending | PARTIAL | §17 |
| I556 | S15 | QA_PROCESS | Pilot sent after only audio/cut checks, no viewer logic check on frames | Run viewer logic checklist on frames every 0.5 s before any pilot send | PARTIAL | §17 |
| I557 | S15 | SOUND_MUSIC | "Audio generation failed" 3x | Turn OFF Labs setting "Return silent videos" (tools/flow_silent_on.js) | N/A | - |
| I558 | S15 | SOUND_MUSIC | Sound never listened to before sending | Listen to/measure the mix before sending | COVERED | §17 |
| I559 | S15 | SPEECH_LIPSYNC | Silent "invite" beat needed a spoken line | Give silent invite beat a spoken line | MISSING | - |
| I560 | S15 | SPEECH_LIPSYNC | Speech clip ended early; Veo shut door and dropped last sentence | Speech must run until the last seconds of the clip | PARTIAL | §13 |
| I561 | S15 | SPEECH_LIPSYNC | "பரவாயில்லை" spoken by neighbour not rider; name "Imran" matched nothing | Speaker named by look AND screen side; character chip name = name in text; every visible person has a chip; others told "mouth closed" | COVERED | §13 |
| I562 | S16 | ACTION_EXPRESSION | After glass, only Karthik stands and scolds; Imran stays seated | Imran stays seated (stands only to leave in R13) | PARTIAL | §4 |
| I563 | S16 | ACTION_EXPRESSION | Arrival was very slow, no reaction | "door swings open fast, he rushes in one quick step, chest heaving, shock+worry" | PARTIAL | §10 |
| I564 | S16 | ACTION_EXPRESSION | B1a spill clip: Veo let Karthik's lips touch and drink before Imran pulls glass; first cut showed drinking | Frame-check every story-critical action at 5 fps before cutting; F3 = 0–0.9 freeze, B1a from 2.6 s | PARTIAL | §17 |
| I565 | S16 | ACTION_EXPRESSION | "does not blink, eyes stay open" drew wide staring eyes | Use "eyelids relaxed and slightly lowered, brows drawn up in the middle" + Avoid "wide eyes, staring, tear drops" | COVERED | §10 |
| I566 | S16 | ACTION_EXPRESSION | END pose with hand on door makes Veo open door by itself, then move hand to handle | END keyframe with both arms at sides; "his hands do not touch the door" | COVERED | §8 |
| I567 | S16 | ACTION_EXPRESSION | "eyes stay open" gives wide creepy staring eyes | Write "eyelids relaxed and slightly lowered, brows drawn up in the middle… He does not blink."; avoid "blinking, wide eyes" | COVERED | §10 |
| I568 | S16 | ACTION_EXPRESSION | Falling tear made long white streak to chin + glowing red eyes | For silent sorrow use HOLD tear + "faint redness at the rims" + Avoid "tear streaks, red glowing eyes, walking forward" | COVERED | §10 |
| I569 | S16 | ACTION_EXPRESSION | Glass handed to Karthik with his face not seen | Glass handed to Karthik with his face seen | MISSING | - |
| I570 | S16 | ACTION_EXPRESSION | "glassy / red-rimmed" gives glowing red eyes | Write "faint redness at the rims"; never "glassy", "red-rimmed" | COVERED | §10 |
| I571 | S16 | ACTION_EXPRESSION | Imran blinked too much, not natural | "does not blink, eyes open and steady, quiet sorrow; one small tear drop shines on lower eyelid and stays there; cheeks dry" | COVERED | §10 |
| I572 | S16 | ACTION_EXPRESSION | Imran expression too much; after opening door he moved hand to door | END keyframe with both arms at sides, prompt "hands do not touch the door", calm quiet worry | COVERED | §8 |
| I573 | S16 | ACTION_EXPRESSION | Imran must open door and enter; START was closed door keyframe | START = closed door keyframe made from END keyframe, END = him in doorway | COVERED | §8 |
| I574 | S16 | ACTION_EXPRESSION | Imran refused with a smile | Imran refuses WITHOUT a smile | PARTIAL | §10 |
| I575 | S16 | ACTION_EXPRESSION | Imran refuses off camera | Imran refuses on camera | PARTIAL | §9 |
| I576 | S16 | ACTION_EXPRESSION | Karthik stood up at wrong moment | Karthik only stands up at his sofa | PARTIAL | §4 |
| I577 | S16 | ACTION_EXPRESSION | Many quick blinks look unnatural | Write "He does not blink." and avoid "blinking" | COVERED | §10 |
| I578 | S16 | ACTION_EXPRESSION | Moving tear becomes long white tap-water streak down to chin | Write "eyes wet and glistening along the lower lids, cheeks dry"; never "tear slides/runs/rolls down" | COVERED | §10 |
| I579 | S16 | ACTION_EXPRESSION | "one small tear drop shines" drew cartoon white teardrop | Use "eyes wet and glistening along the lower lids, cheeks dry" wording | COVERED | §10 |
| I580 | S16 | ACTION_EXPRESSION | Owner: Imran crying again is too much (already cried at hospital door) | Write "quietly hurt and disappointed, dry eyes, no tears, brows slightly drawn"; avoid "tears, crying" | COVERED | §10 |
| I581 | S16 | ACTION_EXPRESSION | Owner: no hugging | No hugs or arm-round-shoulder; friendship shown by look, smile, nod, standing side by side | COVERED | §3 |
| I582 | S16 | ACTION_EXPRESSION | R12/R13 Imran standing then walks to door and out | R12/R13 Imran standing, then walks to door and out | PARTIAL | §4 |
| I583 | S16 | ACTION_EXPRESSION | Refusal frame showed Imran's hand under offered glass, reads as taking it | Refuser's hands stay on his own body (knees/palm at own chest), "clear empty gap of 30–40 cm, fingers never touch the glass", body leans back | COVERED | §8 |
| I584 | S16 | ACTION_EXPRESSION | "shock / brows up / mouth open" gives cartoon over-acting | Write "calm and quietly worried: brows slightly drawn together, lips closed, eyes wet and glistening"; avoid "wide eyes, open mouth" | COVERED | §10 |
| I585 | S16 | ACTION_EXPRESSION | "shock, brows up, mouth open" turned into cartoon wide eyes | Use "deep worry and heartbreak: brows pulled together and up in the middle, eyelids slightly lowered, lips pressed, jaw tight" + Avoid "wide eyes, open mouth" | COVERED | §10 |
| I586 | S16 | ACTION_EXPRESSION | T1c bike morphed at 1.4 s | Cut morph frames in the edit | PARTIAL | §17 |
| I587 | S16 | ACTION_EXPRESSION | "tear drop" gives cartoon white drop sitting on the eye | Same as wet-eyes wording; at most "the tear stays on the lower lid" (Omni only); never "teardrop" | COVERED | §10 |
| I588 | S16 | ACTION_EXPRESSION | Tears looked like "tap water" | Glassy red-rimmed eyes, wet lower lashes, at most ONE thin slow tear on ONE cheek, face otherwise dry | PARTIAL | §10 |
| I589 | S16 | ACTION_EXPRESSION | Unnecessary actions in shots | Avoid unnecessary actions; one purposeful action per shot | COVERED | §3 |
| I590 | S16 | ACTION_EXPRESSION | Veo opened mouth while tears came in crying close-up | Write "His lips stay pressed together and his mouth stays closed the whole time; his jaw does not move"; avoid "open mouth, parted lips, talking"; use 3–6 s | COVERED | §10 |
| I591 | S16 | ACTION_EXPRESSION | Veo push-in close-up without END frame opens mouth / runs tears | END = same keyframe cropped 1.3x on face (mouth closed) + "lips and jaw do not move at all" + avoid "lip movement"; 2 takes in parallel, pick by face crop at 2 fps | PARTIAL | §10 |
| I592 | S16 | ACTION_EXPRESSION | Veo put both hands over his face, later on his chest | Write "His hands rest on the blanket and stay still" + avoid "hands on face"; use only first ~4.5 s | COVERED | §10 |
| I593 | S16 | ACTION_EXPRESSION | Waking from coma gives flat face and flat voice | Write "eyelids flutter and open heavily; eyes move, confused; breathing turns fast; hoarse, cracking, frightened voice close to crying" | PARTIAL | §10 |
| I594 | S16 | ACTION_EXPRESSION | Waking from coma lacked big emotion | Eyelids flutter, confused eyes, fast breath, panic, wet eyes, cracking voice; split 2-sentence line into 2 Omni clips (START = last frame) | PARTIAL | §10 |
| I595 | S16 | ACTION_EXPRESSION | Waking patient did not turn head to person he speaks to | Speaker always looks at person he addresses; write head turn + direction in prompt | COVERED | §10 |
| I596 | S16 | CAMERA | Cinematic moving camera needed, not "old album" stills | Use cinematic moving camera | COVERED | §9 |
| I597 | S16 | CAMERA | Cropping wide T4 frame = 4x soft; Veo held close-up opens mouth after ~2 s, tears run, person walks in corridor | Make new chest-up keyframe from wide keyframe + both owner photos; Veo "steady push-in"; use only first ~2 s | COVERED | §9 |
| I598 | S16 | CAMERA | "medium close-up from the doorway" made Veo sweep door/pole across lens and leave pole in frame | Write "Static camera, locked-off medium close-up of the bed, clear view"; avoid "objects passing in front, door frame" | MISSING | - |
| I599 | S16 | CAMERA | Over-the-shoulder impossible between two people on same sofa | Use front two-shot where both are at same depth | COVERED | §9 |
| I600 | S16 | CAMERA | Running bike not parked; single-person shots in 2-person scene divide attraction | Both riders always seen (front 3/4 or side tracking); no single-person shots in 2-person scene | MISSING | - |
| I601 | S16 | DOORS_LOCATION | Already standing in an open door is "not natural" | START = closed door made from END keyframe (same room, same camera), END = him inside | COVERED | §8 |
| I602 | S16 | DOORS_LOCATION | Door handle height/side and chair moved picture by picture across singles | Make ONE base single, then every other single = edit of base: "Keep EVERYTHING else exactly… Change only: eyes/expression"; exits from reverse master of watcher with door hinge/swing wording; END "pixel for pixel… remove the man… do not move the door" | COVERED | §11 |
| I603 | S16 | DOORS_LOCATION | Door handle on wrong side (next to hinges) | Hinges on one edge, lever handle on FREE edge, handles on BOTH faces; write hinge side + handle side in every door keyframe prompt; check START and END match | COVERED | §8 |
| I604 | S16 | DOORS_LOCATION | Door handle placed next to the hinge (wrong) | Keyframes: "hinges on the RIGHT edge, lever handle on the LEFT (free) edge, handle on both faces"; clip: "hinged on the right… swings open to the right" | COVERED | §8 |
| I605 | S16 | DOORS_LOCATION | Each close-up re-invented the room: Imran on a sofa / in front of TV, Karthik far at the back | One front master + one reverse master per seat; each single made FROM its master; eyeline "just LEFT/RIGHT of the lens"; one LAYOUT image with all seated to check | COVERED | §5 |
| I606 | S16 | DOORS_LOCATION | Separate keyframes changed room, bed, light, door side and chair side; "hospital in a dark room" | Write LAYOUT file first with fixed positions by character's own left/right plus screen side; make 2 bright masters and build every keyframe from them | COVERED | §5 |
| I607 | S16 | IDENTITY | Character face drift between scenes (Karthik) | Lock refs per character + per location; keyframes for every shot | COVERED | §7 |
| I608 | S16 | IDENTITY | Imran face drifted because Flow character made from AI image, not his photo | Owner-face character created ONLY from assets/cast/owner_hero/owner_portrait.jpg (name ImranO) | COVERED | §3 |
| I609 | S16 | IDENTITY | Imran's face always changing across clips (Nano Banana edit chains + Veo/Omni drift) | Owner-face lock on every clip after generation: faceswap/swap_video.py → clips/g2r_fs/; build reads g2r_fs first | MISSING | - |
| I610 | S16 | IDENTITY | Imran's face changed because only REF_IMRAN_V4 was given | Always upload owner_portrait.jpg + owner_full_1.jpg with "the EXACT face and identity of the man" | COVERED | §3 |
| I611 | S16 | IDENTITY | inswapper_128 face lock closed/smeared Imran's mouth while speaking, plastic blurred skin, dead eyes | Face swap REJECTED; fix identity at SOURCE: ImranO character from his photo + keyframes from photos; ArcFace gate per frame | COVERED | §3 |
| I612 | S16 | IDENTITY | Low fade looks military; owner dislikes military hair cutting | Never fades/undercuts/shaved sides for owner face; use his own natural medium thick hair | COVERED | §3 |
| I613 | S16 | IDENTITY | New account/project gives new face + voice for same Flow character | Be aware; keep same account/project for continuity | COVERED | §7 |
| I614 | S16 | IDENTITY | New project gives "CHARACTER NOT FOUND"; re-made character changes face and voice | Keep approved account/project for that character; never re-make an approved take only to change background | COVERED | §7 |
| I615 | S16 | IDENTITY | Olive sleeve + US light bar did not look like Indian police | Brown Indian hand, sandy light-khaki TN police shirt, rolled sleeve, white whistle lanyard, white jeep with red-blue dome beacon, orange sodium streetlights | MISSING | - |
| I616 | S16 | IDENTITY | OTS 2-person shot with BOTH face refs; Flow put groom garland on owner face (roles swapped) | For OTS give ONLY facing actor's ref, describe back-of-head person by hair/clothes, say "only X wears garland" | COVERED | §7 |
| I617 | S16 | IDENTITY | Owner-face character drifts in new costume/location (wedding shots) | Keep endings in already-proven location and costume (terrace, olive shirt) | MISSING | - |
| I618 | S16 | IDENTITY | Owner rejected plain side-part + navy; chose side part + low fade + olive shirt | Use owner-chosen look | MISSING | - |
| I619 | S16 | KEYFRAME_PROCESS | B5/B7 "face NOT in frame"/"stain" prompts still showed mother's profile and brown dirt-like stain | For stains say "pale golden water-mark, NOT brown/red"; zoom every keyframe for roles, faces, stains before sheet | PARTIAL | §16 |
| I620 | S16 | KEYFRAME_PROCESS | Bare tile name picks OLD tile with same name in Flow project (dark room, wrong chair side) | Always pass refs as absolute file paths; never bare names | COVERED | §11 |
| I621 | S16 | KEYFRAME_PROCESS | END pose needed a movement the START could not explain | An END pose must not need a movement the START cannot explain | COVERED | §12 |
| I622 | S16 | KEYFRAME_PROCESS | .frames START/END pointed to files that did not exist | .frames START/END must point to existing files (flow_parallel makes clean copy; no _c needed) | COVERED | §11 |
| I623 | S16 | KEYFRAME_PROCESS | .frames START pointed to K_T1a_c.png never made; "TILE NOT FOUND", EXIT 5 | START = real keyframe file; ls every START/END before a run | COVERED | §11 |
| I624 | S16 | KEYFRAME_PROCESS | Keyframes generated in blind batch with wrong positions (seat that doesn't exist, wrong door/handle, OTS camera wrong way) | Check every generated image (look + positions + ArcFace) BEFORE generating next; never chain from unchecked image; shot from character's view needs master of that view first | COVERED | §12 |
| I625 | S16 | KEYFRAME_PROCESS | Keyframes were edit chains of earlier AI frames | Every keyframe with owner-face uploads owner_portrait.jpg + owner_full_1.jpg as first refs; never a previous AI frame as face source | COVERED | §3, §7 |
| I626 | S16 | KEYFRAME_PROCESS | Multiple living-room shots inconsistent | One 3-person master (K_ROOM3) → every shot = edit of it | COVERED | §5 |
| I627 | S16 | KEYFRAME_PROCESS | Owner prefers FIRST mother clip; do not regenerate approved character clip only for background | Do not regenerate an approved character clip only for background | COVERED | §7 |
| I628 | S16 | KEYFRAME_PROCESS | Owner rejected 15 of 19 G2 keyframes: bike parked, position changed, singles split attention, old album stills, hand inserts without faces | Dialogue scenes = two-shot/OTS with BOTH people; running vehicles in motion with tracking; same vehicle position; hand-offs with faces | COVERED | §9 |
| I629 | S16 | KEYFRAME_PROCESS | Reject guard blocks any image matching a rejected file by content, even a copy in keys/ | Never copy a rejected image back; make the shot fresh from the master + face refs | COVERED | §11 |
| I630 | S16 | LIGHT_LOOK | Hospital looked like old guest lodge; owner asks why always old type buildings | Every location prompt says MODERN/new/clean (modern private hospital details); retire old LOC_HOSPITAL | COVERED | §3 |
| I631 | S16 | LIGHT_LOOK | Old guest-lodge look appears when "modern" not said | Write "modern, new and clean…"; hospital one bed only, "no other bed in the room" | PARTIAL | §3 |
| I632 | S16 | LIGHT_LOOK | Omni clips T2, T2b, T3 carried Nano Banana sparkle bottom-right although START was cleaned | Check every clip corner; local fix delogo=x=566:y=1126:w=70:h=70 | PARTIAL | §11 |
| I633 | S16 | LIGHT_LOOK | Police/officials look US-style (olive sleeve, light bar) | Write "Tamil Nadu police: sandy light-khaki shirt, rolled sleeve, white whistle lanyard; white jeep with red-blue dome beacon; orange sodium streetlights" | MISSING | - |
| I634 | S16 | OWNER_COMMUNICATION | Owner wants review in groups, not one clip at a time | Review in GROUPS (one joined video per scene group to Telegram) | COVERED | §18 |
| I635 | S16 | PACE_EDIT | After ~6 s Veo moves head and changes details (plaster vanished) | Use the first 5 s of a held reaction | COVERED | §9, §13 |
| I636 | S16 | PACE_EDIT | Arrival too slow, no reaction | Write "pushed open quickly … steps in once"; avoid slow/gentle | COVERED | §10 |
| I637 | S16 | PACE_EDIT | Hold 1 s then zoom 1 s = "stuck, then zoom" | One continuous linear zoom over whole hold (1.0→1.3 in 2 s), upscale 4x lanczos before zoompan | COVERED | §9 |
| I638 | S16 | PACE_EDIT | Joined clips of different formats with concat -c copy; video froze, played slow, lost sound | Always join review clips with concat FILTER (re-encode, same size/fps/audio rate); check frames + per-segment volume | PARTIAL | §17 |
| I639 | S16 | PACE_EDIT | Opening 14 s too slow | Speed up opening 20% (1.2x) | COVERED | §15 |
| I640 | S16 | PACE_EDIT | Wake-up lines (T2+T2b) too slow | Speed up 20% | COVERED | §15 |
| I641 | S16 | PLATFORM_TOOLS | After creating Characters, Flow project showed Flow AGENT prompt; agent-off click did nothing; Omni submit failed | Setup clicks button in page when aria-pressed=true; check page shows "Turn on Flow Agent" before a batch | N/A | - |
| I642 | S16 | PLATFORM_TOOLS | Approved project low on credit cannot pay for full 720p Omni line | Shorten line clip to fit, or re-make character in full account with SAME ref file + SAME voice name; keep approved voice audio as fallback overlay | N/A | - |
| I643 | S16 | PLATFORM_TOOLS | ChatGPT Go plan cuts long answers | Ask for short reviews (<2500 chars), write long bible ourselves, read replies with tools/gpt_last.cjs | N/A | - |
| I644 | S16 | PLATFORM_TOOLS | ChatGPT in CDP Chrome 9336 was LOGGED OUT; gpt_text.cjs waited 300 s and failed | Run gpt_text.cjs check first; if "Log in" shown, ask owner to sign in, keep chatgpt.com tab open | N/A | - |
| I645 | S16 | PLATFORM_TOOLS | Closed LAST tab of Chrome 9336 (u/6 Flow); Chrome exited, next run failed ECONNREFUSED | Count tabs first; when one is left, open new tab BEFORE closing old one | N/A | - |
| I646 | S16 | PLATFORM_TOOLS | "Failed: unusual activity" refused same prompt twice (refunded) | Stop that account for the day, move the shot (re-make the character there); do not retry on flagged account | N/A | - |
| I647 | S16 | PLATFORM_TOOLS | Flow characters live in a PROJECT; setup_acct NEW=1 made new projects; "CHARACTER NOT FOUND" | Recreate characters with flow_character.js in new project (same voice) or skip NEW=1 | N/A | - |
| I648 | S16 | PLATFORM_TOOLS | flow_parallel.cjs split at const t0 but nf0 declared before it; every collect failed after credits spent | Fixed: part1 stores nf0 on page (p.__nf0), part2 reads it; recovered clip with flow_dl_first.js | N/A | - |
| I649 | S16 | PLATFORM_TOOLS | Flow tiles 85 px wide; flow_gen/dl_first pick tiles >100 px, opened CHARACTER tile menu, collect timeout | Real cause: grid shows 9:16 video tiles 85 px wide; flow_dl_first/dl_nth size filter lowered to 60×120 | N/A | - |
| I650 | S16 | PLATFORM_TOOLS | Nano Banana sparkle copied into Omni clip bottom-right (x≈600 y≈1160) | Check corner of every clip; apply delogo=x=566:y=1126:w=70:h=70 | N/A | - |
| I651 | S16 | PLATFORM_TOOLS | "NOT ENOUGH CREDITS" although flow_credits showed 20 | Run Omni only on accounts with ≥30 cr | N/A | - |
| I652 | S16 | PLATFORM_TOOLS | u/1 showed 20 cr in flow_credits but Flow said not enough for 15–18 cr Omni | Omni only on accounts with ≥30 cr | N/A | - |
| I653 | S16 | PLATFORM_TOOLS | u/3 "unusual activity" twice on T2; u/1 credits ran out before T2b (two 8 s Omni takes = 48 cr) | Stopped u/3; T2b moved to p2/4 with Karthik16 re-made; budget one Omni 8 s + 5 s line pair = 39 cr per account | N/A | - |
| I654 | S16 | POSITION | Hospital positions not maintained; door straight off bed but Karthik sees right; bed changed; dark rooms | HOSPITAL_LAYOUT.md + 2 bright masters + all keyframes rebuilt from them | COVERED | §5 |
| I655 | S16 | POSITION | Imran knocked glass away while standing; should be seated | Imran and Karthik SIT SIDE BY SIDE on sofa; Imran knocks glass away while seated | MISSING | - |
| I656 | S16 | POSITION | "Karthik is seeing right side… his mom is in the left side" meant HIS left | Fix by hflip | MISSING | - |
| I657 | S16 | POSITION | Karthik looked to his right while door is straight ahead of bed | In layout, write where each person looks for each shot ("STRAIGHT into the lens, at Imran in the door") | MISSING | - |
| I658 | S16 | POSITION | K_R8av8 passed check alone but Karthik sat OPPOSITE Imran instead of side by side | Every image checked side by side with location master + layout file + neighbouring approved shots (who sits where, beside/opposite, facing, background, props, seated/standing) | COVERED | §12 |
| I659 | S16 | POSITION | Living-room shots had different seating; Imran or Karthik missing | Same seating every shot: Vinod armchair frame left, Karthik sofa next to Vinod, Imran on Karthik's right; all three in frame | MISSING | - |
| I660 | S16 | POSITION | Nano Banana put pillion on wrong side or rider looked away from friend; wide two-shots gave 6–7% faces | Write camera side, bike direction ("points to the RIGHT of the frame"), who is on which frame side, and "turned his head to the LEFT side of the frame to look at his friend"; "medium close two-shot from waist up, faces large" | MISSING | - |
| I661 | S16 | POSITION | Owner's "left" means character's own left; screen side differs | Always give both: "his own left, the right side of the frame" | COVERED | §9 |
| I662 | S16 | POSITION | R12/R13 Imran seated instead of standing; R10 slap; wrong blocking | Blocking written per shot (who stands, who moves) | MISSING | - |
| I663 | S16 | POSITION | R5b/R5c two-shot had no Imran; he vanished inside house | New K_R5bv3 three-shot (Imran behind Karthik); whoever entered scene stays in frame until he leaves | COVERED | §9 |
| I664 | S16 | POSITION | Seat people who interact physically next to each other | Standing is for an emotional beat only | MISSING | - |
| I665 | S16 | POSITION | Speaking without looking at listener looks dead | Write head turn and side: "turns his head on the pillow towards his own left (the right side of the frame), to his mother" | COVERED | §10 |
| I666 | S16 | POSITION | START and END came out with same eyeline | Put side in START prompt in capitals ("head and eyes turned clearly to the LEFT side of the frame") and make END from START ("Change only this: …looks to the RIGHT") | MISSING | - |
| I667 | S16 | POSITION | Wrote "turn to the LEFT side of frame" but owner meant HIS left; man face-up seen from above has left on SCREEN-RIGHT | Write "towards his own left, the right side of the frame"; fixed by hflip (T2_fix, T2b_fix) | COVERED | §9 |
| I668 | S16 | PROMPT_WORDING | Unwritten movements let Veo invent actions | Every Flow prompt defines every movement of each person, props, background, camera, second by second; end with "Everything else in the frame stays still." | COVERED | §10 |
| I669 | S16 | PROPS | Glass came out touching the lips | Write "a clear hand's width (15 cm) in front of his mouth, NOT touching his lips, mouth closed"; END from START: "glass knocked out of his hand, flies away, drink splashing, hand empty" | MISSING | - |
| I670 | S16 | PROPS | R9 had more than one glass | R9 "only one glass" | MISSING | - |
| I671 | S16 | PROPS | Spilled glass landed wrong place | Spilled glass lands near Vinod | MISSING | - |
| I672 | S16 | QA_PROCESS | Bike morphed at 1.4 s (T1c) | Frame-sheet every clip at 2–4 fps; cut morph frames | COVERED | §17 |
| I673 | S16 | QA_PROCESS | Clips sent without checking against script (lag, gaps, extra words, wrong flow) | Deep QA gate is FINAL for every video: WhisperX script diff + word gaps, SyncNet lip offset, ArcFace ≥0.6, ffmpeg freeze/black, Gemini judge; failing clip never sent | COVERED | §17 |
| I674 | S16 | RELIGION_CONTENT | Owner said avoid ALL marriage related; only wedding hall removed, engagement plate and marriage line kept | Remove every marriage element (images AND lines) when told | MISSING | - |
| I675 | S16 | SOUND_MUSIC | Fallen bike engine sound alone not enough | Add audible indicator tick (Pixabay 297268) ≈ −16 LUFS section | MISSING | - |
| I676 | S16 | SOUND_MUSIC | Fallen-bike shot needed audible indicator tick | Add Pixabay 297268 tick (~-16 LUFS section) | MISSING | - |
| I677 | S16 | SOUND_MUSIC | Owner: NO police voice at all, it affects importance | Order = walkie sound (PTT squelch + static) → ambulance siren → bike sound → he wakes up | COVERED | §4 |
| I678 | S16 | SOUND_MUSIC | Pitch-shifted TTS is not "bold"; owner rejected it | Never fake a bold voice by pitch shifting; pick naturally deep voice or skip the line | COVERED | §15 |
| I679 | S16 | SOUND_MUSIC | Police walkie voice not bold and mature | Use deeper processing; pick naturally deep voice | MISSING | - |
| I680 | S16 | SOUND_MUSIC | Radio reply "copy, ambulance coming" not needed | Request for ambulance is enough; ambulance SIREN follows | COVERED | §4 |
| I681 | S16 | SOUND_MUSIC | Siren hit −5 LUFS and drowned everything | Measure LUFS per section: SFX ≈ −18, dialogue ≈ −16 to −17; limiter 0.89 | COVERED | §15 |
| I682 | S16 | SOUND_MUSIC | Siren hit -5 LUFS, sections unbalanced | Balance each section loudness | COVERED | §15 |
| I683 | S16 | SOUND_MUSIC | Slowed clip ambience / Omni "monitor beeps" sound like a bell, not medical beep | Keep slowed video, lay real Pixabay heart-monitor beep 153306 at normal speed (-12 dB); avoid atempo on beeps | MISSING | - |
| I684 | S16 | SOUND_MUSIC | Static alone sounds fake; young TTS voice "like a little boy"; pitch-shifting not bold | Use owner's walkie sound or PTT squelch + static; no police voice in teaser; avoid Fenrir voice and pitch shift | COVERED | §4 |
| I685 | S16 | SOUND_MUSIC | Walkie sounded like plain static, not real police walkie | PTT click/squelch (Pixabay 83500) before and after line + light static (6382) | MISSING | - |
| I686 | S16 | SPEECH_LIPSYNC | Constable voice Fenrir sounded like a little boy (~240 Hz) | Use mature deep voice (Iapetus/Gacrux/Alnilam ~150 Hz, style "about 45, deep heavy low-pitched") | MISSING | - |
| I687 | S16 | SPEECH_LIPSYNC | De-reverb AFTER voice conversion made cloned voice robotic | De-reverb SOURCE vocals first, then convert; ask Flow for close dry dialogue; never chain dereverb on converted voice | MISSING | - |
| I688 | S16 | SPEECH_LIPSYNC | Google Colab FREE tier disconnected Seed-VC fine-tune twice; voice cloning disallowed | Do not retry voice-clone training on free Colab; use paid GPU, ElevenLabs (owner OK), or keep Flow voice | N/A | - |
| I689 | S16 | SPEECH_LIPSYNC | Karthik turned to mother then turned back to lens before speaking | Write "Keeping his head turned to her, he says…" + "his head does not turn back" + END "head still turned" | COVERED | §10 |
| I690 | S16 | SPEECH_LIPSYNC | Omni split two-word line with 1.8 s gap inside the line | Measure loudness per 0.25 s; cut the gap in the build | MISSING | - |
| I691 | S16 | SPEECH_LIPSYNC | OpenVoice v2 tone conversion did NOT sound like owner; only shifts tone colour | Use stronger zero-shot converter (Seed-VC) and A/B against owner's own recording before sending | MISSING | - |
| I692 | S16 | SPEECH_LIPSYNC | Owner voice clone less clear than Flow voice | Clear dry voice beats owner-voice likeness; use clone only if as clear as Flow voice | MISSING | - |
| I693 | S16 | SPEECH_LIPSYNC | R10 Imran answer and glass slide not specified | R10 Imran answers "everything starts with one glass" then slides glass away | COVERED | §4 |
| I694 | S16 | SPEECH_LIPSYNC | R11 1400-years line mispronounced | No words Flow mispronounces (numbers like 1400 in Tamil) | COVERED | §4 |
| I695 | S16 | SPEECH_LIPSYNC | R11 "1400 years" mispronounced | R11 no "1400 years" | COVERED | §4 |
| I696 | S16 | SPEECH_LIPSYNC | R8b used singular instead of plural "you both" | R8b plural "you both" | MISSING | - |
| I697 | S16 | SPEECH_LIPSYNC | T2 Omni spoke only half the line with long pauses after "…" | No "…" in Omni lines + "says the whole line in one breath without pauses"; Whisper every lip clip | COVERED | §13 |
| I698 | S16 | SPEECH_LIPSYNC | Two-sentence emotional line in Omni has long pauses, second sentence missing | One sentence per clip; clip 2 START = last frame of clip 1; commas not "…"; "says the whole line in one breath" | COVERED | §13 |
| I699 | S16 | SPEECH_LIPSYNC | Walkie shot was static with no speech | Policeman reports accident + radio reply via TTS, never only static | COVERED | §4 |
| I700 | S16 | STORY_SCRIPT | Complicated clips with orbit, crowds, complex hand/object physics | One simple action per clip, static or slow camera, no orbit, no crowds | COVERED | §9 |
| I701 | S16 | STORY_SCRIPT | Crowd/party background people in frames | No crowd anywhere; max 2 in a frame, max 4 characters in whole film | COVERED | §3 |
| I702 | S16 | STORY_SCRIPT | Dialogue-only shots | aim 25–35 % dialogue, 35–45 % reactions/actions, 20–30 % inserts; every line has a listener reaction | MISSING | - |
| I703 | S16 | STORY_SCRIPT | Ending had long static hadith card section | Story must resolve before hadith card; short apology line, not a speech | COVERED | §3 |
| I704 | S16 | STORY_SCRIPT | Imran barely on screen; intervention must cost him the friendship | Keep hero on screen; intervention costs him the friendship | MISSING | - |
| I705 | S16 | STORY_SCRIPT | No starting emotion, no story content, just follows script, not cinematic | 0–3 s mother/son warmth, 3–10 s friendship, THEN the decision | COVERED | §5 |
| I706 | S16 | STORY_SCRIPT | Owner rejected S16v1: no starting emotion, no story content, not cinematic, one-by-one scenes | Attachment beat in 0–10 s, coverage per line, establishing shot per location, story resolves before hadith card | COVERED | §5 |
| I707 | S16 | STORY_SCRIPT | Owner said "no marriage related"; I only swapped wedding-hall shots, kept engagement plate and "கல்யாணம்" line | Apply owner removal to EVERY shot + line (grep script for topic); owner face = natural hair, never fade/undercut | PARTIAL | §3 |
| I708 | S16 | STORY_SCRIPT | Script built without scene-by-scene director review | Build script WITH ChatGPT scene by scene, present for owner OK before any generation | COVERED | §5 |
