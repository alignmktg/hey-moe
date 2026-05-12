---
status: needs-decision
created: 2026-05-12
labels: [spike]
---

# Restructure dotfiles + AI-agent skills (chezmoi + pinned plugins)

## What

Move off the current Stow-style symlink-farm dotfiles setup to: **chezmoi** for config; **Claude Code plugins pinned in `settings.json`** for third-party skills; authored skills (`zz-*`, `pocock-loop`) kept as real files in the repo; a single `AGENTS.md` (symlinked to `CLAUDE.md`) shared across Claude Code / Codex CLI / Cursor / OpenCode; a `bootstrap.sh` that reinstalls third-party skills on a new machine.

## Why

The current setup commits symlinks that point _outside_ the repo (`~/.agents/skills/...`) — the "commit node_modules" antipattern. It's brittle (a `npx skills` install already wrote a broken relative symlink, 2026-05-12) and only wires up Claude Code, even though Codex/Cursor/OpenCode share the same `SKILL.md` standard and read `AGENTS.md` natively.

## Full write-up

`docs/research/2026-05-12-dotfiles-and-agent-skills.md` — plain-English explainer with jargon decoder, per-tool table, three ASCII diagrams (out-of-box / current / proposed), what's wrong, recommendation, sources. Read that first.

## Acceptance criteria

- [ ] `~/dotfiles` managed by chezmoi (source dir migrated, `chezmoi apply` reproduces current state).
- [ ] No committed symlinks pointing outside the repo.
- [ ] Third-party skills installed via Claude Code plugins pinned in `~/.claude/settings.json` (and/or `bootstrap.sh` running `npx skills` for non-Claude tools) — not vendored, not symlinked-and-committed.
- [ ] Authored skills (`zz-*`, `pocock-loop`) remain real files under chezmoi.
- [ ] One `AGENTS.md` in the repo; `CLAUDE.md` is a symlink to it; verified that Codex / Cursor / OpenCode pick it up.
- [ ] `bootstrap.sh` documented; dry-run on a scratch machine or container reproduces the full setup.
- [ ] NOT in scope: the `npx skills` manifest/auto-restore flow — blocked on `vercel-labs/skills#549`; revisit later.

## Notes

- `needs-decision` because it's a real fork (adopt chezmoi? migrate to plugins now or wait?) — recommendation is in the linked doc; awaiting Matt's go/no-go.
- Touches `~/dotfiles` (a git repo) and `~/.agents/skills/`, `~/.claude/`, `~/.codex/`, `~/.config/opencode/` — not this repo's code.
- Related: feeds into the "orchestrator / second brain runtime" design (`docs/research/2026-05-11-obsidian-second-brain-kb.md`) — how agent config is managed is a sub-question of how the orchestrator is built.

## Comments

_(none yet)_
