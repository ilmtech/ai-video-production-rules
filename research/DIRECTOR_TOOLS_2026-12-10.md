# Director / storyboard / continuity tools — research 2026-12-10

Owner asked (12-10): check free online director tools or other skills. Web search 2026-12-10 + page reads; ChatGPT view in `../chatgpt_rules/a9.txt`. Vendor claims are UNVERIFIED unless noted.

| Tool | Free? | What it gives | Decision |
|---|---|---|---|
| Google Research AI co-director / CANVAS / A2RD / VQQA (research.google/blog/coherent-long-form-video-generation, 2026-09-24) | Paper only, no public tool found | Persistent memory of characters, locations, object states; storyboard keyframes first; VLM asks targeted questions after each take and rewrites the PROMPT; best take scored against the original prompt; judge on the assembled film | ADOPT the method → Appendix A13.1–A13.7; Gemini judge got a targeted-question mode |
| ScreenWeaver clip planner (screenweaver.ai/tools/scene-to-clip-splitter) | Free, in-browser, text not uploaded (vendor claim) | Clip prompts with identical continuity header, ENTRY/EXIT STATE, durations under model cap | ADOPT the concepts (A13.2, A8.6); tool optional — our build_prompts.py already does headers |
| TheRightGPT AI video sequence builder | Free core (vendor) | Per shot framing, angle, move, lens, duration; CSV/JSON; Veo 3.1 prompts | OPTIONAL; A13.3 fields adopted into our shot card instead |
| Crevas script-to-shot-list | Free shot lists (vendor) | Shot list + prompts | NOT NEEDED — Claude writes shot cards from owner story |
| Storyboarder.ai | Free plan (limits unchecked) | Storyboard, shot list, MP4 animatic | OPTIONAL for animatics; our 0-cr animatic = keyframes + TTS |
| StudioBinder / HowToFilmSchool continuity log | Free templates | Script-supervisor continuity notes | Fields folded into A13.8 provenance + §12 gate file |
| Superside AI video QC checklist | Behind email form | Categories only on page | NOT USED (would need owner email) |
| LTX Studio, invideo agent | Paid / unclear | All-in-one AI film platforms | NOT RECOMMENDED — Flow/Veo stays the backbone |
| Mind-of-Director (arXiv 2603.14790), "Lights, Camera, Consistency" (arXiv 2512.16954) | Papers | Previz/camera planning; asset-first character sheets | Method confirms our refs-first + JSON blueprint approach |

Not read: filmthreat.com "AI script supervisor" article (site timed out twice).

Summary: no free tool beats our own pipeline; the value is in the METHODS (director memory, entry/exit state, targeted VLM QA, take selection against the original card, provenance). These are now rules in MASTER_APPENDIX_A_ALL_FILMS.md §A13.
