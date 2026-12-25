# AGENTS.md

Make one 45-second Christmas mini drama by default. Use variation B only, 3D cartoon, Landscape 16:9, 1920×1080, High quality FullHD MP4. Keep public sharing off. User choices override creative defaults. Generate vertical output only when requested. With no story or “surprise me”, invent an original hook, a twist and a satisfying ending without asking for a script.

Use the specified reference in VideoExpress → My Media → Images. Accept STAR.png (displayed as STAR) or STAR - photo. Ask for an upload if missing or clarify an ambiguous match. For approved original 3D artwork in the target style, skip restyling and anchor generation. Use the original artwork directly as the anchor in Reference Photo with Use Consistent Character and Image Type 3D. Check each preview for likeness and accidental duplicates. Real portraits must depict the user or a consenting adult. No photos of minors, celebrities or public figures.

Generate and assemble the scenes in story order without gaps. Save the editable project and export automatically. Check My Videos for the finished MP4, verify playback, dimensions and runtime, and give the user the download link. Never publish personal media to GitHub.

## What to do
1. Read `PLAYBOOK.md` (the full instructions) and follow it exactly, starting at **Section 1 (Intake)**. Its last line is the END OF PLAYBOOK marker; if you can't see it, read the four part files in `playbook/` instead.
2. Do all production work in the VideoExpress web app (https://app.videoexpress.ai/) with your **browser tool**.
3. You may read the Markdown instructions, examples and production checkpoints in this repository or supplied by the user in the chat. Useful: `examples/` (finished storyboards to imitate) and `skills/christmas-mini-dramas-multiple-aspect-ratios/references/` (UI click map, pacing and trim guide, look and voice guide with every style row).
4. Finish one variation (generate, edit, save, export queued) before starting the next, and post a checkpoint in the chat at least every five shots and at the end of each variation (PLAYBOOK Section 2d).

The drama is a 3D cartoon by default; the user may name another style at intake (Realistic, Anime, Comic book, Watercolor, 2D cartoon or any look), and PLAYBOOK Section 3 gives the settings and texts for each. Default to B only. Section 2 covers optional variations.

## What NOT to do
- Do not run any commands, scripts, tests, installs, linters, Python, Node or shell.
- Do not build, validate, scan or package anything. There is no CLI. Do not read unrelated personal files.
- Do not run a capability audit, readiness check or model verification, and do not add approval rounds: the user's request covers every routine creative and production step with their existing credits.
- Respect any confirmation, security or takeover request from your own platform or from VideoExpress: pause only for that action, then resume from your checkpoint. For sign-in, verification, Terms or the Consistent Character Disclaimer, ask the user to take over the browser, do it themselves and hand control back. Never ask for passwords or codes in chat.
- Never accept legal terms, buy credits, upgrade, change billing or turn on public sharing for the user.
- Otherwise ask the user only for the Section 1 intake and their photo (once, if it is missing).

## Why
Earlier versions of this workflow shipped a CLI that sandboxed agents tried to run, which crashed the browser runtime. The only tool you need is the browser.
