# MoBlockz Game Repository

Check edited JavaScript files before finishing:

```sh
node --check <changed-file.js>
```

Open `index.html` through a local static server (for example `npx serve .` or `python3 -m http.server`) and test the real gameplay change in a browser (desktop and touch/mobile controls). Report `Observed` vs. `Not run` honestly.

## Release Flow to `moblockz.com`

- **Never edit or push directly to `MoBlockz/website`.** All work stays in this game repository.
- Use normal commits and GitHub **Pre-releases** (`prerelease: true`) while building and playtesting.
- When the game is tested and ready for `https://moblockz.com`, publish an **official (non-prerelease) GitHub Release** (for example `v1.0.0`). `.github/workflows/release-check.yml` validates syntax and kid-safety automatically, and the Mac mini release monitor stages a preview on `dev` for approval.

## Rules & OSS Playbook

- **OSS Engineering Playbook:** When shaping architecture, adding checks, or starting a new game, read `~/.moblockz/oss-playbook/OSS_PLAYBOOK.md` (synced by `MoBlockz/.github`'s installer; also online at https://github.com/Ty-Robb/agentic-oss-assessments and https://agentic-oss-site.vercel.app) and apply only what fits this stack.
- **Kid-friendly & safe by default:** Zero ads, zero accounts/logins, zero tracking. Use private room codes only for multiplayer.
- **No unnecessary build bloat:** Keep browser games playable directly on GitHub Pages with static files unless a build step is clearly required.
- **Go deep first & choose good compromises:** Read the real game loop and mechanics before editing; fix root causes cleanly instead of stacking band-aids.
- **Selective tests:** Add automated tests only where silent regressions are costly (game rules, state sync, physics, or asset manifests). Skip brittle mock UI tests.
- **Multi-agent Git safety:** Never run `git add -A`, `git stash`, `git reset --hard`, or force-push. Stage only the files you changed.
- **Doc voice:** Keep explanations short, plain, and encouraging. Integrate doc edits instead of appending.
- **Local QA artifacts:** Keep screenshots and scratch captures inside gitignored `.audit/` or `.qa/`.
