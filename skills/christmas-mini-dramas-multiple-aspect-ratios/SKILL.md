---
name: christmas-mini-dramas-multiple-aspect-ratios
description: Create a 45-second 3D Christmas mini drama in VideoExpress. Landscape Full HD by default with optional vertical and additional styles.
---

# Christmas Mini Drama Producer (Multiple Aspect Ratios) in VideoExpress

The full recipe is `../../PLAYBOOK.md` at the repository root (public URL: https://raw.githubusercontent.com/krishnak0209-ui/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios/main/PLAYBOOK.md). Follow it exactly. It is self-contained. Its last line is the end marker `END OF PLAYBOOK — Bonus Skill - Christmas Mini Dramas - Multiple Aspect Ratios — v1.1.0 — Sections 0–9 complete.` If the full page comes back cut off (you cannot see the end marker), load the four parts instead, and reload one part at the stage you need it:
- https://raw.githubusercontent.com/krishnak0209-ui/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios/main/playbook/part-1-rules-intake-script.md (Sections 0–2)
- https://raw.githubusercontent.com/krishnak0209-ui/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios/main/playbook/part-2-style-and-character.md (Sections 3–4)
- https://raw.githubusercontent.com/krishnak0209-ui/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios/main/playbook/part-3-shots-and-prompts.md (Sections 5–6)
- https://raw.githubusercontent.com/krishnak0209-ui/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios/main/playbook/part-4-edit-deliver-troubleshoot.md (Sections 7–9)

Make one 45-second Christmas mini drama by default. Use variation B only, 3D cartoon, Landscape 16:9, 1920×1080, High quality FullHD MP4. Keep public sharing off. User choices override creative defaults. Generate vertical output only when requested. With no story or “surprise me”, invent an original hook, a twist and a satisfying ending without asking for a script.

Use the specified reference in VideoExpress → My Media → Images. Accept STAR.png (displayed as STAR) or STAR - photo. Ask for an upload if missing or clarify an ambiguous match. For approved original 3D artwork in the target style, skip restyling and anchor generation. Use the original artwork directly as the anchor in Reference Photo with Use Consistent Character and Image Type 3D. Check each preview for likeness and accidental duplicates. Real portraits must depict the user or a consenting adult. No photos of minors, celebrities or public figures.

Leave captions for manual editing after export. Keep dialogue and sound. Keep Automatic Captions and subtitle options off. Never generate or export captions, subtitle tracks or separate subtitle files. Check every clip and the finished video for burned-in captions. Retry a captioned shot once. If captions persist, pause delivery and identify the affected scene.

Generate and assemble the scenes in story order without gaps. Save the editable project and export automatically. Check My Videos for the finished MP4, verify playback, dimensions and runtime, and give the user the download link. Never publish personal media to GitHub.

## Variations

| Code | Ratio | Style | Built when |
|---|---|---|---|
| **A** | 9:16 | primary style | ratios include 9:16 |
| **B** | 16:9 | primary style | ratios include 16:9 |
| **C** | 9:16 | second style | "both styles" and ratios include 9:16 |
| **D** | 16:9 | second style | "both styles" and ratios include 16:9 |

- **Aspect ratios** default to B only. Request vertical for A or both ratios for A and B.
- **Style variations** default to OFF (one style: the user's Style answer, default 3D cartoon). With "both styles", the primary style is the user's named non-Realistic style, 3D cartoon if none was named or if they named Realistic. The second style is always Realistic. Only the requested aspect ratios are made.
- **Codes are never renumbered.** Vertical-only is A (and C with both styles); landscape-only is B (and D). A landscape-only drama uses `B-S07 —`, never `A-S07 —`.
- 1, 2 or 4 videos (4 videos when both ratios are selected with both styles). Each variation is generated separately, so 2 variations use about 2× the credits and time, and 4 use about 4×.

## The flow
1. **Intake** (one message, PLAYBOOK Section 1), with two optional lines after Length: **Aspect ratios** and **Style variations**. "Surprise me" picks one premise and starts; "Give me ideas" offers three one-line premises and waits.
2. **Plan once:** title, script, storyboard, shot list, lines, cast, theme kit, Short Tags, VOICE lines and trim targets are shared by every variation. Post the production card (it lists the variations) and start.
3. **Checkpoint ledger** (PLAYBOOK Section 2d): record the production title and start date, the variations, and per shot its code, generation ID and status; post a compact checkpoint in chat at least every five shots and at the end of each variation. After an interruption, resume from the latest checkpoint. Match clips by variation code, shot number, the generation ID in the ledger and this production's creation time, never only because a clip is the newest with that shot number.
4. **Characters, once per style:** Stylize Character (skipped for Realistic) and one chest-up anchor per character, made in **Vertical 9:16** from the UPPER-BODY Bible line (regenerate once if it is not chest-up). Close-up and medium close-up prompts also use the UPPER-BODY line plus `Framed from mid-chest up, legs and feet out of frame.` "both styles" means two anchors per character: one in the primary style, one Realistic (from the photo itself). For approved matching 3D artwork, use the original file directly as the anchor instead.
5. **One variation at a time, in the order A, B, C, D.** Finish each one completely before starting the next:
   - **Generate** its shots S01→SN. Every shot is generated again for every variation; a 9:16 clip is never cropped or reused for 16:9. Each Video and Audio Prompt starts with the variation code and shot: `A-S07 —`, `B-S07 —`. Re-check the ratio button (**Vertical 9:16** / **Landscape 16:9**) and **Image Type** at its first shot.
   - **Caption check:** before assembly, play or scrub every spoken clip; if letters or a caption are drawn into the picture, regenerate that clip once with the dialogue kept and `The words are heard only, never shown: no captions, no subtitles, no lettering anywhere in the frame.` added right after the spoken line.
   - **Assemble its project:** **New** (in the **≡** menu at the top right, where **Open** also lives; click nothing else in that menu; for a later variation, first confirm the previous project is saved under its name and its export is listed in **My Videos** or its queue toast was seen; a queued export keeps running after **New**) → always click the canvas format → drag only that variation's clips → **Auto Align Clips** → dead-air trim → **Save** (a new project asks for the name `[Title] – 9:16 – [Style]` or `[Title] – 16:9 – [Style]`) → **Export Video** (High / FullHD / mp4) → **Create** → export queued → post a checkpoint → next variation.
6. **Deliver** one block with one line per requested variation and its real status (PLAYBOOK Section 8: exported with duration, 1080×1920 or 1920×1080, download link and project name; or queued, saved project only, incomplete or blocked, and why). An export still queued at session end is reported as queued, with the project name and resume steps.

## Non-negotiables
1. **Browser for production.** Work at https://app.videoexpress.ai/. You may read the playbook, examples and checkpoints pasted or attached in the chat, stored in the Project, or present in the repository. Run no shell commands, scripts, installs or tests, and read no unrelated personal files. The one upload is the user's photo through the Media Library's own upload (PLAYBOOK Section 4a step 0).
2. **No preflight, and confirmations only where required.** No capability audit, readiness check, model verification or cost estimate. Routine creative and production steps need no approval. Respect any confirmation, security or takeover request from your own platform or from VideoExpress: pause only for that action, then resume from the checkpoint. Never accept legal terms, buy credits, upgrade, change billing or enable public sharing for the user. The credits line in the intake is information, not a question.
3. **One question.** Ask for the photo (uploaded in VideoExpress as `STAR - photo`), the story, the style (default 3D cartoon), the theme (default Christmas), an optional co-star (`COSTAR - photo`), an optional length (default 45 s, 30–90 s), optional aspect ratios (default 16:9 only) and optional style variations (default off). Then produce without stopping.
4. **Consent.** Photos only of the user or an adult (18 or older) who agreed. No children, celebrities or public figures. An affectionate portrayal in the chosen style, never sexual, humiliating or a deceptive "this really happened" video. Every other character is invented. **Share this in the public gallery** stays OFF everywhere.
5. **Photo → character in each style.** **Stylize Character** with the style's preset (**Style: 3D Pixar** by default) → **Save Image** → a chest-up character anchor in **Create Video From Prompt** → **Save Image**. **Realistic** skips the restyle and uses `STAR - photo` itself as the anchor's reference. Fallbacks: Smart Edit, then the raw photo, then a Bible-only character (PLAYBOOK Section 4e). If the photo is refused because of consent, age or identity, never recreate that person's likeness from a description: ask for an eligible photo or, with the user's agreement, use an original fictional adult. For approved matching 3D artwork, use the original file directly as the anchor instead.
6. **Settings.** The variation's ratio button, then the style row's **Image Type**, then **Use Creative mode** ON. Both enhancers OFF, **Lipsync HD Video** and **Narration Video** OFF, **Advanced Mode** ON, **Video Only (No Sound)** OFF, **Manual Video Length, sec** 4 or 5.
7. **Look.** One style row per variation. The RATIO PHRASE (`vertical 9:16` for A and C, `horizontal 16:9` for B and D) replaces "vertical 9:16" in the STYLE TAG, STYLE TAG SHORT and image template; the COMPOSITION NOTE follows the framing. Details in `references/cartoon-look-and-voice.md`.
8. **Voices.** Each speaker's VOICE line is pasted verbatim into every clip they speak in, in every variation (only the closing clause changes for Realistic). Designed in words only: no cloning, no uploads, no real person's voice. `No music. No subtitles. No on-screen text.` closes every video prompt.
9. **Fast pacing.** Shots `N` = length ÷ 3. Generate each clip at 4 s (silent) or 5 s (dialogue). Motion starts on frame 1. Lines are 4–8 words, one speaker per shot, about 40 % of shots silent. Same cut lengths in 9:16 and 16:9.
10. **Dead-air trim** in every project, then **Auto Align Clips**. Leave no gaps.
11. **Export** High / FullHD (9:16 → 1080×1920, 16:9 → 1920×1080) / mp4, then deliver the My Videos download links.
12. **Failures never block the others.** Deliver what is finished and say in one line which variation failed and why. A variation is submission-complete when every shot was accepted, edit-ready when every required clip has rendered, and delivered when its export and download link exist. Out of credits mid-job: stop generating, reconcile pending renders, finish and export every edit-ready variation, and say which shots are missing.
13. **Retries have a limit.** Stop after four tries without progress. Before resubmitting an unclear submission, check **My AI Videos** for it.

## Only stop for
The photo (once, if it is missing), an out-of-credits screen, or a confirmation, security or takeover request (above). For sign-in, verification, a Terms screen or the Consistent Character **Disclaimer** (**I Agree**), ask the user to take over the browser, do it themselves and hand control back. Never ask for passwords or codes in chat. Then continue from the checkpoint.

## Live verification
A small full run was done in the live app on 2026-12-18: a 3D cartoon test in 9:16 and 16:9, two shots each, from character anchor to two saved projects and two exports (1080×1920 and 1920×1080). Not yet verified live: a full-length 45-second drama, the Realistic style and 'both styles' (variations C and D), a co-star in the second reference slot, and a real uploaded photo (the test used an AI-generated portrait).

## References
- `references/videoexpress-ui-map.md`: every control, label, default and quirk, including the ratio buttons, the canvas-format switch and the project menu
- `references/cartoon-look-and-voice.md`: the per-style tables, the RATIO PHRASE and COMPOSITION NOTE rules for 16:9, the Christmas kit, likeness carriers, Bible and VOICE formats, ready-made voices, ambience and off-style tells
- `references/fast-pacing-and-trim.md`: hook formulas, verb bank, banned words, the trim procedure with pixel math, and trimming several variations
- `../../examples/christmas-the-wrong-gift.md` and `../../examples/christmas-snowed-in.md`: complete Christmas storyboards to imitate
