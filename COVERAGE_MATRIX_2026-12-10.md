# Coverage matrix — every issue from every film → where the rule now lives (2026-12-10)

Inventory: `ISSUE_INVENTORY.md` (708 issues, EP001–S16). v1 = coverage by MASTER v1; FINAL = after Appendix A v2. COVERED = master §; APPENDIX = Appendix A rule; EP/SIT = episode-only or situation wording (kept in the episode file / FLOW_SITUATION_RULES / skill, reviewed by Claude one by one, not generalised); OUTDATED = §19 / A12; PUBLISHING = PREPOST_CHECKLIST + skill steps 12–14; N/A = tool/account bug (ERROR_LOG).

Totals FINAL: COVERED 320, APPENDIX 183, N/A 128, EP/SIT 54, OUTDATED 14, PUBLISHING 9. MISSING after the fix: 0.

| ID | Film | Category | Problem | v1 | FINAL | Where |
|---|---|---|---|---|---|---|
| I001 | E24 | KEYFRAME_PROCESS | START pointed to missing `_c` file → "TILE NOT FOUND" | N/A | N/A | ERROR_LOG |
| I002 | E27 | PLATFORM_TOOLS | Closing the last Chrome tab kills that Chrome | N/A | N/A | ERROR_LOG |
| I003 | EP001 | ACTION_EXPRESSION | FB1d tears close-up = tap-water stream again | COVERED | COVERED | §10 |
| I004 | EP001 | ACTION_EXPRESSION | FB3d: giver put hand to face/beard while speaking = unrelated action | PARTIAL | APPENDIX | A7.1 |
| I005 | EP001 | ACTION_EXPRESSION | Kareem looked like he was LAUGHING (open grin) on a sad/puzzled line | COVERED | COVERED | §10 |
| I006 | EP001 | ACTION_EXPRESSION | Listener does not react: Imran frozen while Faisal speaks (S6) | PARTIAL | APPENDIX | A1.7 |
| I007 | EP001 | ACTION_EXPRESSION | No emotion on faces, no lip-sync; characters only sit/stand/look/touch | COVERED | COVERED | §10 |
| I008 | EP001 | ACTION_EXPRESSION | Rain falls INSIDE the covered apartment corridor from start to end | PARTIAL | APPENDIX | A5.3 |
| I009 | EP001 | ACTION_EXPRESSION | S1: Imran odd finger motion, proportions too tall vs lift, lift looks like it works when pressed | PARTIAL | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I010 | EP001 | ACTION_EXPRESSION | Surprise lines played with wide-eyed exclamation | COVERED | COVERED | §10 |
| I011 | EP001 | ACTION_EXPRESSION | Talking while walking far away; no close-up coverage | PARTIAL | APPENDIX | A6.2 |
| I012 | EP001 | ACTION_EXPRESSION | "tears of thanks" + kneeling made Veo pour water from his hands like a tap | COVERED | COVERED | §10 |
| I013 | EP001 | ACTION_EXPRESSION | Veo tear looked 'like a tap', not crying from the eye | PARTIAL | APPENDIX | A14.11 |
| I014 | EP001 | ACTION_EXPRESSION | Veo turned seated dua into standing arms-overhead, not dua posture | PARTIAL | APPENDIX | A7.4 |
| I015 | EP001 | ACTION_EXPRESSION | Yusuf asking "நீயா?" had no emotion (surprise + concern missing) | COVERED | COVERED | §10 |
| I016 | EP001 | DOORS_LOCATION | Doors not opposite (geography wrong) | COVERED | COVERED | §8 |
| I017 | EP001 | DOORS_LOCATION | Faisal's door darker than the identical doors | COVERED | COVERED | §8 |
| I018 | EP001 | IDENTITY | Child hands/limbs scale wrong in hug/carry frames | PARTIAL | APPENDIX | A3.4 |
| I019 | EP001 | IDENTITY | Faisal's face drifted | COVERED | COVERED | §7,§12 |
| I020 | EP001 | IDENTITY | Yusuf shown as police/lifeguard instead of fire department | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I021 | EP001 | KEYFRAME_PROCESS | AI badge + sparkle left on frames | COVERED | COVERED | §11, §16 |
| I022 | EP001 | KEYFRAME_PROCESS | END frame generated separately from START (different background) made Omni/Veo cut to it mid-clip | COVERED | COVERED | §11 |
| I023 | EP001 | KEYFRAME_PROCESS | Keyframes not chained from previous; clothes, dog count, positions could differ | COVERED | COVERED | §11, §12 |
| I024 | EP001 | KEYFRAME_PROCESS | No END frames | COVERED | COVERED | §6, §12 |
| I025 | EP001 | KEYFRAME_PROCESS | No frame of Faisal coming out with the towel (one image per beat) | PARTIAL | APPENDIX | A2.7 |
| I026 | EP001 | KEYFRAME_PROCESS | Overwrote 9 vetted keyframes with OLD frames via `[ -f ] //` guard on raw/ | PARTIAL | APPENDIX | A2.5 |
| I027 | EP001 | KEYFRAME_PROCESS | Silent overwrite of vetted frames undetected | PARTIAL | APPENDIX | A2.5 |
| I028 | EP001 | KEYFRAME_PROCESS | Start frame of clip 2 was not the end of clip 1; positions jumped at join | COVERED | COVERED | §12 |
| I029 | EP001 | KEYFRAME_PROCESS | START = previous END rule not in library; gate row G9 let "clean cut same state" through | COVERED | COVERED | §12 |
| I030 | EP001 | KEYFRAME_PROCESS | V3e camera changed from V3s (END not an edit) | COVERED | COVERED | §11 |
| I031 | EP001 | KEYFRAME_PROCESS | Video credits spent before owner approved pace and shots | COVERED | COVERED | §5 |
| I032 | EP001 | KEYFRAME_PROCESS | Wide shot edits: asking "hand on shoulder / step closer" made Nano Banana zoom and move people | COVERED | COVERED | §11 |
| I033 | EP001 | LIGHT_LOOK | Apartment and people lacked royal look (old plain building) | MISSING | OUTDATED | A12 |
| I034 | EP001 | LIGHT_LOOK | Faces and grandfather blurred in v2 | PARTIAL | APPENDIX | A14.1 |
| I035 | EP001 | LIGHT_LOOK | Jamaat looked like an office, not a mosque setting | MISSING | APPENDIX | A5.2 |
| I036 | EP001 | LIGHT_LOOK | Keyframe 04s had a pale diagonal sky beam/streak despite NO warm beam spec | PARTIAL | APPENDIX | A5.3 |
| I037 | EP001 | LIGHT_LOOK | "Royal" interpreted as five-star hotel (chandeliers, gold, carved doors) | MISSING | APPENDIX | A5.2 |
| I038 | EP001 | OWNER_COMMUNICATION | Did not say whether a file was a sample/pilot or the full video | COVERED | COVERED | §18 |
| I039 | EP001 | OWNER_COMMUNICATION | Said "all 50 credits used" without checking; wrong status to owner | N/A | N/A | ERROR_LOG |
| I040 | EP001 | OWNER_COMMUNICATION | Sent keyframes/clips before owner OK on references | PARTIAL | APPENDIX | A14.10 |
| I041 | EP001 | OWNER_COMMUNICATION | Sent long prose blocks the owner found irritating | COVERED | COVERED | §5 |
| I042 | EP001 | PACE_EDIT | Held shots 5.3 s average (11 per minute) vs reference 2.9 s | COVERED | COVERED | §9 |
| I043 | EP001 | PACE_EDIT | Lag and silence between speakers not calculated from generated audio | PARTIAL | APPENDIX | A10.1 |
| I044 | EP001 | PACE_EDIT | Long lag between the two voices made viewers leave | COVERED | COVERED | §15 |
| I045 | EP001 | PLATFORM_TOOLS | Clip downloads lost (download.saveAs ENOENT) on CDP 9338 from second client | N/A | N/A | ERROR_LOG |
| I046 | EP001 | PLATFORM_TOOLS | Fixed-coordinate download, image mode left on, failed tile left in grid wasted runs | N/A | N/A | ERROR_LOG |
| I047 | EP001 | PLATFORM_TOOLS | Flow refused adult face/body in contact with child; runner only showed locator.click Timeout | N/A | N/A | ERROR_LOG |
| I048 | EP001 | PLATFORM_TOOLS | Flow refused Man B's frame as "prominent people" on upload and in clips | N/A | N/A | ERROR_LOG |
| I049 | EP001 | POSITION | After "ask with your good deeds" Kareem stands up in surprise | COVERED | COVERED | §10 |
| I050 | EP001 | POSITION | Body positions changed for a line (standing up/leaning in) | COVERED | COVERED | §10 |
| I051 | EP001 | POSITION | Characters popped in at frame 1 instead of entering | COVERED | COVERED | §10 |
| I052 | EP001 | POSITION | Screen direction not repeated; positions could drift between clips | COVERED | COVERED | §9 |
| I053 | EP001 | POSITION | Standing man's hand on seated man's shoulder drifted to the face in Nano Banana | MISSING | APPENDIX | A3.6 |
| I054 | EP001 | POSITION | Veo picked the wrong man for "only the man on the left raises his hands" | PARTIAL | APPENDIX | A3.8 |
| I055 | EP001 | POSITION | Veo stood Kareem up during the dua (shot 04) | MISSING | APPENDIX | A7.4 |
| I056 | EP001 | PROMPT_WORDING | Omni speaking prompts lacked silence/voice-cut instruction and visual speaker tag | PARTIAL | APPENDIX | A14.4 |
| I057 | EP001 | PROPS | B26: sea appears next to Kareem when he rises (continuity break); leaves phone on sand | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I058 | EP001 | PROPS | "Child hidden by his body" still showed boy's face over the shoulder | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I059 | EP001 | PROPS | Delivery boy in helmet and rain jacket but given a towel — mismatch | MISSING | APPENDIX | A4.1 |
| I060 | EP001 | PROPS | Hand holding a light/prop gestured during speech, read as "take this" | MISSING | APPENDIX | A4.2 |
| I061 | EP001 | PROPS | Omni without END frame ignored prop action (bottle never put down; held flashlight) | COVERED | COVERED | §8 |
| I062 | EP001 | PROPS | Water bottle put down and picked up again; too far from Kareem, never taken | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I063 | EP001 | QA_PROCESS | Checked 19-frame sheet by eye from memory, not rule by rule | COVERED | COVERED | §12 |
| I064 | EP001 | QA_PROCESS | Checked only frames + Whisper, never watched picture against voice | COVERED | COVERED | §17 |
| I065 | EP001 | QA_PROCESS | Shipped full film with v19 B09 clip owner had already said must be replaced | PARTIAL | APPENDIX | A2.4 |
| I066 | EP001 | QA_PROCESS | Whisper alone used as pass/fail for Tamil (≈49 % WER) | PARTIAL | APPENDIX | A8.3 |
| I067 | EP001 | QA_PROCESS | Whisper on whole mixed film garbles lines that are fine per clip | COVERED | COVERED | §17 |
| I068 | EP001 | RELIGION_CONTENT | Character voiced false harsh ruling "giving a dog anything is haram" | COVERED | COVERED | §3 |
| I069 | EP001 | RELIGION_CONTENT | Child moments (H27) showed father's and son's faces | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I070 | EP001 | RELIGION_CONTENT | Man's face visible in hadith flashback; khuff shown wrong; Veo turned him round (V03, V04) | PARTIAL | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I071 | EP001 | RELIGION_CONTENT | No human religious review before publishing | COVERED | COVERED | §3 |
| I072 | EP001 | RELIGION_CONTENT | P06 (Kareem's dua for his son) hit Flow minors filter on u/9 | N/A | N/A | ERROR_LOG |
| I073 | EP001 | RELIGION_CONTENT | Uploaded a Veo frame showing children; Flow policy block on minors | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I074 | EP001 | SOUND_MUSIC | Bed loop had 25 s of silence at end | COVERED | COVERED | §15 |
| I075 | EP001 | SOUND_MUSIC | Nasheed-only file loudness-normalized (−19.7 LUFS) = as loud as voices | PARTIAL | APPENDIX | A9.2 |
| I076 | EP001 | SOUND_MUSIC | Prompt said "night sea waves" but no sea in frame = sound with no picture | COVERED | COVERED | §13 |
| I077 | EP001 | SOUND_MUSIC | Same-artist choir beds at -27 dB read as one nasheed | MISSING | APPENDIX | A9.2 |
| I078 | EP001 | SOUND_MUSIC | Veo music in dialogue clips | COVERED | COVERED | §15 |
| I079 | EP001 | SPEECH_LIPSYNC | After editing a take, later boundaries were not re-derived | MISSING | APPENDIX | A8.2 |
| I080 | EP001 | SPEECH_LIPSYNC | B25: "Kareem" said twice; last word clipped by clip end | PARTIAL | APPENDIX | A8.2 |
| I081 | EP001 | SPEECH_LIPSYNC | Clip shorter than the line dropped or cut last words (B12b, B10 at 4 s) | PARTIAL | APPENDIX | A2.3 |
| I082 | EP001 | SPEECH_LIPSYNC | ffmpeg -ss unreliable on AI Studio WAVs; -to applies after atempo, clips line ends | MISSING | APPENDIX | A8.2 |
| I083 | EP001 | SPEECH_LIPSYNC | Gemini TTS long take repeated a short line; whole-take Whisper missed it | MISSING | APPENDIX | A8.2 |
| I084 | EP001 | SPEECH_LIPSYNC | Keyframe asked for "mouth slightly open as if speaking"; lip-sync swapped at the join | COVERED | COVERED | §11 |
| I085 | EP001 | SPEECH_LIPSYNC | Line 1a not heard: said "அயான்" and rest was missing | MISSING | APPENDIX | A8.2 |
| I086 | EP001 | SPEECH_LIPSYNC | Line starting with key word "வேணாம்" clipped; owner chose natural non-word lead "ம்ஹூம்" | PARTIAL | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I087 | EP001 | SPEECH_LIPSYNC | Lip-sync must be natural but language-independent | PARTIAL | OUTDATED | A12 |
| I088 | EP001 | SPEECH_LIPSYNC | Narrator was plain written Tamil; owner ordered normal spoken Tamil | COVERED | COVERED | §15 |
| I089 | EP001 | SPEECH_LIPSYNC | Pitch/formant-shifting one TTS voice to fake others sounds funny and robotic | COVERED | COVERED | §15 |
| I090 | EP001 | SPEECH_LIPSYNC | Speech longer than 6.5 s in an 8 s clip leaves no lead beat or tail | PARTIAL | APPENDIX | A2.3 |
| I091 | EP001 | SPEECH_LIPSYNC | Timestamps, "silence" and lead beats do not delay speech; first 0.1–0.3 s of first word lost | MISSING | APPENDIX | A8.1 |
| I092 | EP001 | SPEECH_LIPSYNC | Trusted "for the first second nobody speaks"; first syllable of "வேணாம்" cut | PARTIAL | APPENDIX | A8.1 |
| I093 | EP001 | SPEECH_LIPSYNC | Voice in video did not match the audition the owner approved | COVERED | COVERED | §15 |
| I094 | EP001 | SPEECH_LIPSYNC | Whisper garbled correct Omni Tamil lines (S3, S4 wrong words, first word cut) | PARTIAL | APPENDIX | A8.3 |
| I095 | EP001 | STORY_SCRIPT | Changed the owner's dialogue wording | COVERED | COVERED | §3 |
| I096 | EP001 | STORY_SCRIPT | Character said what he cannot know yet (Faisal "climbed six floors" before lift mentioned) | MISSING | APPENDIX | A1.3 |
| I097 | EP001 | STORY_SCRIPT | Flashbacks showed backs and a few stills, not the narration | PARTIAL | APPENDIX | A1.6 |
| I098 | EP001 | STORY_SCRIPT | Hadith line dropped when line 19 was cut; every video must end with it | COVERED | COVERED | §3 |
| I099 | EP001 | STORY_SCRIPT | No continuity bible; house/background confusion from beginning to end | MISSING | APPENDIX | A2.6 |
| I100 | EP001 | STORY_SCRIPT | Owner built an image film (stills + camera moves) instead of realistic animated video | COVERED | COVERED | §1 |
| I101 | EP001 | STORY_SCRIPT | Reunion lacked its emotional word after the hug | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I102 | EP001 | STORY_SCRIPT | "Tape across the lift door" illogical: Imran sees tape yet still presses | COVERED | COVERED | §10 |
| I103 | EP001 | STORY_SCRIPT | Took owner's idea line directly without improving it | PARTIAL | APPENDIX | A1.9 |
| I104 | EP002 | IDENTITY | Kabir looked ~12 (child look) | COVERED | COVERED | §3 |
| I105 | EP002 | IDENTITY | Kabir looked about 12 | COVERED | COVERED | §3 |
| I106 | EP002 | LIGHT_LOOK | Realistic faces "not good", faceless figures "no expression" | MISSING | OUTDATED | A12 |
| I107 | EP002 | PACE_EDIT | Lag: one short line per 8 s clip, 4–8 s per line, 2–3 s silences; 16 lines took 120 s | COVERED | COVERED | §9, §15 |
| I108 | EP002 | PLATFORM_TOOLS | An account's first upload shows the Rights dialog (u/3) | N/A | N/A | ERROR_LOG |
| I109 | EP002 | POSITION | Jumps between shots | COVERED | COVERED | §5,§8 |
| I110 | EP002 | POSITION | Keyframes made separately: Rafi jumped steps/right/centre, Abba appeared, Anas swapped sides, 5th man appeared | COVERED | COVERED | §5,§12 |
| I111 | EP002 | POSITION | Wide shot with walk (C14) invented a fifth person and extra spoken words | PARTIAL | APPENDIX | A3.7 |
| I112 | EP002 | QA_PROCESS | Whisper "PRESENT" pass treated as quality | PARTIAL | APPENDIX | A10.2 |
| I113 | EP002 | SOUND_MUSIC | Door thud was 1.3 s early | COVERED | COVERED | §15 |
| I114 | EP002 | SPEECH_LIPSYNC | Audible "hmm/ப்ச்/உச்சே" lead sound on every line | COVERED | COVERED | §15 |
| I115 | EP002 | SPEECH_LIPSYNC | Child TTS voices all rejected | MISSING | OUTDATED | §19 |
| I116 | EP002 | SPEECH_LIPSYNC | Lead "hmm" audible at start and end of lines | COVERED | COVERED | §15 |
| I117 | EP002 | SPEECH_LIPSYNC | Lines don't answer each other on screen; listener reaction missing | PARTIAL | APPENDIX | A1.7 |
| I118 | EP002 | SPEECH_LIPSYNC | Veo cut first word at frame 0 | COVERED | COVERED | §13 |
| I119 | EP002 | SPEECH_LIPSYNC | "ப்ச்… / ம்…" lead fixed onset for Rafi and V.O. but not Abba C08 | MISSING | APPENDIX | A8.1 |
| I120 | EP002 | STORY_SCRIPT | Father lecture in middle + 30 s V.O. flashback = talk, not drama | COVERED | COVERED | §3 |
| I121 | EP002 | STORY_SCRIPT | Opened on nature text card, hook rated 4/10 | PARTIAL | APPENDIX | A1.1 |
| I122 | EP002 | STORY_SCRIPT | Rain/three-lands concept not interesting; owner asked concept change | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I123 | EP002 | STORY_SCRIPT | Ustadh lectured in v1, rejected | COVERED | COVERED | §3 |
| I124 | EP003 | ACTION_EXPRESSION | Characters jumped from lobby to inside lift without being seen walking in | COVERED | COVERED | §10 |
| I125 | EP003 | ACTION_EXPRESSION | Jolt in one Veo clip made walls slide in, Arshad blurred, debris on floor | COVERED | COVERED | §13 |
| I126 | EP003 | ACTION_EXPRESSION | "Jolt" prompts made debris fly | PARTIAL | APPENDIX | A4.5 |
| I127 | EP003 | ACTION_EXPRESSION | Lift door opened/closing behind them; breakdown unclear | PARTIAL | APPENDIX | A5.4 |
| I128 | EP003 | ACTION_EXPRESSION | Non-speaker had hand near face, Veo put line in that person's mouth | COVERED | COVERED | §10 |
| I129 | EP003 | CAMERA | 45° "open book" corner view made lift cabin read as a triangle | MISSING | APPENDIX | A5.4 |
| I130 | EP003 | CAMERA | Inside-cabin wide shots: Veo slid the camera-side door panel in from frame edge | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I131 | EP003 | DOORS_LOCATION | 8 s clip with only 3 s of action; doors reopened after 4.6 s despite "remain shut" | MISSING | APPENDIX | A2.1 |
| I132 | EP003 | DOORS_LOCATION | Background shapes read as extra doors or exits | MISSING | APPENDIX | A5.1 |
| I133 | EP003 | IDENTITY | Different watchman (blue uniform, moustache) appeared when doors opened; person hidden in START re-invented | MISSING | APPENDIX | A3.1 |
| I134 | EP003 | IDENTITY | Face/age descriptors (beard, glasses, moustache, "18-year-old") caused "prominent people" block 3 times | MISSING | APPENDIX | A3.3 |
| I135 | EP003 | KEYFRAME_PROCESS | Chained shots edited from an older plate instead of the previous frame | COVERED | COVERED | §11 |
| I136 | EP003 | KEYFRAME_PROCESS | Credit waste from generating before plan approved | COVERED | COVERED | §5 |
| I137 | EP003 | KEYFRAME_PROCESS | Nano Banana sparkle watermark stuck on screen through the whole clip (P3/P36) | COVERED | COVERED | §11 |
| I138 | EP003 | KEYFRAME_PROCESS | No feasibility check; subject could not reach end-frame position in 8 s without teleporting | PARTIAL | APPENDIX | A2.2 |
| I139 | EP003 | KEYFRAME_PROCESS | No image check before credits; room geometry, door size, props differed between pair | COVERED | COVERED | §12 |
| I140 | EP003 | KEYFRAME_PROCESS | Owner disliked previous video clips | PARTIAL | APPENDIX | A2.4 |
| I141 | EP003 | KEYFRAME_PROCESS | START and END frames generated separately; lobby/lift geometry differed; Veo morphed, 4–5 men appeared | COVERED | COVERED | §11 |
| I142 | EP003 | KEYFRAME_PROCESS | Start frame only, end state free; Veo chose its own ending (faced camera, phone gone) | COVERED | COVERED | §13 |
| I143 | EP003 | LIGHT_LOOK | Ceiling light turned back ON | PARTIAL | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I144 | EP003 | LIGHT_LOOK | Veo switched dark ceiling light back ON | PARTIAL | APPENDIX | same as I143 |
| I145 | EP003 | OWNER_COMMUNICATION | Owner wants script readable as screenplay first | PARTIAL | APPENDIX | A14.10 |
| I146 | EP003 | PACE_EDIT | Film 160 s vs ~90 s target; flashback mostly stills under narration; Veo voices differ shot to shot | PARTIAL | APPENDIX | A2.8 |
| I147 | EP003 | PACE_EDIT | Start and end frames only one step apart left 8 s idle; Veo invented motion, walked toward camera, duplicate S | COVERED | COVERED | §9, §10 |
| I148 | EP003 | PLATFORM_TOOLS | All 3 gens failed "Start button not found"; Flow tab left in image mode | N/A | N/A | ERROR_LOG |
| I149 | EP003 | PLATFORM_TOOLS | download.saveAs ENOENT: clip made but file lost; several CDP clients on one Chrome | N/A | N/A | ERROR_LOG |
| I150 | EP003 | PLATFORM_TOOLS | Flow had 4 tiles with same name; Veo picked wrong start frame | N/A | N/A | ERROR_LOG |
| I151 | EP003 | PLATFORM_TOOLS | Nano Banana "You've reached your usage limit" during keyframes | N/A | N/A | ERROR_LOG |
| I152 | EP003 | PLATFORM_TOOLS | Only account holding E3K tiles can animate without upload | N/A | N/A | ERROR_LOG |
| I153 | EP003 | PLATFORM_TOOLS | Repeated attempts on a failing account wasted time | N/A | N/A | ERROR_LOG |
| I154 | EP003 | POSITION | Gold vs silver lift inconsistency | COVERED | COVERED | §5,§8 |
| I155 | EP003 | POSITION | Group walk into lift: doors closed early, bag taken off, one man walked away | MISSING | APPENDIX | A3.10 |
| I156 | EP003 | POSITION | Inside lift all three faced the camera | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I157 | EP003 | POSITION | Lobby keys 1–3 character position not good; old ref forced watchman beside lift door | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I158 | EP003 | POSITION | Wide reveal of small group added a 4th man (blue shirt); watchman turned to camera | MISSING | APPENDIX | A3.10 |
| I159 | EP003 | PROMPT_WORDING | 450–560-word prompts re-described people, room and light already in the start frame | COVERED | COVERED | §13 |
| I160 | EP003 | PROMPT_WORDING | Dozens of "no X / never X" lines planted the idea; Veo did the forbidden thing | COVERED | COVERED | §13 |
| I161 | EP003 | PROMPT_WORDING | Long prompts caused drift, invented floor lamp and "prominent people" policy blocks | COVERED | COVERED | §13 |
| I162 | EP003 | PROPS | Arshad's bag in frame in V06 | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I163 | EP003 | PROPS | Critical prop not checked in middle frames; props changed between frames | COVERED | COVERED | §8,§12 |
| I164 | EP003 | PROPS | Debris appeared | MISSING | APPENDIX | A4.5 |
| I165 | EP003 | PROPS | Second bag with brand-like logo floated in from right edge (P9r) | MISSING | APPENDIX | A2.1 |
| I166 | EP003 | PROPS | "Torch" read as flaming torch with smoke (A8, P36) | COVERED | COVERED | §8 |
| I167 | EP003 | QA_PROCESS | ChatGPT reviewed prompt text only and every review added words; prompts got longer and weaker | PARTIAL | APPENDIX | A10.3 |
| I168 | EP003 | SOUND_MUSIC | "Audio generation failed" on silent clips (E6b, 35Cw, A7) | MISSING | APPENDIX | A9.4 |
| I169 | EP003 | SOUND_MUSIC | Flow "Audio generation failed" twice on "Nobody speaks" + footsteps audio line | MISSING | APPENDIX | A9.4 |
| I170 | EP003 | SPEECH_LIPSYNC | Flashback narration at "slow pace with pauses" ran 98 s instead of planned 60 s | PARTIAL | APPENDIX | A2.3 |
| I171 | EP003 | SPEECH_LIPSYNC | Speaking while holding a phone read as a call; Sameer raised phone to ear | MISSING | APPENDIX | A4.2 |
| I172 | EP003 | SPEECH_LIPSYNC | Start frame with non-speaker's hand near face made Veo put line in his mouth | COVERED | COVERED | §10 |
| I173 | EP003 | SPEECH_LIPSYNC | Tamil speech longer than about 5 s is dropped by Veo | PARTIAL | APPENDIX | A2.3 |
| I174 | EP003 | STORY_SCRIPT | 3–4 beats in one 8 s clip (ring, speak, tap, walk) gave muddled or incomplete clips | COVERED | COVERED | §9 |
| I175 | EP003 | STORY_SCRIPT | Dialogue order and lines not as owner specified | COVERED | COVERED | §2 |
| I176 | EP003 | STORY_SCRIPT | Flashback story 2 showed lift listeners 9 s; caller screen blank; film too slow | PARTIAL | APPENDIX | A1.6 |
| I177 | EP003 | STORY_SCRIPT | Owner rejected a watchman reply line | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I178 | EP003 | STORY_SCRIPT | Sameer's "எப்படி? சொல்லு!" rejected as not professional | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I179 | EP003 | STORY_SCRIPT | Unexplained side action (Irfan + old man had no reason) | COVERED | COVERED | §3 |
| I180 | EP003 | STORY_SCRIPT | Watchman said "the lift is not working" instead of "the lift has some issue, take the stairs" | COVERED | COVERED | §2 |
| I181 | GENERAL | ACTION_EXPRESSION | Drops falling indoors; wet man looked up | COVERED | COVERED | §8 |
| I182 | GENERAL | ACTION_EXPRESSION | Veo animated states like jolt or flicker | COVERED | COVERED | §13 |
| I183 | GENERAL | ACTION_EXPRESSION | Walking in place on stairs; START and END frames almost same place | COVERED | COVERED | §10 |
| I184 | GENERAL | CAMERA | Rider small and far in single-person frames; "same camera as" far master beat distance | COVERED | COVERED | §9 |
| I185 | GENERAL | DOORS_LOCATION | Door leaf opening toward camera, person hidden behind it | COVERED | COVERED | §8 |
| I186 | GENERAL | DOORS_LOCATION | Lift doors opened in V02; new keyframe showed doors but clip prompt did not mention them | MISSING | APPENDIX | A2.6 |
| I187 | GENERAL | DOORS_LOCATION | Neighbour's door removed from corridor although he lives OPPOSITE | COVERED | COVERED | §8 |
| I188 | GENERAL | DOORS_LOCATION | Person came out from BEHIND door leaf instead of through doorway | COVERED | COVERED | §8 |
| I189 | GENERAL | DOORS_LOCATION | Veo drew a door leaf in empty doorway when someone walked through | COVERED | COVERED | §8 |
| I190 | GENERAL | IDENTITY | Flow blocks ANY image of minors, even made by us | COVERED | COVERED | §3 |
| I191 | GENERAL | IDENTITY | Rider's face changed into older man in long edit chain; rider became barefoot | COVERED | COVERED | §7 |
| I192 | GENERAL | KEYFRAME_PROCESS | AI badge removal by painting left seams | COVERED | COVERED | §11 |
| I193 | GENERAL | KEYFRAME_PROCESS | Batched untested shot type | COVERED | COVERED | §5 |
| I194 | GENERAL | KEYFRAME_PROCESS | ChatGPT drew 8 spikes instead of 7 | PARTIAL | APPENDIX | A2.7 |
| I195 | GENERAL | KEYFRAME_PROCESS | Clip started from OLD image; account had upload with same file name | COVERED | COVERED | §11 |
| I196 | GENERAL | KEYFRAME_PROCESS | Flow credits spent before voices/timing/continuity settled | COVERED | COVERED | §5 |
| I197 | GENERAL | KEYFRAME_PROCESS | Image could read as anatomical | COVERED | COVERED | §16 |
| I198 | GENERAL | KEYFRAME_PROCESS | Image sheets sent without gate check | COVERED | COVERED | §12 |
| I199 | GENERAL | KEYFRAME_PROCESS | Keyframes had open mouths, extra people, wrong sleeves, AI badge | COVERED | COVERED | §11, §16 |
| I200 | GENERAL | KEYFRAME_PROCESS | Keyframe sheet left out whole scenes: no rain shot, no stairs, lift as bare wall panel | PARTIAL | APPENDIX | A2.5 |
| I201 | GENERAL | KEYFRAME_PROCESS | Never upload child frames; one speaker per clip; closed-mouth keyframes | COVERED | COVERED | §12, §13 |
| I202 | GENERAL | KEYFRAME_PROCESS | People far apart, small, far from camera; prompts never stated distance or framing | COVERED | COVERED | §9 |
| I203 | GENERAL | KEYFRAME_PROCESS | Person reference brought its own background (old window and door returned) | COVERED | COVERED | §7 |
| I204 | GENERAL | KEYFRAME_PROCESS | Prompts typed by hand caused continuity errors | PARTIAL | APPENDIX | A2.6 |
| I205 | GENERAL | KEYFRAME_PROCESS | Put motion details in Veo prompt instead of images | COVERED | COVERED | §11, §13 |
| I206 | GENERAL | KEYFRAME_PROCESS | Rejected images could be reused in Flow | COVERED | COVERED | §11 |
| I207 | GENERAL | KEYFRAME_PROCESS | Reused background or signature prop from another video | PARTIAL | APPENDIX | A1.8 |
| I208 | GENERAL | KEYFRAME_PROCESS | Separate START and END frames caused morphs and extra people | COVERED | COVERED | §11 |
| I209 | GENERAL | KEYFRAME_PROCESS | Video made before owner saw the keyframes | COVERED | COVERED | §5 |
| I210 | GENERAL | LIGHT_LOOK | Childish, cartoon, mascot or game look | PARTIAL | APPENDIX | A14.1 |
| I211 | GENERAL | LIGHT_LOOK | No end card per platform | PARTIAL | PUBLISHING | PREPOST_CHECKLIST + skill 12–14 |
| I212 | GENERAL | LIGHT_LOOK | Poster used inside video | PARTIAL | PUBLISHING | PREPOST_CHECKLIST + skill 12–14 |
| I213 | GENERAL | LIGHT_LOOK | Window in indoor scene, which Veo turns into "rain inside" | COVERED | COVERED | §8 |
| I214 | GENERAL | OWNER_COMMUNICATION | Didn't explain in plain words when asked | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I215 | GENERAL | OWNER_COMMUNICATION | Didn't wait when owner said "ask before" | MISSING | APPENDIX | A11.1 |
| I216 | GENERAL | OWNER_COMMUNICATION | No progress line during long work | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I217 | GENERAL | OWNER_COMMUNICATION | Owner "continue from v6" meant v6 IMAGES + new order + v6 voices; I kept old film and replaced voices | MISSING | APPENDIX | A11.1 |
| I218 | GENERAL | OWNER_COMMUNICATION | Owner notes not recorded same day | COVERED | COVERED | §2 |
| I219 | GENERAL | OWNER_COMMUNICATION | Posted on social media without owner OK | COVERED | COVERED | §18 |
| I220 | GENERAL | OWNER_COMMUNICATION | Promised a time, then did not watch progress | MISSING | APPENDIX | A11.4 |
| I221 | GENERAL | OWNER_COMMUNICATION | Publishing without approval | COVERED | COVERED | §18 |
| I222 | GENERAL | OWNER_COMMUNICATION | Re-asked what was decided | MISSING | APPENDIX | A11.4 |
| I223 | GENERAL | OWNER_COMMUNICATION | Reply not in English or missing Reminders list | MISSING | OUTDATED | §19 |
| I224 | GENERAL | OWNER_COMMUNICATION | Said "done/PASS" on a partial check | MISSING | APPENDIX | A11.2 |
| I225 | GENERAL | OWNER_COMMUNICATION | Samples/placeholders ("coming") sent instead of complete films | PARTIAL | APPENDIX | A14.10 |
| I226 | GENERAL | OWNER_COMMUNICATION | Skipped ChatGPT + Gemini analysis the owner asked for (Chrome down) | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I227 | GENERAL | OWNER_COMMUNICATION | Treated vague positive as approval of everything | MISSING | APPENDIX | A11.2 |
| I228 | GENERAL | PACE_EDIT | Content too slow: slow-mo and silences | COVERED | COVERED | §9, §15 |
| I229 | GENERAL | PACE_EDIT | Sped opening (rain 2x, stairs 2.5x) to hit 55 s target; owner: "too much speed while starting" | COVERED | COVERED | §15 |
| I230 | GENERAL | PLATFORM_TOOLS | Balance computed before refunds arrived was wrong | N/A | N/A | ERROR_LOG |
| I231 | GENERAL | PLATFORM_TOOLS | Bash `${4:+END=...}` in front of a command is not an assignment (rc=127) | N/A | N/A | ERROR_LOG |
| I232 | GENERAL | PLATFORM_TOOLS | Big uploads failed | N/A | N/A | ERROR_LOG |
| I233 | GENERAL | PLATFORM_TOOLS | Browser focused or raised | N/A | N/A | ERROR_LOG |
| I234 | GENERAL | PLATFORM_TOOLS | Browser work stole focus from owner | N/A | N/A | ERROR_LOG |
| I235 | GENERAL | PLATFORM_TOOLS | CDP 9336 "Browser context management is not supported" = Default profile has no open tab | N/A | N/A | ERROR_LOG |
| I236 | GENERAL | PLATFORM_TOOLS | CDP 9336 "Browser context management is not supported" = no open Default tab | N/A | N/A | ERROR_LOG |
| I237 | GENERAL | PLATFORM_TOOLS | Character not found; characters belong to a project; NEW=1 makes new project | N/A | N/A | ERROR_LOG |
| I238 | GENERAL | PLATFORM_TOOLS | ChatGPT key with a new face refused as "prominent people" again | N/A | N/A | ERROR_LOG |
| I239 | GENERAL | PLATFORM_TOOLS | ChatGPT tab left on chatgpt.com/ after failed attach made later connectOverCDP time out | N/A | N/A | ERROR_LOG |
| I240 | GENERAL | PLATFORM_TOOLS | Chrome 9338 quit when flow_close_others.cjs closed its only tab; chain died ECONNREFUSED | N/A | N/A | ERROR_LOG |
| I241 | GENERAL | PLATFORM_TOOLS | Closed tab a running chain needed; 30 min lost unnoticed | N/A | N/A | ERROR_LOG |
| I242 | GENERAL | PLATFORM_TOOLS | Credit balance checked by browser | N/A | N/A | ERROR_LOG |
| I243 | GENERAL | PLATFORM_TOOLS | Credits expired unused | N/A | N/A | ERROR_LOG |
| I244 | GENERAL | PLATFORM_TOOLS | Credits wasted, balance wrong; balance computed, takes not logged | N/A | N/A | ERROR_LOG |
| I245 | GENERAL | PLATFORM_TOOLS | Credit waste from batch runs without testing | N/A | N/A | ERROR_LOG |
| I246 | GENERAL | PLATFORM_TOOLS | Download ENOENT; 2nd CDP client connected during download | N/A | N/A | ERROR_LOG |
| I247 | GENERAL | PLATFORM_TOOLS | download.saveAs ENOENT = two runners alive | N/A | N/A | ERROR_LOG |
| I248 | GENERAL | PLATFORM_TOOLS | Flow credit balance tool said 50 cr on u/4 and u/5, Flow showed "info" not enough; R5/R5c FAIL EXIT 8 | N/A | N/A | ERROR_LOG |
| I249 | GENERAL | PLATFORM_TOOLS | flow_credits.cjs balance stale (accounts showed credits but had 0) | N/A | N/A | ERROR_LOG |
| I250 | GENERAL | PLATFORM_TOOLS | Flow free accounts may be blocked from video 2–5 PM UTC | N/A | N/A | ERROR_LOG |
| I251 | GENERAL | PLATFORM_TOOLS | Flow marked accounts "unusual activity" after many image jobs + 5 character creations on same Chrome | N/A | N/A | ERROR_LOG |
| I252 | GENERAL | PLATFORM_TOOLS | flow_parallel_images tile registry keyed only by account number; 9336 u/4 and 9338 p2/4 shared key "4"; "REF N | N/A | N/A | ERROR_LOG |
| I253 | GENERAL | PLATFORM_TOOLS | flow_reject_guard.cjs joined absolute paths onto ROOT, reported "missing" | N/A | N/A | ERROR_LOG |
| I254 | GENERAL | PLATFORM_TOOLS | Flow tabs left open | N/A | N/A | ERROR_LOG |
| I255 | GENERAL | PLATFORM_TOOLS | FLOW_U=N is p2/N in flow_credits on CDP 9338; computed balance wrong by up to 40 cr | N/A | N/A | ERROR_LOG |
| I256 | GENERAL | PLATFORM_TOOLS | Flow "What's new" changelog dialog blocks every click on fresh accounts | N/A | N/A | ERROR_LOG |
| I257 | GENERAL | PLATFORM_TOOLS | Fresh Flow tabs show "What's new" modal with Get started disabled; timers stall in background | N/A | N/A | ERROR_LOG |
| I258 | GENERAL | PLATFORM_TOOLS | Freshly created background tab generated image but Download menu never opened | N/A | N/A | ERROR_LOG |
| I259 | GENERAL | PLATFORM_TOOLS | Generate failed after 30 s wait; "Not enough credits" shows info icon, no arrow | N/A | N/A | ERROR_LOG |
| I260 | GENERAL | PLATFORM_TOOLS | Google account panel left open on Flow tab gives submit locator.click Timeout | N/A | N/A | ERROR_LOG |
| I261 | GENERAL | PLATFORM_TOOLS | Image chain sent to tab on Flow HOME page (no project), '+' button missing | N/A | N/A | ERROR_LOG |
| I262 | GENERAL | PLATFORM_TOOLS | Job's first ref was not the previous END in the chain | N/A | N/A | ERROR_LOG |
| I263 | GENERAL | PLATFORM_TOOLS | Killed owner's tabs | N/A | N/A | ERROR_LOG |
| I264 | GENERAL | PLATFORM_TOOLS | Killed own shell 3rd time with pgrep -f pattern in own command; Monitor until-loop never ends | N/A | N/A | ERROR_LOG |
| I265 | GENERAL | PLATFORM_TOOLS | Killed own shell; pkill -f pattern matched own command | N/A | N/A | ERROR_LOG |
| I266 | GENERAL | PLATFORM_TOOLS | locator.click Timeout on every item = Google account popup open over Flow page | N/A | N/A | ERROR_LOG |
| I267 | GENERAL | PLATFORM_TOOLS | Music claims on nasheed beds | N/A | N/A | ERROR_LOG |
| I268 | GENERAL | PLATFORM_TOOLS | Old button:has-text("add").last() hit "Create tool" | N/A | N/A | ERROR_LOG |
| I269 | GENERAL | PLATFORM_TOOLS | Omni character chips live per account; picked accounts by credits | N/A | N/A | ERROR_LOG |
| I270 | GENERAL | PLATFORM_TOOLS | Only YouTube linked in profiles | N/A | N/A | ERROR_LOG |
| I271 | GENERAL | PLATFORM_TOOLS | `pgrep -f "x"` inside a while loop matches its own shell | N/A | N/A | ERROR_LOG |
| I272 | GENERAL | PLATFORM_TOOLS | pip install insightface hung 30+ min (build deps) | N/A | N/A | ERROR_LOG |
| I273 | GENERAL | PLATFORM_TOOLS | Pixabay play button aria-label="paused" and play fires no .mp3 request; mp3 null for every track | N/A | N/A | ERROR_LOG |
| I274 | GENERAL | PLATFORM_TOOLS | `pkill -f` pattern in own command line killed the shell | N/A | N/A | ERROR_LOG |
| I275 | GENERAL | PLATFORM_TOOLS | Playwright setInputFiles hangs on big uploads | N/A | N/A | ERROR_LOG |
| I276 | GENERAL | PLATFORM_TOOLS | Playwright setInputFiles timed out on hidden "Attach files" input in background tab | N/A | N/A | ERROR_LOG |
| I277 | GENERAL | PLATFORM_TOOLS | `rc=$?` after `/ tail` is tail's status | N/A | N/A | ERROR_LOG |
| I278 | GENERAL | PLATFORM_TOOLS | Runner FAIL regex read OLD failed tiles (false FAIL while clip generated and charged) | N/A | N/A | ERROR_LOG |
| I279 | GENERAL | PLATFORM_TOOLS | Said 'wait until tomorrow' while u/4 had 50 fresh credits and the characters | N/A | N/A | ERROR_LOG |
| I280 | GENERAL | PLATFORM_TOOLS | Second CDP client during flow_parallel made every download fail with ENOENT | N/A | N/A | ERROR_LOG |
| I281 | GENERAL | PLATFORM_TOOLS | Second CDP client (screenshots/inspection) during Flow runner breaks download.saveAs | N/A | N/A | ERROR_LOG |
| I282 | GENERAL | PLATFORM_TOOLS | Setup could not click "New project"; promo dialog covered page; --start-minimized does not render | N/A | N/A | ERROR_LOG |
| I283 | GENERAL | PLATFORM_TOOLS | Sparkle left on START/END refs | N/A | N/A | ERROR_LOG |
| I284 | GENERAL | PLATFORM_TOOLS | Started next image run while previous runner still exiting; old client disconnected, downloads failed | N/A | N/A | ERROR_LOG |
| I285 | GENERAL | PLATFORM_TOOLS | Stored laptop password in memory | N/A | N/A | ERROR_LOG |
| I286 | GENERAL | PLATFORM_TOOLS | Telegram 50 MB limit | N/A | N/A | ERROR_LOG |
| I287 | GENERAL | PLATFORM_TOOLS | Tested new Omni shot type at 720p (3 cr/s) first | N/A | N/A | ERROR_LOG |
| I288 | GENERAL | PLATFORM_TOOLS | Tracker note said Kareem/Yusuf on u/0 but u/0 had no Kareem | N/A | N/A | ERROR_LOG |
| I289 | GENERAL | PLATFORM_TOOLS | Two Flow/CDP jobs at once caused click timeouts | N/A | N/A | ERROR_LOG |
| I290 | GENERAL | PLATFORM_TOOLS | u/7 flagged "unusual activity" | N/A | N/A | ERROR_LOG |
| I291 | GENERAL | PLATFORM_TOOLS | "Unusual activity", 3 accounts flagged; 4 chains parallel, 24 open tabs | N/A | N/A | ERROR_LOG |
| I292 | GENERAL | PLATFORM_TOOLS | "Unusual activity" blocks | N/A | N/A | ERROR_LOG |
| I293 | GENERAL | PLATFORM_TOOLS | Uploaded same kind of images to Flow again and again | N/A | N/A | ERROR_LOG |
| I294 | GENERAL | PLATFORM_TOOLS | Veo (flow_gen.js) does not set the mode | N/A | N/A | ERROR_LOG |
| I295 | GENERAL | PLATFORM_TOOLS | Veo refuses faces resembling a real actor ("prominent people") | N/A | N/A | ERROR_LOG |
| I296 | GENERAL | PLATFORM_TOOLS | Videos 19:30–22:30 blocked; Flow peak block | N/A | N/A | ERROR_LOG |
| I297 | GENERAL | POSITION | Customer not in his doorway; geometry not stated front-on | MISSING | APPENDIX | A3.5 |
| I298 | GENERAL | POSITION | K05s showed customer's door front-on at END of corridor but door is on LEFT wall | COVERED | COVERED | §8 |
| I299 | GENERAL | POSITION | Screen sides swapped between shots; 180° rule broken; gate checked frames alone | COVERED | COVERED | §9,§12 |
| I300 | GENERAL | PROMPT_WORDING | Keyframe and clip prompts in one folder with same names overwrote each other | MISSING | APPENDIX | A2.6 |
| I301 | GENERAL | PROMPT_WORDING | Lift doors opened; Avoid line named the unwanted action | COVERED | COVERED | §13 |
| I302 | GENERAL | PROMPT_WORDING | Prompt not motion-only or too long | COVERED | COVERED | §13 |
| I303 | GENERAL | PROPS | Black bag instead of the white bag; prop not named in new location frame | COVERED | COVERED | §8 |
| I304 | GENERAL | PROPS | No platform end card | MISSING | PUBLISHING | PREPOST_CHECKLIST + skill 12–14 |
| I305 | GENERAL | PROPS | Poster used as cover inside the video | MISSING | PUBLISHING | PREPOST_CHECKLIST + skill 12–14 |
| I306 | GENERAL | PROPS | Prop continuity broken: C7 ends with towel AND glass handed over, C8 started from older frame | COVERED | COVERED | §9,§12 |
| I307 | GENERAL | PROPS | Tamil text needed on poster; ChatGPT can't write Tamil | N/A | N/A | ERROR_LOG |
| I308 | GENERAL | QA_PROCESS | A running chain broke with syntax error; edited bash script while it ran | PARTIAL | APPENDIX | A2.5 |
| I309 | GENERAL | QA_PROCESS | Called something "validated" without zooming in | COVERED | COVERED | §12 |
| I310 | GENERAL | QA_PROCESS | ChatGPT treated as decision-maker | COVERED | COVERED | §2 |
| I311 | GENERAL | QA_PROCESS | Checked a sheet at thumbnail size | COVERED | COVERED | §12, §16 |
| I312 | GENERAL | QA_PROCESS | Dialogue lines missing or unverified in final file | COVERED | COVERED | §17 |
| I313 | GENERAL | QA_PROCESS | Didn't tick pre-post checklist | COVERED | COVERED | §18 |
| I314 | GENERAL | QA_PROCESS | Owner corrections not recorded | COVERED | COVERED | §2 |
| I315 | GENERAL | QA_PROCESS | Rendered and ran Chrome Flow at same time on 8 GB RAM | N/A | N/A | ERROR_LOG |
| I316 | GENERAL | QA_PROCESS | Reused an old clip that breaks a new rule (V04 outward door) | COVERED | COVERED | §2 |
| I317 | GENERAL | QA_PROCESS | Sent samples or placeholders | COVERED | COVERED | §18 |
| I318 | GENERAL | QA_PROCESS | Third person or animal walking in, headscarf coming off, face turning, morphing | COVERED | COVERED | §17 |
| I319 | GENERAL | QA_PROCESS | This PC slept 01:10-06:55 during render | N/A | N/A | ERROR_LOG |
| I320 | GENERAL | QA_PROCESS | Yesterday's analysis saved in files + memory, not in a Claude artifact | N/A | N/A | ERROR_LOG |
| I321 | GENERAL | RELIGION_CONTENT | Closing message was self-made slogan | COVERED | COVERED | §3 |
| I322 | GENERAL | RELIGION_CONTENT | Didn't check order of hadith verification | COVERED | COVERED | §3 |
| I323 | GENERAL | RELIGION_CONTENT | Hadith not Muttafaq ʿalayh or story not authentic | COVERED | COVERED | §3 |
| I324 | GENERAL | RELIGION_CONTENT | Invented visual detail (a rock) not in narrations; Muslim 2747 says a tree | COVERED | COVERED | §3 |
| I325 | GENERAL | RELIGION_CONTENT | Risk of depicting Prophet, Companions, angels, Allah, Paradise, Hell | COVERED | COVERED | §3 |
| I326 | GENERAL | RELIGION_CONTENT | Risk of depicting Prophet, Companions, angels, Allah, Paradise, Hell | COVERED | COVERED | §3 |
| I327 | GENERAL | SOUND_MUSIC | "Audio generation failed" 3x; Google audio filter | N/A | N/A | ERROR_LOG |
| I328 | GENERAL | SOUND_MUSIC | Boy's/girl's pitch differed across clips; Tamil runs ~30% longer than English | PARTIAL | APPENDIX | A2.3 |
| I329 | GENERAL | SOUND_MUSIC | Filtered-noise beds, hiss, whooshes sounded like sea waves | COVERED | COVERED | §15 |
| I330 | GENERAL | SOUND_MUSIC | Hindi v2 jumped to 13 s on play; audio stream began at 13.33 s; amix had no silent base | COVERED | COVERED | §17 |
| I331 | GENERAL | SOUND_MUSIC | Kept Veo music and SFX | COVERED | COVERED | §15 |
| I332 | GENERAL | SOUND_MUSIC | Loudness not set | COVERED | COVERED | §15 |
| I333 | GENERAL | SOUND_MUSIC | Synthesised scratchy or cartoon SFX (boings, plucks) | COVERED | COVERED | §15 |
| I334 | GENERAL | SOUND_MUSIC | Synth scratch/hiss; bed loop had 25 s edge silence (EP001) | COVERED | COVERED | §15 |
| I335 | GENERAL | SOUND_MUSIC | Veo music/SFX/BGM kept in edit | COVERED | COVERED | §15 |
| I336 | GENERAL | SPEECH_LIPSYNC | Brackets in Tamil translation are translator additions | COVERED | COVERED | §3 |
| I337 | GENERAL | SPEECH_LIPSYNC | Child TTS voices all rejected (Edge, AI Studio, Sarvam+Praat, ElevenLabs) | MISSING | OUTDATED | A12 |
| I338 | GENERAL | SPEECH_LIPSYNC | Google preset voices and child TTS rejected | PARTIAL | OUTDATED | A12 |
| I339 | GENERAL | SPEECH_LIPSYNC | Hindi dub placed each WHOLE line at clip start; Hindi sentences drifted from Tamil mouths | MISSING | APPENDIX | A8.5 |
| I340 | GENERAL | SPEECH_LIPSYNC | Picture and vocals cut with different windows | MISSING | APPENDIX | A8.5 |
| I341 | GENERAL | SPEECH_LIPSYNC | Tamil lip-sync officially unsupported | PARTIAL | OUTDATED | A12 |
| I342 | GENERAL | SPEECH_LIPSYNC | Voice not on visible speaker | COVERED | COVERED | §13 |
| I343 | GENERAL | SPEECH_LIPSYNC | Wrong speaker; two faces visible; speaker named only by name | COVERED | COVERED | §13 |
| I344 | GENERAL | STORY_SCRIPT | "Asked new, you followed old" (Infinite Grain) | MISSING | APPENDIX | A1.8 |
| I345 | GENERAL | STORY_SCRIPT | Didn't show complete script before production | COVERED | COVERED | §5 |
| I346 | GENERAL | STORY_SCRIPT | Hadith episode became a lecture instead of story | COVERED | COVERED | §3 |
| I347 | GENERAL | STORY_SCRIPT | Old concept reused with new colour or background | MISSING | APPENDIX | A1.8 |
| I348 | GENERAL | STORY_SCRIPT | Story opened with explanation text instead of emotion | COVERED | COVERED | §5 |
| I349 | GENERAL | STORY_SCRIPT | v7 re-ordered OLD v6 clips; AI voice-over mixed with Veo voices; owner: "need to recreate all scenes" | MISSING | APPENDIX | A1.10 |
| I350 | S01 | RELIGION_CONTENT | Invented a rock; Muslim 2747 says a tree | COVERED | COVERED | §3 |
| I351 | S06 | SPEECH_LIPSYNC | Added hook words and invented narration to hadith line | COVERED | COVERED | §3 |
| I352 | S08 | IDENTITY | Bare forearm, patterned sleeve and bangles on woman | COVERED | COVERED | §3 |
| I353 | S08 | IDENTITY | Face hidden in start frame made Veo invent a new face | MISSING | APPENDIX | A3.2 |
| I354 | S08 | IDENTITY | Faces not in the Flow account that made keyframes | MISSING | APPENDIX | A14.3 |
| I355 | S08 | LIGHT_LOOK | Sparkle watermark on keyframes | COVERED | COVERED | §11 |
| I356 | S08 | PLATFORM_TOOLS | Connecting 2nd CDP client during Flow generation caused download ENOENT | N/A | N/A | ERROR_LOG |
| I357 | S08 | PLATFORM_TOOLS | Keyframe uploads/moves between accounts wasted time | N/A | N/A | ERROR_LOG |
| I358 | S08 | PLATFORM_TOOLS | u/0 returned "unusual activity" Failed (not charged) | N/A | N/A | ERROR_LOG |
| I359 | S08 | PROPS | Cloth over faces looked ghost-like | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I360 | S08 | PROPS | Man peeking from a door in C06 | COVERED | COVERED | §3 |
| I361 | S08 | PROPS | Veo swapped tiffin to pot and left spoon inside closed kulambu box | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I362 | S08 | QA_PROCESS | Film sent to Telegram without Gemini/ChatGPT review, per-slot Whisper, watermark check | COVERED | COVERED | §17, §18 |
| I363 | S08 | QA_PROCESS | Whisper on whole file hallucinated | COVERED | COVERED | §17 |
| I364 | S08 | RELIGION_CONTENT | Used hadith only on hadithanswers (Muslim 2624) | COVERED | COVERED | §3 |
| I365 | S08 | SOUND_MUSIC | Narrating voice too slow, boring | COVERED | COVERED | §15 |
| I366 | S08 | SPEECH_LIPSYNC | Voice not in sync with character, no lipsync, slow, improper dialogue, wrong character choice | PARTIAL | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I367 | S09 | ACTION_EXPRESSION | Accident keyframes started with bike already touching car; no collision seen | COVERED | COVERED | §10 |
| I368 | S09 | ACTION_EXPRESSION | Accident never shown | COVERED | COVERED | §10 |
| I369 | S09 | PACE_EDIT | Long static shots under narration (7.4 s wide crowd, 8 s close-up) | COVERED | COVERED | §9 |
| I370 | S09 | POSITION | Damage changed side between shots | COVERED | COVERED | §8 |
| I371 | S09 | POSITION | Hit happened away from damage; people moved from where they ended; vehicle reversed | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I372 | S09 | POSITION | India is right-hand drive; driver door/side and damage side unclear | COVERED | COVERED | §8 |
| I373 | S09 | POSITION | Many persons/objects made Veo mix up positions | PARTIAL | OUTDATED | §19 |
| I374 | S09 | POSITION | Mirror detail kept failing | MISSING | APPENDIX | A3.11 |
| I375 | S09 | PROPS | Broken mirror kept drawn whole by Flow | MISSING | APPENDIX | A3.11 |
| I376 | S09 | PROPS | Two women appeared in K4 | COVERED | COVERED | §3 |
| I377 | S09 | QA_PROCESS | Pilot sent without ChatGPT review | COVERED | COVERED | §5 |
| I378 | S09 | SPEECH_LIPSYNC | Character lines played over shots where that speaker is not visibly talking | COVERED | COVERED | §13 |
| I379 | S09 | SPEECH_LIPSYNC | "அதாவது" was spoken but not in hadith | COVERED | COVERED | §3 |
| I380 | S09 | STORY_SCRIPT | India shown with wrong-hand-drive cars | COVERED | COVERED | §8 |
| I381 | S09 | STORY_SCRIPT | Sorry or luck looked like the cause of change | MISSING | APPENDIX | A1.2 |
| I382 | S09 | STORY_SCRIPT | "The Ashes" Bukhari 3481 dropped because it only showed Jannah/forgiveness | MISSING | APPENDIX | A14.2 |
| I383 | S09 | STORY_SCRIPT | v6 had crowds | COVERED | COVERED | §3 |
| I384 | S09 | STORY_SCRIPT | v6 had "no logic and continuation" | MISSING | APPENDIX | A1.3 |
| I385 | S10 | SPEECH_LIPSYNC | Used "திருப்தி" and "உதாரணம்" instead of correct Tamil Muslim usage | MISSING | APPENDIX | A1.5 |
| I386 | S10 | STORY_SCRIPT | Crammed story into 30 s | COVERED | COVERED | §19 |
| I387 | S10 | STORY_SCRIPT | Thorn moving a branch was "not weightage" | MISSING | APPENDIX | A1.2 |
| I388 | S11 | STORY_SCRIPT | B2442 "a Muslim is a brother of a Muslim" dropped | MISSING | APPENDIX | A14.2 |
| I389 | S11 | STORY_SCRIPT | Narrator text not plain written Tamil | MISSING | OUTDATED | A12 |
| I390 | S12 | ACTION_EXPRESSION | He turned to her before "அண்ணா" | PARTIAL | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I391 | S12 | ACTION_EXPRESSION | Joined palms (namaste) appeared in M6, M10 and v9 end | COVERED | COVERED | §10 |
| I392 | S12 | ACTION_EXPRESSION | Running picture and running down stairs | PARTIAL | APPENDIX | A7.5 |
| I393 | S12 | ACTION_EXPRESSION | She looked at door instead of him at end | PARTIAL | APPENDIX | A7.2 |
| I394 | S12 | ACTION_EXPRESSION | She touched his arm in T7 first take | COVERED | COVERED | §3 |
| I395 | S12 | DOORS_LOCATION | Door colour or darkness changed (KB7 dark door) | COVERED | COVERED | §8 |
| I396 | S12 | DOORS_LOCATION | Door opened by itself | MISSING | APPENDIX | A5.1 |
| I397 | S12 | DOORS_LOCATION | He touched other doors and waited at door | MISSING | APPENDIX | A5.4 |
| I398 | S12 | DOORS_LOCATION | New door added near camera (KB5) | MISSING | APPENDIX | A5.1 |
| I399 | S12 | IDENTITY | No hijab because only young man shows religion through cap, beard, T-shirt | MISSING | OUTDATED | A12 |
| I400 | S12 | IDENTITY | Veo added bindi from wide start frame in M1a | COVERED | COVERED | §3 |
| I401 | S12 | KEYFRAME_PROCESS | Built new image from frame of a shot owner rejected (KM5s from old M5) | COVERED | COVERED | §11 |
| I402 | S12 | KEYFRAME_PROCESS | Cotton patch looked like blood splash or sponge | COVERED | COVERED | §16 |
| I403 | S12 | KEYFRAME_PROCESS | He wore sandals instead of black shoes | COVERED | COVERED | §7, §16 |
| I404 | S12 | KEYFRAME_PROCESS | KM5s was cut from rejected old M5 shot and used again | COVERED | COVERED | §11 |
| I405 | S12 | KEYFRAME_PROCESS | New stairs/entrance images disliked | PARTIAL | APPENDIX | A2.4 |
| I406 | S12 | KEYFRAME_PROCESS | Spent long time mirroring close-ups and repainting T-shirt text without asking owner | PARTIAL | APPENDIX | A11 / §18 |
| I407 | S12 | KEYFRAME_PROCESS | Too few images caused confusion | COVERED | COVERED | §5 |
| I408 | S12 | KEYFRAME_PROCESS | T-shirt read "TI THERS" | COVERED | COVERED | §16 |
| I409 | S12 | LIGHT_LOOK | Blur frame (smaller picture inside out-of-focus frame) rejected | MISSING | APPENDIX | A6.2 |
| I410 | S12 | LIGHT_LOOK | Broad detection mask smeared her dress on poster D | PARTIAL | PUBLISHING | PREPOST_CHECKLIST + skill 12–14 |
| I411 | S12 | LIGHT_LOOK | Poster showed hero smiling instead of emotional person | MISSING | PUBLISHING | PREPOST_CHECKLIST + skill 12–14 |
| I412 | S12 | LIGHT_LOOK | Seal named wrong source (நபிமொழி instead of குர்ஆன் for verse) | MISSING | PUBLISHING | PREPOST_CHECKLIST + skill 12–14 |
| I413 | S12 | LIGHT_LOOK | Title didn't create urgency or curiosity | MISSING | PUBLISHING | PREPOST_CHECKLIST + skill 12–14 |
| I414 | S12 | LIGHT_LOOK | Veo added red bindi to woman from wide start frame, burned-in subtitles, joined palms after line | PARTIAL | APPENDIX | A3.2 |
| I415 | S12 | LIGHT_LOOK | Veo/Flow sparkle and "Veo" marks on poster stills | PARTIAL | PUBLISHING | PREPOST_CHECKLIST + skill 12–14 |
| I416 | S12 | PACE_EDIT | Changed liked parts when making new version | PARTIAL | APPENDIX | A2.4 |
| I417 | S12 | PACE_EDIT | Door wait too long | COVERED | COVERED | §9 |
| I418 | S12 | PACE_EDIT | Ended abruptly | PARTIAL | APPENDIX | A10.1 |
| I419 | S12 | PACE_EDIT | His 3 s walk from theatre door to her too long (0:43-0:46) | COVERED | COVERED | §9 |
| I420 | S12 | PACE_EDIT | Silences ≥ 0.6 s between lines and slow-motion stretches | COVERED | COVERED | §15 |
| I421 | S12 | PACE_EDIT | Static shot longer than 3-4 s under narration | COVERED | COVERED | §9 |
| I422 | S12 | PACE_EDIT | Walk too long | COVERED | COVERED | §15 |
| I423 | S12 | PLATFORM_TOOLS | "Audio generation failed" sometimes still charged | N/A | N/A | ERROR_LOG |
| I424 | S12 | PLATFORM_TOOLS | T5 failed 4× on KT1c | N/A | N/A | ERROR_LOG |
| I425 | S12 | POSITION | He came from operation theatre | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I426 | S12 | POSITION | M6 and M8 had him looking wrong way (180° rule) | COVERED | COVERED | §9 |
| I427 | S12 | POSITION | Over-the-shoulder shots across desk looked awkward | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I428 | S12 | POSITION | She stood in new spot in v9 O1 | COVERED | COVERED | §10 |
| I429 | S12 | PROMPT_WORDING | Burned reference text labels into video | COVERED | COVERED | §3 |
| I430 | S12 | PROPS | Big white dressing read as splash or sponge | MISSING | APPENDIX | A4.6 |
| I431 | S12 | PROPS | Flow kept drawing donor patch on right arm | MISSING | APPENDIX | A4.6 |
| I432 | S12 | PROPS | Stranger at frame edge in M7, cropped | COVERED | COVERED | §3 |
| I433 | S12 | PROPS | T-shirt text broke in profile ("TI THERS") | MISSING | APPENDIX | A4.6 |
| I434 | S12 | PROPS | T-shirt text broke in profile | MISSING | APPENDIX | same as I433 |
| I435 | S12 | PROPS | Veo added burned-in subtitles in M10 | MISSING | APPENDIX | A10.4 |
| I436 | S12 | PROPS | Veo added person picking something from wall during donation | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I437 | S12 | PROPS | Veo added text on back of T-shirt in B5 | MISSING | APPENDIX | A10.4 |
| I438 | S12 | PROPS | White cotton/tape patch on donor's arm read as blood splash/sponge | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I439 | S12 | QA_PROCESS | Owner rejected what I "validated" too fast | COVERED | COVERED | §12, §16 |
| I440 | S12 | QA_PROCESS | render_s12_v9.py --dry started full render because script only knows --plan | N/A | N/A | ERROR_LOG |
| I441 | S12 | QA_PROCESS | X/Threads first build dropped end card: video stopped 74.6 s, audio 76.8 s | COVERED | COVERED | §17 |
| I442 | S12 | RELIGION_CONTENT | Quran card text not exact | COVERED | COVERED | §3 |
| I443 | S12 | RELIGION_CONTENT | Wrote that giving blood breaks the fast | MISSING | APPENDIX | A1.5 |
| I444 | S12 | SOUND_MUSIC | Missing natural environment sound | PARTIAL | APPENDIX | A9.1 |
| I445 | S12 | SOUND_MUSIC | Nasheed BGM not matched to situation | PARTIAL | APPENDIX | A9.2 |
| I446 | S12 | SOUND_MUSIC | Walk lacked proper footstep sounds | MISSING | APPENDIX | A9.1 |
| I447 | S12 | SPEECH_LIPSYNC | Veo lines about 6 s of speech | COVERED | COVERED | §13 |
| I448 | S12 | SPEECH_LIPSYNC | Veo put male voice on first word of woman's clip (124 Hz vs 300) | COVERED | COVERED | §13 |
| I449 | S12 | SPEECH_LIPSYNC | Veo put MALE voice on woman's first word (120 Hz instead of 300 Hz) | COVERED | COVERED | §13 |
| I450 | S12 | STORY_SCRIPT | Blood collected during operation, wrong | COVERED | COVERED | §8 |
| I451 | S12 | STORY_SCRIPT | Dialogue didn't sound like natural pairs | MISSING | APPENDIX | A1.4 |
| I452 | S12 | STORY_SCRIPT | Repeated same phrase or idea twice | MISSING | APPENDIX | A1.4 |
| I453 | S12 | STORY_SCRIPT | Thank-you lines written as questions | MISSING | APPENDIX | A1.4 |
| I454 | S12 | STORY_SCRIPT | Used death words | MISSING | APPENDIX | A1.4 |
| I455 | S12 | STORY_SCRIPT | v3 "not engaging, words not everyday" | MISSING | APPENDIX | A1.4 |
| I456 | S13 | ACTION_EXPRESSION | After 2.25 s a dissolve-zoom morph, mouth opens; near-identical START/END | PARTIAL | APPENDIX | A7.1 |
| I457 | S13 | ACTION_EXPRESSION | Flashback shot had man moving mouth or touching face over narration | PARTIAL | APPENDIX | A7.1 |
| I458 | S13 | ACTION_EXPRESSION | Flow "tears" came out as tap-water stream | COVERED | COVERED | §10 |
| I459 | S13 | ACTION_EXPRESSION | Grieving father broke into a broad smile while listening ("small hopeful look") | COVERED | COVERED | §10 |
| I460 | S13 | ACTION_EXPRESSION | Sad lines read wrong | COVERED | COVERED | §10 |
| I461 | S13 | DOORS_LOCATION | Sea appeared in a stalls scene; props/ambient didn't match frame | COVERED | COVERED | §8 |
| I462 | S13 | LIGHT_LOOK | Burned Tamil captions and Tamil end card in picture | COVERED | COVERED | §3 |
| I463 | S13 | LIGHT_LOOK | Closing hadith banner needs text in all languages | COVERED | COVERED | §3 |
| I464 | S13 | PACE_EDIT | Film needed shortening without chained re-encodes | COVERED | COVERED | §15 |
| I465 | S13 | PACE_EDIT | Long voice lines over one still broke 3-4 s rule | COVERED | COVERED | §9 |
| I466 | S13 | PACE_EDIT | Rejected shot kept as fallback | PARTIAL | APPENDIX | A2.4 |
| I467 | S13 | PLATFORM_TOOLS | AI Studio TTS and Flow on same Chrome caused connect timeouts and Flow download ENOENT | N/A | N/A | ERROR_LOG |
| I468 | S13 | PLATFORM_TOOLS | Killed TTS takes left AI Studio tabs open (22 tabs, Chrome choked) | N/A | N/A | ERROR_LOG |
| I469 | S13 | PLATFORM_TOOLS | "No audio" mistaken for quota | N/A | N/A | ERROR_LOG |
| I470 | S13 | PLATFORM_TOOLS | pkill -f/pgrep -f pattern killed the shell containing the pattern | N/A | N/A | ERROR_LOG |
| I471 | S13 | PLATFORM_TOOLS | Said "wait until tomorrow" without checking accounts | N/A | N/A | ERROR_LOG |
| I472 | S13 | POSITION | 4th robed man walked in close to camera 1–2.75 s in group shot | MISSING | APPENDIX | A3.7 |
| I473 | S13 | POSITION | 4th robed man walked in from left edge 1.75–6 s (slow dolly, wide group) | MISSING | APPENDIX | A3.7 |
| I474 | S13 | PROMPT_WORDING | "Torch" plus "warm light" made Flow draw fire torches or flames | COVERED | COVERED | §8 |
| I475 | S13 | QA_PROCESS | Checking frames + Whisper alone missed A/V sync faults | COVERED | COVERED | §17 |
| I476 | S13 | QA_PROCESS | Groq turbo model hit rate limit | N/A | N/A | ERROR_LOG |
| I477 | S13 | SPEECH_LIPSYNC | Auditioned narrator only on short dialogue line | MISSING | APPENDIX | A8.4 |
| I478 | S13 | SPEECH_LIPSYNC | Character's voice changed from line to line (Gemini TTS drifts) | COVERED | COVERED | §15 |
| I479 | S13 | SPEECH_LIPSYNC | Helper/adviser voice not mature | MISSING | APPENDIX | A8.4 |
| I480 | S13 | SPEECH_LIPSYNC | Kareem's voice "very mild", not a father who lost his son | MISSING | APPENDIX | A8.4 |
| I481 | S13 | SPEECH_LIPSYNC | Narrator formal/pure Tamil, too old, too slow | COVERED | COVERED | §15 |
| I482 | S13 | SPEECH_LIPSYNC | Newer AI Studio voices (Cruz/Neno/Knox/Finn style) robotic | MISSING | OUTDATED | A12 |
| I483 | S13 | SPEECH_LIPSYNC | No-mouth approach went too far: no lip-sync, no emotion on face | COVERED | COVERED | §10 |
| I484 | S13 | SPEECH_LIPSYNC | Omni last word clipped | COVERED | COVERED | §13 |
| I485 | S13 | SPEECH_LIPSYNC | Omni picked random voice without saved Flow characters | MISSING | APPENDIX | A14.3 |
| I486 | S13 | STORY_SCRIPT | Child lost on beach staged at water's edge implying drowning | MISSING | APPENDIX | A14.12 |
| I487 | S13 | STORY_SCRIPT | Closing hadith line removed when owner cut line 19 | COVERED | COVERED | §3 |
| I488 | S13 | STORY_SCRIPT | Hidden-charity line said "I paid it all myself" | MISSING | APPENDIX | A1.5 |
| I489 | S13 | STORY_SCRIPT | Same comfort word appeared twice ("கவலைப்படாதே" in beats 5 and 7) | MISSING | APPENDIX | A1.4 |
| I490 | S15 | ACTION_EXPRESSION | Apologising customer bowed to the rider | COVERED | COVERED | §10 |
| I491 | S15 | ACTION_EXPRESSION | Listener shook his head while neighbour spoke | COVERED | COVERED | §10 |
| I492 | S15 | ACTION_EXPRESSION | Looking up with wet hair made water fall indoors | COVERED | COVERED | §8 |
| I493 | S15 | ACTION_EXPRESSION | "Neighbour steps into doorway, takes towel" ambiguous; rider seemed to take from house | PARTIAL | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I494 | S15 | ACTION_EXPRESSION | Unwanted head shake / hand near head appeared | PARTIAL | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I495 | S15 | ACTION_EXPRESSION | Wet person looking up indoors made drops fall | COVERED | COVERED | §8 |
| I496 | S15 | CAMERA | ~30 s of same static wide corridor angle, three men standing still | COVERED | COVERED | §9 |
| I497 | S15 | CAMERA | Facing-camera climb looks like descending | MISSING | APPENDIX | A6.3 |
| I498 | S15 | CAMERA | High camera on stairs reads as going down | MISSING | APPENDIX | same as I497 |
| I499 | S15 | CAMERA | OTS shots had speakers 3–4 m apart; wides had small people far from camera | COVERED | COVERED | §9 |
| I500 | S15 | CAMERA | Single wide angle lacked variety | MISSING | APPENDIX | A6.4 |
| I501 | S15 | DOORS_LOCATION | Door opens toward camera, leaf hides doorway, neighbour appears from behind it | COVERED | COVERED | §8 |
| I502 | S15 | DOORS_LOCATION | Door side/owner/state unclear | COVERED | COVERED | §8 |
| I503 | S15 | DOORS_LOCATION | Every door must open INTO the flat (customer's too); fixed only 6B, reused v5 V04 with outward door | COVERED | COVERED | §2 |
| I504 | S15 | DOORS_LOCATION | Invite gesture opened customer's door; two doors, ownership not stated | COVERED | COVERED | §8 |
| I505 | S15 | DOORS_LOCATION | Lift sign at button height; he pressed sign and doors opened (contradiction) | MISSING | APPENDIX | A5.4 |
| I506 | S15 | DOORS_LOCATION | Owner: door should open inside house not into corridor; reused V04 clip not checked against new rule | COVERED | COVERED | §2 |
| I507 | S15 | DOORS_LOCATION | Prompt never said where neighbour stays after giving towel | COVERED | COVERED | §10 |
| I508 | S15 | DOORS_LOCATION | Veo draws a door leaf in an empty doorway when person walks in/out | COVERED | COVERED | §8 |
| I509 | S15 | DOORS_LOCATION | Veo drew a door leaf when someone walked through empty doorway | COVERED | COVERED | §8 |
| I510 | S15 | IDENTITY | Character scale not judged before chain | COVERED | COVERED | §5 |
| I511 | S15 | IDENTITY | Delivery boy too tall and finger look wrong | COVERED | COVERED | §7 |
| I512 | S15 | IDENTITY | Finger count/length not checked on REF | MISSING | APPENDIX | A3.4 |
| I513 | S15 | KEYFRAME_PROCESS | Keyframes start/end had different wall content (painted 6 appeared mid-clip) | COVERED | COVERED | §8, §12 |
| I514 | S15 | KEYFRAME_PROCESS | Person reference image brings its OWN background into keyframe | COVERED | COVERED | §7 |
| I515 | S15 | KEYFRAME_PROCESS | Same upload file name made Flow re-use OLD image | COVERED | COVERED | §11 |
| I516 | S15 | KEYFRAME_PROCESS | START/END frames too close in position; slow wording made walking in place | COVERED | COVERED | §10 |
| I517 | S15 | OWNER_COMMUNICATION | Owner said "no ok" after repeated retakes; kept patching clips | MISSING | APPENDIX | A11.3 |
| I518 | S15 | OWNER_COMMUNICATION | Owner said "not mentioning video on card, mentioning description"; I changed the video hadith card | MISSING | APPENDIX | A11.1 |
| I519 | S15 | OWNER_COMMUNICATION | Rebuilt without asking owner what failed | MISSING | APPENDIX | A11.3 |
| I520 | S15 | PACE_EDIT | 2.6–3.3x speed-ups on walking/handing gave fast-forward look | COVERED | COVERED | §15 |
| I521 | S15 | PACE_EDIT | Silent clips sped 2.6–3.3x fast-forward | COVERED | COVERED | §15 |
| I522 | S15 | PLATFORM_TOOLS | "arrow_forward" missing = not enough credits; "Audio generation failed" | N/A | N/A | ERROR_LOG |
| I523 | S15 | PLATFORM_TOOLS | Clip download failed (ENOENT) after Flow generated it | N/A | N/A | ERROR_LOG |
| I524 | S15 | PLATFORM_TOOLS | Computed "608 cr" figure; v5 takes never logged, accounts already empty | N/A | N/A | ERROR_LOG |
| I525 | S15 | PLATFORM_TOOLS | Computed credit balance said 50 but Flow showed "Not enough credits" | N/A | N/A | ERROR_LOG |
| I526 | S15 | PLATFORM_TOOLS | Computed Flow balance is stale | N/A | N/A | ERROR_LOG |
| I527 | S15 | PLATFORM_TOOLS | flow_omni.js prints "chips []" because regex lists only old names; chip binding never checked | N/A | N/A | ERROR_LOG |
| I528 | S15 | PLATFORM_TOOLS | Flow reused an old upload with the same file name | N/A | N/A | ERROR_LOG |
| I529 | S15 | PLATFORM_TOOLS | Idle ChatGPT tabs cause tool failures | N/A | N/A | ERROR_LOG |
| I530 | S15 | PLATFORM_TOOLS | Max 2 Flow chains per machine | N/A | N/A | ERROR_LOG |
| I531 | S15 | PLATFORM_TOOLS | More than 2 chains on one machine triggered "unusual activity" | N/A | N/A | ERROR_LOG |
| I532 | S15 | PLATFORM_TOOLS | Tab left on Characters page hides generate button | N/A | N/A | ERROR_LOG |
| I533 | S15 | PLATFORM_TOOLS | Used full-height poster as YT thumbnail + FB cover; channel grids crop top/bottom | N/A | N/A | ERROR_LOG |
| I534 | S15 | PLATFORM_TOOLS | "waiting for arrow_forward" = Not enough credits; computed balance wrong because gens not logged | N/A | N/A | ERROR_LOG |
| I535 | S15 | PLATFORM_TOOLS | YT first Publish click left Short as private draft; pinned comment failed on private video; FB cover step fail | N/A | N/A | ERROR_LOG |
| I536 | S15 | POSITION | End positions unspecified | COVERED | COVERED | §10 |
| I537 | S15 | POSITION | People far apart and far from camera in v7 keys | COVERED | COVERED | §9 |
| I538 | S15 | POSITION | Person look/screen side didn't match the chip | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I539 | S15 | PROMPT_WORDING | "Avoid: lift doors opening" named the action; Veo has no negative prompt | COVERED | COVERED | §13 |
| I540 | S15 | PROMPT_WORDING | Each keyframe re-described "completely soaked + water drops", wetness grew per edit | COVERED | COVERED | §7 |
| I541 | S15 | PROMPT_WORDING | Flow prompts written from memory, not the library; 7 picture errors | COVERED | COVERED | §14 |
| I542 | S15 | PROMPT_WORDING | Named unwanted action under Avoid; Flow has no negative field | COVERED | COVERED | §13 |
| I543 | S15 | PROMPT_WORDING | Naming unwanted action in prompt or Avoid line made model draw it | COVERED | COVERED | §13 |
| I544 | S15 | PROMPT_WORDING | Press-button shots show hand awkwardly | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I545 | S15 | PROMPT_WORDING | Prompt "holds" shows no action | MISSING | APPENDIX | A4.3 |
| I546 | S15 | PROMPT_WORDING | "Rain indoors" in Avoid primed rain indoors | COVERED | COVERED | §8 |
| I547 | S15 | PROMPT_WORDING | Retake prompt did not state exact object flow | PARTIAL | APPENDIX | A4.3 |
| I548 | S15 | PROMPT_WORDING | Two-person edit prompt did not name people by clothes/side | COVERED | COVERED | §7 |
| I549 | S15 | PROMPT_WORDING | Viewer logic items not written as explicit negatives in prompts | PARTIAL | APPENDIX | A14.5 |
| I550 | S15 | PROMPT_WORDING | Wet/continuity line changed between prompts | COVERED | COVERED | §7 |
| I551 | S15 | PROMPT_WORDING | Writing "one nod" when nod not wanted caused nod | PARTIAL | APPENDIX | A7.3 |
| I552 | S15 | PROPS | Helmet taken off and vanished | COVERED | COVERED | §8 |
| I553 | S15 | PROPS | Rider shirt not wet; "slightly damp" too weak | MISSING | APPENDIX | A4.6 |
| I554 | S15 | QA_PROCESS | Autosend of unchecked clips wasted credits | COVERED | COVERED | §12 |
| I555 | S15 | QA_PROCESS | Clips not checked for story logic (who does what, cause→effect) before sending | PARTIAL | APPENDIX | A1.3 |
| I556 | S15 | QA_PROCESS | Pilot sent after only audio/cut checks, no viewer logic check on frames | PARTIAL | APPENDIX | A10.2 |
| I557 | S15 | SOUND_MUSIC | "Audio generation failed" 3x | N/A | N/A | ERROR_LOG |
| I558 | S15 | SOUND_MUSIC | Sound never listened to before sending | COVERED | COVERED | §17 |
| I559 | S15 | SPEECH_LIPSYNC | Silent "invite" beat needed a spoken line | MISSING | APPENDIX | A14.6 |
| I560 | S15 | SPEECH_LIPSYNC | Speech clip ended early; Veo shut door and dropped last sentence | PARTIAL | APPENDIX | A2.3 |
| I561 | S15 | SPEECH_LIPSYNC | "பரவாயில்லை" spoken by neighbour not rider; name "Imran" matched nothing | COVERED | COVERED | §13 |
| I562 | S16 | ACTION_EXPRESSION | After glass, only Karthik stands and scolds; Imran stays seated | PARTIAL | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I563 | S16 | ACTION_EXPRESSION | Arrival was very slow, no reaction | PARTIAL | APPENDIX | A7.5 |
| I564 | S16 | ACTION_EXPRESSION | B1a spill clip: Veo let Karthik's lips touch and drink before Imran pulls glass; first cut showed drinking | PARTIAL | APPENDIX | A7.6 |
| I565 | S16 | ACTION_EXPRESSION | "does not blink, eyes stay open" drew wide staring eyes | COVERED | COVERED | §10 |
| I566 | S16 | ACTION_EXPRESSION | END pose with hand on door makes Veo open door by itself, then move hand to handle | COVERED | COVERED | §8 |
| I567 | S16 | ACTION_EXPRESSION | "eyes stay open" gives wide creepy staring eyes | COVERED | COVERED | §10 |
| I568 | S16 | ACTION_EXPRESSION | Falling tear made long white streak to chin + glowing red eyes | COVERED | COVERED | §10 |
| I569 | S16 | ACTION_EXPRESSION | Glass handed to Karthik with his face not seen | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I570 | S16 | ACTION_EXPRESSION | "glassy / red-rimmed" gives glowing red eyes | COVERED | COVERED | §10 |
| I571 | S16 | ACTION_EXPRESSION | Imran blinked too much, not natural | COVERED | COVERED | §10 |
| I572 | S16 | ACTION_EXPRESSION | Imran expression too much; after opening door he moved hand to door | COVERED | COVERED | §8 |
| I573 | S16 | ACTION_EXPRESSION | Imran must open door and enter; START was closed door keyframe | COVERED | COVERED | §8 |
| I574 | S16 | ACTION_EXPRESSION | Imran refused with a smile | PARTIAL | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I575 | S16 | ACTION_EXPRESSION | Imran refuses off camera | PARTIAL | APPENDIX | A14.6 |
| I576 | S16 | ACTION_EXPRESSION | Karthik stood up at wrong moment | PARTIAL | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I577 | S16 | ACTION_EXPRESSION | Many quick blinks look unnatural | COVERED | COVERED | §10 |
| I578 | S16 | ACTION_EXPRESSION | Moving tear becomes long white tap-water streak down to chin | COVERED | COVERED | §10 |
| I579 | S16 | ACTION_EXPRESSION | "one small tear drop shines" drew cartoon white teardrop | COVERED | COVERED | §10 |
| I580 | S16 | ACTION_EXPRESSION | Owner: Imran crying again is too much (already cried at hospital door) | COVERED | COVERED | §10 |
| I581 | S16 | ACTION_EXPRESSION | Owner: no hugging | COVERED | COVERED | §3 |
| I582 | S16 | ACTION_EXPRESSION | R12/R13 Imran standing then walks to door and out | PARTIAL | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I583 | S16 | ACTION_EXPRESSION | Refusal frame showed Imran's hand under offered glass, reads as taking it | COVERED | COVERED | §8 |
| I584 | S16 | ACTION_EXPRESSION | "shock / brows up / mouth open" gives cartoon over-acting | COVERED | COVERED | §10 |
| I585 | S16 | ACTION_EXPRESSION | "shock, brows up, mouth open" turned into cartoon wide eyes | COVERED | COVERED | §10 |
| I586 | S16 | ACTION_EXPRESSION | T1c bike morphed at 1.4 s | PARTIAL | APPENDIX | A7.1 |
| I587 | S16 | ACTION_EXPRESSION | "tear drop" gives cartoon white drop sitting on the eye | COVERED | COVERED | §10 |
| I588 | S16 | ACTION_EXPRESSION | Tears looked like "tap water" | PARTIAL | APPENDIX | A14.11 |
| I589 | S16 | ACTION_EXPRESSION | Unnecessary actions in shots | COVERED | COVERED | §3 |
| I590 | S16 | ACTION_EXPRESSION | Veo opened mouth while tears came in crying close-up | COVERED | COVERED | §10 |
| I591 | S16 | ACTION_EXPRESSION | Veo push-in close-up without END frame opens mouth / runs tears | PARTIAL | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I592 | S16 | ACTION_EXPRESSION | Veo put both hands over his face, later on his chest | COVERED | COVERED | §10 |
| I593 | S16 | ACTION_EXPRESSION | Waking from coma gives flat face and flat voice | PARTIAL | APPENDIX | A7.5 |
| I594 | S16 | ACTION_EXPRESSION | Waking from coma lacked big emotion | PARTIAL | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I595 | S16 | ACTION_EXPRESSION | Waking patient did not turn head to person he speaks to | COVERED | COVERED | §10 |
| I596 | S16 | CAMERA | Cinematic moving camera needed, not "old album" stills | COVERED | COVERED | §9 |
| I597 | S16 | CAMERA | Cropping wide T4 frame = 4x soft; Veo held close-up opens mouth after ~2 s, tears run, person walks in corrido | COVERED | COVERED | §9 |
| I598 | S16 | CAMERA | "medium close-up from the doorway" made Veo sweep door/pole across lens and leave pole in frame | MISSING | APPENDIX | A6.1 |
| I599 | S16 | CAMERA | Over-the-shoulder impossible between two people on same sofa | COVERED | COVERED | §9 |
| I600 | S16 | CAMERA | Running bike not parked; single-person shots in 2-person scene divide attraction | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I601 | S16 | DOORS_LOCATION | Already standing in an open door is "not natural" | COVERED | COVERED | §8 |
| I602 | S16 | DOORS_LOCATION | Door handle height/side and chair moved picture by picture across singles | COVERED | COVERED | §11 |
| I603 | S16 | DOORS_LOCATION | Door handle on wrong side (next to hinges) | COVERED | COVERED | §8 |
| I604 | S16 | DOORS_LOCATION | Door handle placed next to the hinge (wrong) | COVERED | COVERED | §8 |
| I605 | S16 | DOORS_LOCATION | Each close-up re-invented the room: Imran on a sofa / in front of TV, Karthik far at the back | COVERED | COVERED | §5 |
| I606 | S16 | DOORS_LOCATION | Separate keyframes changed room, bed, light, door side and chair side; "hospital in a dark room" | COVERED | COVERED | §5 |
| I607 | S16 | IDENTITY | Character face drift between scenes (Karthik) | COVERED | COVERED | §7 |
| I608 | S16 | IDENTITY | Imran face drifted because Flow character made from AI image, not his photo | COVERED | COVERED | §3 |
| I609 | S16 | IDENTITY | Imran's face always changing across clips (Nano Banana edit chains + Veo/Omni drift) | MISSING | OUTDATED | A12 |
| I610 | S16 | IDENTITY | Imran's face changed because only REF_IMRAN_V4 was given | COVERED | COVERED | §3 |
| I611 | S16 | IDENTITY | inswapper_128 face lock closed/smeared Imran's mouth while speaking, plastic blurred skin, dead eyes | COVERED | COVERED | §3 |
| I612 | S16 | IDENTITY | Low fade looks military; owner dislikes military hair cutting | COVERED | COVERED | §3 |
| I613 | S16 | IDENTITY | New account/project gives new face + voice for same Flow character | COVERED | COVERED | §7 |
| I614 | S16 | IDENTITY | New project gives "CHARACTER NOT FOUND"; re-made character changes face and voice | COVERED | COVERED | §7 |
| I615 | S16 | IDENTITY | Olive sleeve + US light bar did not look like Indian police | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I616 | S16 | IDENTITY | OTS 2-person shot with BOTH face refs; Flow put groom garland on owner face (roles swapped) | COVERED | COVERED | §7 |
| I617 | S16 | IDENTITY | Owner-face character drifts in new costume/location (wedding shots) | MISSING | APPENDIX | A14.7 |
| I618 | S16 | IDENTITY | Owner rejected plain side-part + navy; chose side part + low fade + olive shirt | MISSING | OUTDATED | §19 |
| I619 | S16 | KEYFRAME_PROCESS | B5/B7 "face NOT in frame"/"stain" prompts still showed mother's profile and brown dirt-like stain | PARTIAL | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I620 | S16 | KEYFRAME_PROCESS | Bare tile name picks OLD tile with same name in Flow project (dark room, wrong chair side) | COVERED | COVERED | §11 |
| I621 | S16 | KEYFRAME_PROCESS | END pose needed a movement the START could not explain | COVERED | COVERED | §12 |
| I622 | S16 | KEYFRAME_PROCESS | .frames START/END pointed to files that did not exist | COVERED | COVERED | §11 |
| I623 | S16 | KEYFRAME_PROCESS | .frames START pointed to K_T1a_c.png never made; "TILE NOT FOUND", EXIT 5 | COVERED | COVERED | §11 |
| I624 | S16 | KEYFRAME_PROCESS | Keyframes generated in blind batch with wrong positions (seat that doesn't exist, wrong door/handle, OTS camer | COVERED | COVERED | §12 |
| I625 | S16 | KEYFRAME_PROCESS | Keyframes were edit chains of earlier AI frames | COVERED | COVERED | §3, §7 |
| I626 | S16 | KEYFRAME_PROCESS | Multiple living-room shots inconsistent | COVERED | COVERED | §5 |
| I627 | S16 | KEYFRAME_PROCESS | Owner prefers FIRST mother clip; do not regenerate approved character clip only for background | COVERED | COVERED | §7 |
| I628 | S16 | KEYFRAME_PROCESS | Owner rejected 15 of 19 G2 keyframes: bike parked, position changed, singles split attention, old album stills | COVERED | COVERED | §9 |
| I629 | S16 | KEYFRAME_PROCESS | Reject guard blocks any image matching a rejected file by content, even a copy in keys/ | COVERED | COVERED | §11 |
| I630 | S16 | LIGHT_LOOK | Hospital looked like old guest lodge; owner asks why always old type buildings | COVERED | COVERED | §3 |
| I631 | S16 | LIGHT_LOOK | Old guest-lodge look appears when "modern" not said | PARTIAL | APPENDIX | A5.2 |
| I632 | S16 | LIGHT_LOOK | Omni clips T2, T2b, T3 carried Nano Banana sparkle bottom-right although START was cleaned | PARTIAL | APPENDIX | A14.8 |
| I633 | S16 | LIGHT_LOOK | Police/officials look US-style (olive sleeve, light bar) | MISSING | APPENDIX | same as I615 |
| I634 | S16 | OWNER_COMMUNICATION | Owner wants review in groups, not one clip at a time | COVERED | COVERED | §18 |
| I635 | S16 | PACE_EDIT | After ~6 s Veo moves head and changes details (plaster vanished) | COVERED | COVERED | §9, §13 |
| I636 | S16 | PACE_EDIT | Arrival too slow, no reaction | COVERED | COVERED | §10 |
| I637 | S16 | PACE_EDIT | Hold 1 s then zoom 1 s = "stuck, then zoom" | COVERED | COVERED | §9 |
| I638 | S16 | PACE_EDIT | Joined clips of different formats with concat -c copy; video froze, played slow, lost sound | PARTIAL | APPENDIX | A14.9 |
| I639 | S16 | PACE_EDIT | Opening 14 s too slow | COVERED | COVERED | §15 |
| I640 | S16 | PACE_EDIT | Wake-up lines (T2+T2b) too slow | COVERED | COVERED | §15 |
| I641 | S16 | PLATFORM_TOOLS | After creating Characters, Flow project showed Flow AGENT prompt; agent-off click did nothing; Omni submit fai | N/A | N/A | ERROR_LOG |
| I642 | S16 | PLATFORM_TOOLS | Approved project low on credit cannot pay for full 720p Omni line | N/A | N/A | ERROR_LOG |
| I643 | S16 | PLATFORM_TOOLS | ChatGPT Go plan cuts long answers | N/A | N/A | ERROR_LOG |
| I644 | S16 | PLATFORM_TOOLS | ChatGPT in CDP Chrome 9336 was LOGGED OUT; gpt_text.cjs waited 300 s and failed | N/A | N/A | ERROR_LOG |
| I645 | S16 | PLATFORM_TOOLS | Closed LAST tab of Chrome 9336 (u/6 Flow); Chrome exited, next run failed ECONNREFUSED | N/A | N/A | ERROR_LOG |
| I646 | S16 | PLATFORM_TOOLS | "Failed: unusual activity" refused same prompt twice (refunded) | N/A | N/A | ERROR_LOG |
| I647 | S16 | PLATFORM_TOOLS | Flow characters live in a PROJECT; setup_acct NEW=1 made new projects; "CHARACTER NOT FOUND" | N/A | N/A | ERROR_LOG |
| I648 | S16 | PLATFORM_TOOLS | flow_parallel.cjs split at const t0 but nf0 declared before it; every collect failed after credits spent | N/A | N/A | ERROR_LOG |
| I649 | S16 | PLATFORM_TOOLS | Flow tiles 85 px wide; flow_gen/dl_first pick tiles >100 px, opened CHARACTER tile menu, collect timeout | N/A | N/A | ERROR_LOG |
| I650 | S16 | PLATFORM_TOOLS | Nano Banana sparkle copied into Omni clip bottom-right (x≈600 y≈1160) | N/A | N/A | ERROR_LOG |
| I651 | S16 | PLATFORM_TOOLS | "NOT ENOUGH CREDITS" although flow_credits showed 20 | N/A | N/A | ERROR_LOG |
| I652 | S16 | PLATFORM_TOOLS | u/1 showed 20 cr in flow_credits but Flow said not enough for 15–18 cr Omni | N/A | N/A | ERROR_LOG |
| I653 | S16 | PLATFORM_TOOLS | u/3 "unusual activity" twice on T2; u/1 credits ran out before T2b (two 8 s Omni takes = 48 cr) | N/A | N/A | ERROR_LOG |
| I654 | S16 | POSITION | Hospital positions not maintained; door straight off bed but Karthik sees right; bed changed; dark rooms | COVERED | COVERED | §5 |
| I655 | S16 | POSITION | Imran knocked glass away while standing; should be seated | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I656 | S16 | POSITION | "Karthik is seeing right side… his mom is in the left side" meant HIS left | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I657 | S16 | POSITION | Karthik looked to his right while door is straight ahead of bed | MISSING | APPENDIX | A3.5 |
| I658 | S16 | POSITION | K_R8av8 passed check alone but Karthik sat OPPOSITE Imran instead of side by side | COVERED | COVERED | §12 |
| I659 | S16 | POSITION | Living-room shots had different seating; Imran or Karthik missing | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I660 | S16 | POSITION | Nano Banana put pillion on wrong side or rider looked away from friend; wide two-shots gave 6–7% faces | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I661 | S16 | POSITION | Owner's "left" means character's own left; screen side differs | COVERED | COVERED | §9 |
| I662 | S16 | POSITION | R12/R13 Imran seated instead of standing; R10 slap; wrong blocking | MISSING | APPENDIX | A3.5 |
| I663 | S16 | POSITION | R5b/R5c two-shot had no Imran; he vanished inside house | COVERED | COVERED | §9 |
| I664 | S16 | POSITION | Seat people who interact physically next to each other | MISSING | APPENDIX | A3.6 |
| I665 | S16 | POSITION | Speaking without looking at listener looks dead | COVERED | COVERED | §10 |
| I666 | S16 | POSITION | START and END came out with same eyeline | MISSING | APPENDIX | A3.9 |
| I667 | S16 | POSITION | Wrote "turn to the LEFT side of frame" but owner meant HIS left; man face-up seen from above has left on SCREE | COVERED | COVERED | §9 |
| I668 | S16 | PROMPT_WORDING | Unwritten movements let Veo invent actions | COVERED | COVERED | §10 |
| I669 | S16 | PROPS | Glass came out touching the lips | MISSING | APPENDIX | A4.4 |
| I670 | S16 | PROPS | R9 had more than one glass | MISSING | APPENDIX | A4.4 |
| I671 | S16 | PROPS | Spilled glass landed wrong place | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I672 | S16 | QA_PROCESS | Bike morphed at 1.4 s (T1c) | COVERED | COVERED | §17 |
| I673 | S16 | QA_PROCESS | Clips sent without checking against script (lag, gaps, extra words, wrong flow) | COVERED | COVERED | §17 |
| I674 | S16 | RELIGION_CONTENT | Owner said avoid ALL marriage related; only wedding hall removed, engagement plate and marriage line kept | MISSING | APPENDIX | A1.9 |
| I675 | S16 | SOUND_MUSIC | Fallen bike engine sound alone not enough | MISSING | APPENDIX | A9.3 |
| I676 | S16 | SOUND_MUSIC | Fallen-bike shot needed audible indicator tick | MISSING | APPENDIX | same as I675 |
| I677 | S16 | SOUND_MUSIC | Owner: NO police voice at all, it affects importance | COVERED | COVERED | §4 |
| I678 | S16 | SOUND_MUSIC | Pitch-shifted TTS is not "bold"; owner rejected it | COVERED | COVERED | §15 |
| I679 | S16 | SOUND_MUSIC | Police walkie voice not bold and mature | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I680 | S16 | SOUND_MUSIC | Radio reply "copy, ambulance coming" not needed | COVERED | COVERED | §4 |
| I681 | S16 | SOUND_MUSIC | Siren hit −5 LUFS and drowned everything | COVERED | COVERED | §15 |
| I682 | S16 | SOUND_MUSIC | Siren hit -5 LUFS, sections unbalanced | COVERED | COVERED | §15 |
| I683 | S16 | SOUND_MUSIC | Slowed clip ambience / Omni "monitor beeps" sound like a bell, not medical beep | MISSING | APPENDIX | A9.3 |
| I684 | S16 | SOUND_MUSIC | Static alone sounds fake; young TTS voice "like a little boy"; pitch-shifting not bold | COVERED | COVERED | §4 |
| I685 | S16 | SOUND_MUSIC | Walkie sounded like plain static, not real police walkie | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I686 | S16 | SPEECH_LIPSYNC | Constable voice Fenrir sounded like a little boy (~240 Hz) | MISSING | APPENDIX | A8.4 |
| I687 | S16 | SPEECH_LIPSYNC | De-reverb AFTER voice conversion made cloned voice robotic | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I688 | S16 | SPEECH_LIPSYNC | Google Colab FREE tier disconnected Seed-VC fine-tune twice; voice cloning disallowed | N/A | N/A | ERROR_LOG |
| I689 | S16 | SPEECH_LIPSYNC | Karthik turned to mother then turned back to lens before speaking | COVERED | COVERED | §10 |
| I690 | S16 | SPEECH_LIPSYNC | Omni split two-word line with 1.8 s gap inside the line | MISSING | APPENDIX | A14.4 |
| I691 | S16 | SPEECH_LIPSYNC | OpenVoice v2 tone conversion did NOT sound like owner; only shifts tone colour | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I692 | S16 | SPEECH_LIPSYNC | Owner voice clone less clear than Flow voice | MISSING | EP/SIT | episode file / FLOW_SITUATION_RULES / skill |
| I693 | S16 | SPEECH_LIPSYNC | R10 Imran answer and glass slide not specified | COVERED | COVERED | §4 |
| I694 | S16 | SPEECH_LIPSYNC | R11 1400-years line mispronounced | COVERED | COVERED | §4 |
| I695 | S16 | SPEECH_LIPSYNC | R11 "1400 years" mispronounced | COVERED | COVERED | §4 |
| I696 | S16 | SPEECH_LIPSYNC | R8b used singular instead of plural "you both" | MISSING | APPENDIX | A1.4 |
| I697 | S16 | SPEECH_LIPSYNC | T2 Omni spoke only half the line with long pauses after "…" | COVERED | COVERED | §13 |
| I698 | S16 | SPEECH_LIPSYNC | Two-sentence emotional line in Omni has long pauses, second sentence missing | COVERED | COVERED | §13 |
| I699 | S16 | SPEECH_LIPSYNC | Walkie shot was static with no speech | COVERED | COVERED | §4 |
| I700 | S16 | STORY_SCRIPT | Complicated clips with orbit, crowds, complex hand/object physics | COVERED | COVERED | §9 |
| I701 | S16 | STORY_SCRIPT | Crowd/party background people in frames | COVERED | COVERED | §3 |
| I702 | S16 | STORY_SCRIPT | Dialogue-only shots | MISSING | APPENDIX | A1.7 |
| I703 | S16 | STORY_SCRIPT | Ending had long static hadith card section | COVERED | COVERED | §3 |
| I704 | S16 | STORY_SCRIPT | Imran barely on screen; intervention must cost him the friendship | MISSING | APPENDIX | A14.6 |
| I705 | S16 | STORY_SCRIPT | No starting emotion, no story content, just follows script, not cinematic | COVERED | COVERED | §5 |
| I706 | S16 | STORY_SCRIPT | Owner rejected S16v1: no starting emotion, no story content, not cinematic, one-by-one scenes | COVERED | COVERED | §5 |
| I707 | S16 | STORY_SCRIPT | Owner said "no marriage related"; I only swapped wedding-hall shots, kept engagement plate and "கல்யாணம்" line | PARTIAL | APPENDIX | A1.9 |
| I708 | S16 | STORY_SCRIPT | Script built without scene-by-scene director review | COVERED | COVERED | §5 |
