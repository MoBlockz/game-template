# New MoBlockz Game

Starter template for kid-made **MoBlockz** browser games (`https://moblockz.com`).

## Included

- `AGENTS.md` & `CLAUDE.md` (`@AGENTS.md`) — Automatic MoBlockz dev rules and pointer to the synced OSS Engineering Playbook (`~/.moblockz/oss-playbook/OSS_PLAYBOOK.md` / [`Ty-Robb/agentic-oss-assessments`](https://github.com/Ty-Robb/agentic-oss-assessments))
- `.github/workflows/release-check.yml` — Automated syntax, kid-safety, and boundary check when an official GitHub Release is published
- `.gitignore` — Keeps `.audit/`, `.qa/`, and OS files untracked

## Publish on GitHub Pages & Submit to `moblockz.com`

1. Push `index.html` and game files to `main` (use normal commits or GitHub **Pre-releases** while testing).
2. In GitHub: **Settings → Pages → Deploy from a branch (`main` / `/ (root)`)**.
3. When the game is tested and ready for `https://moblockz.com`, publish an **official (non-prerelease) GitHub Release** (for example `v1.0.0`). The release workflow runs automatically, and the MoBlockz release monitor picks it up for Preview and approval — no need to edit `MoBlockz/website` directly.
