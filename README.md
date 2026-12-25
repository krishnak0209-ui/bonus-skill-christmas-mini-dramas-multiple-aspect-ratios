# Christmas Mini Dramas for VideoExpress

**One 45-second 3D cartoon in landscape 16:9** is the default in this [personal fork of the original workflow](https://github.com/ai-playbooks/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios). The assistant operates VideoExpress in your browser.

## Quick start

1. Follow [setup](CHATGPT_SETUP.md) to put a character in your VideoExpress library.
2. Paste the [producer prompt](SYSTEM_PROMPT.md) into a browser-enabled chat.
3. Use this request or supply your own story.

> Use STAR.png. Surprise me.

## Production defaults

Make one 45-second Christmas mini drama by default. Use variation B only, 3D cartoon, Landscape 16:9, 1920×1080, High quality FullHD MP4. Keep public sharing off. User choices override creative defaults. Generate vertical output only when requested. With no story or “surprise me”, invent an original hook, a twist and a satisfying ending without asking for a script.

Use the specified reference in VideoExpress → My Media → Images. Accept STAR.png (displayed as STAR) or STAR - photo. Ask for an upload if missing or clarify an ambiguous match. For approved original 3D artwork in the target style, skip restyling and anchor generation. Use the original artwork directly as the anchor in Reference Photo with Use Consistent Character and Image Type 3D. Check each preview for likeness and accidental duplicates. Real portraits must depict the user or a consenting adult. No photos of minors, celebrities or public figures.

Leave captions for manual editing after export. Keep dialogue and sound. Keep Automatic Captions and subtitle options off. Never generate or export captions, subtitle tracks or separate subtitle files. Check every clip and the finished video for burned-in captions. Retry a captioned shot once. If captions persist, pause delivery and identify the affected scene.

Generate and assemble the scenes in story order without gaps. Save the editable project and export automatically. Check My Videos for the finished MP4, verify playback, dimensions and runtime, and give the user the download link. Never publish personal media to GitHub.

## Optional formats

| Request | Projects |
|---|---|
| No extra settings | B · landscape 3D |
| Only 9:16 | A · vertical 3D |
| Both ratios | A and B · vertical and landscape |
| Both styles | B and D · landscape 3D and realistic |
| Both ratios and both styles | A through D · four separate exports |

Each additional variation uses more credits. Shots are composed separately for each aspect ratio. You can also specify another style, theme or duration.

## Examples

| File | What it shows |
|---|---|
| [examples/variations-the-wrong-gift.md](examples/variations-the-wrong-gift.md) | "The Wrong Gift" as 9:16 and 16:9 variations: how the prompts change per ratio and per style |
| [examples/christmas-the-wrong-gift.md](examples/christmas-the-wrong-gift.md) | Complete storyboard, every prompt written out: "The Wrong Gift", 3D cartoon, Christmas, 45 s |
| [examples/christmas-snowed-in.md](examples/christmas-snowed-in.md) | Complete storyboard: "Snowed In", Anime, Christmas, 30 s, two photos (star and co-star) |

## Files

| File | Use it for |
|---|---|
| [SYSTEM_PROMPT.md](SYSTEM_PROMPT.md) | **The prompt to paste** into a chat. Loads PLAYBOOK.md from GitHub |
| [PLAYBOOK.md](PLAYBOOK.md) | **The full instructions** the AI reads from GitHub (or from a Project source). Its last line is the END OF PLAYBOOK marker |
| `playbook/` part files | The same playbook in four parts, for when the full page comes back cut off: [part 1](https://raw.githubusercontent.com/krishnak0209-ui/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios/main/playbook/part-1-rules-intake-script.md) (Sections 0–2), [part 2](https://raw.githubusercontent.com/krishnak0209-ui/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios/main/playbook/part-2-style-and-character.md) (3–4), [part 3](https://raw.githubusercontent.com/krishnak0209-ui/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios/main/playbook/part-3-shots-and-prompts.md) (5–6), [part 4](https://raw.githubusercontent.com/krishnak0209-ui/bonus-skill-christmas-mini-dramas-multiple-aspect-ratios/main/playbook/part-4-edit-deliver-troubleshoot.md) (7–9) |
| [CHATGPT_SETUP.md](CHATGPT_SETUP.md) | Setup and reference selection |
| [PROMPT_COMPACT.md](PROMPT_COMPACT.md) | About 16,700 characters: a backup reference file next to PLAYBOOK.md in a Project, or a paste when GitHub is unreachable. Too long for Custom Instructions, and not guaranteed to fit Project instructions |
| [skills/christmas-mini-dramas-multiple-aspect-ratios/](skills/christmas-mini-dramas-multiple-aspect-ratios/) | Agent Skill version with the VideoExpress UI map, the pacing and trim guide and the look and voice guide |
| [AGENTS.md](AGENTS.md) / [CLAUDE.md](CLAUDE.md) | Auto-loaded by Codex / Claude Code: read the instructions, run nothing, do the work in the browser |
| [docs/troubleshooting.md](docs/troubleshooting.md) | How to run it in each assistant, plus symptom → fix |
| [docs/community-entry.md](docs/community-entry.md) | Copy-ready text for the DualUp community page |
| [GITHUB_UPLOAD.md](GITHUB_UPLOAD.md) | How the files go into the GitHub repo |

