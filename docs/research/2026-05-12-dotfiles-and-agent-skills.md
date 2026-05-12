# Managing config & AI-agent setup across tools — research + recommendation

**Date:** 2026-05-12
**Status:** recommendation; awaiting go/no-go
**Scope:** how Matt should manage his dotfiles repo and his AI-agent skills/plugins across Claude Code, OpenAI Codex CLI, Cursor, and OpenCode — given the current symlink-farm setup that just broke.

---

## TL;DR

Four AI coding tools, each wanting its own settings folder. Today everything lives in one git repo wired to the tools with symlinks — but the repo also commits symlinks that point _outside_ itself, which is fragile and just broke (a `npx skills` install wrote a bad relative symlink). The fix: keep **your own** stuff in the repo as real files, treat **other people's** skills as a pinned shopping list (not copies), and use a real config-manager so a fresh laptop rebuilds itself.

## Jargon decoder

- **Dotfiles** — personal settings files (`.zshrc`, `.gitconfig`, `~/.claude/...`). "Dotfiles repo" = a git repo holding them so they're versioned and portable.
- **Dotfiles manager** — a tool that copies/links those files into the right places on each machine. **chezmoi** (popular; handles per-machine differences + secrets + a first-run bootstrap script), **GNU Stow** (dumb-but-simple symlink-maker — what Matt effectively uses now), **yadm**, **bare git repo**, **Nix/home-manager** (heavyweight, fully reproducible, steep curve).
- **Symlink** — a shortcut file. Tiny; its only content is "I point at _that_ path." Git stores the shortcut, not what it points to.
- **Agent skill** — a folder with a `SKILL.md`: a reusable instruction packet an AI tool loads on demand (e.g. "handoff", "grill-me"). Open standard at `agentskills.io` — the same skill works across many tools.
- **Plugin / marketplace** — Claude Code's heavier packaging: a bundle (skills + commands + hooks) with a real version number, installed from a "marketplace" (a GitHub repo listing plugins). The exact set can be pinned in `settings.json`.
- **`AGENTS.md` / `CLAUDE.md`** — a plain-text "how to work in this project" file. `AGENTS.md` is the cross-tool standard; Claude Code uses `CLAUDE.md` (people symlink one to the other).
- **`npx skills`** — a CLI (`npx skills add owner/repo`) that grabs a skill from GitHub and drops it into every AI tool's skills folder via symlinks. Convenient; it's the symlink-farm model that broke.
- **Manifest / lockfile** — a small file listing "which packages, which versions" — lets a new machine reinstall the same set. The `skills` tool _has_ a lockfile but **can't yet reinstall from it** (open issue `vercel-labs/skills#549`).
- **Vendoring** — committing a _copy_ of someone else's code into your repo (vs. referencing it). Generally avoided, but honest and reproducible when the alternative (a working manifest) isn't ready.

## The four tools at a glance

| Tool                        | Settings live in                        | Has "skills"?                     | Plugins / marketplace?                                                                         | Reads `AGENTS.md`?                                      |
| --------------------------- | --------------------------------------- | --------------------------------- | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| **Claude Code**             | `~/.claude/` (+ `.claude/` per project) | Yes (`SKILL.md` folders)          | **Yes — most mature**, pinnable in `settings.json` (`extraKnownMarketplaces`/`enabledPlugins`) | No (uses `CLAUDE.md`; symlink it)                       |
| **Codex CLI** (OpenAI)      | `~/.codex/` (+ `AGENTS.md`)             | Yes (same `SKILL.md` standard)    | Yes — newer (`/plugins`, `/apps`)                                                              | **Yes, natively**                                       |
| **Cursor**                  | `.cursor/rules/` per project            | Yes (added Cursor 2.4, late 2025) | Not yet (open feature request)                                                                 | **Yes, natively**                                       |
| **OpenCode** (sst/opencode) | `~/.config/opencode/` (+ `AGENTS.md`)   | Yes (`skills/` dir)               | Yes (`plugins/` dir; npm-loaded plugins)                                                       | **Yes, natively** (falls back to `~/.claude/CLAUDE.md`) |

All four now share the same skill format; three of four read `AGENTS.md` — only Claude Code is the odd one out.

`npx skills` bridges them by auto-detecting installed agents and writing a `SKILL.md` folder into each tool's skills dir (symlink by default, `--copy` optional). It does **not** wire up `AGENTS.md` or Claude Code _plugins_ — only the skills layer.

---

## Diagram 1 — Out of the box (no customization, nothing shared)

```
HOME (~)
├── .claude/            Claude Code   — CLAUDE.md, settings.json, skills/, commands/
├── .codex/             Codex CLI     — config.toml          (reads AGENTS.md in a project)
├── .cursor/            Cursor        — rules/, skills/
└── .config/opencode/   OpenCode      — opencode.json, agents/, skills/, plugins/

   Four islands. Nothing shared. Nothing under version control.
   Reinstall = set each one up again by hand.
```

## Diagram 2 — Current setup (Matt's)

```
~/dotfiles   (git repo, Stow-style)
└── claude/
    ├── CLAUDE.md
    ├── commands/   ───────────── symlinked ──────────────┐
    └── skills/                                            │
        ├── pocock-loop/   ← your skill   (real files ✓ in git)
        ├── zz-*/          ← your skills  (real files ✓ in git)
        ├── handoff   ─┐                                   │
        ├── grill-me  ─┤  these are symlinks → ~/.agents   │
        └── ...      ──┘  (committed, but point OUTSIDE the repo)
                                                           │
~/.agents/skills/   ← where `npx skills` actually installs │  (NOT in git)
   handoff/  grill-me/  to-prd/ ...  (real skill files)    │
   zz-* ──── symlinks back → ~/dotfiles/claude/skills/zz-* │
                                                           ▼
~/.claude/skills   ── symlink ─→ ~/dotfiles/claude/skills
~/.claude/commands ── symlink ─→ ~/dotfiles/claude/commands

Problems:
 • Git commits shortcuts to ~/.agents — a folder that isn't in the repo.
 • The installer wrote one shortcut with a bad relative path → it broke.
 • Only Claude Code is wired up. Codex / Cursor / OpenCode aren't connected.
 • A fresh laptop: shortcuts dangle until you re-run a pile of installs from memory.
```

## Diagram 3 — Proposed setup

```
~/dotfiles   (one source of truth, managed by chezmoi)
├── AGENTS.md                       ← the shared "how to work here" file
├── claude/
│   ├── settings.json               ← PINS the plugin marketplaces + plugins  ★
│   ├── CLAUDE.md  ── symlink ─→ ../AGENTS.md
│   └── skills/
│       ├── pocock-loop/            ← YOUR skills: real files, versioned ✓
│       └── zz-*/                   ← YOUR skills: real files, versioned ✓
├── codex/config.toml
├── config/opencode/opencode.json
└── bootstrap.sh                    ← runs on a new machine: installs the
                                      third-party skills/plugins from the list ★

        │  chezmoi apply  (copies/links into place)
        ▼
~/.claude/   ~/.codex/   ~/.config/opencode/   ~/.cursor/   ← rebuilt from dotfiles

Third-party skills (handoff, grill-me, anything from mattpocock/skills, etc.)
   → NOT copied into the repo. They're a pinned list:
       • Claude Code: pinned in settings.json (real versions)  ← best
       • Others: re-installed by bootstrap.sh via `npx skills`
   → Reinstalls identically on any machine.

Result:
 • Your stuff = versioned source.   Their stuff = a pinned dependency.
 • One AGENTS.md feeds Codex/Cursor/OpenCode; symlinked for Claude.
 • New laptop: clone dotfiles → `chezmoi apply` → `bootstrap.sh` → done.
```

---

## What's wrong today

1. **Committing shortcuts that point outside the repo.** Clone it elsewhere and they dangle. The "commit `node_modules`" mistake — copies of dependencies don't belong in your repo.
2. **The symlink farm is brittle.** One bad relative path from an installer = breakage. Already happened.
3. **Only Claude is set up.** Codex, Cursor, OpenCode share the same skill format and all read `AGENTS.md` — that leverage is unused.

## Recommendation (priority order)

1. **Adopt chezmoi** for the dotfiles repo — per-tool folders, machine differences, first-run bootstrap script.
2. **Third-party skills → stop vendoring shortcuts.** Claude Code: use **plugins pinned in `settings.json`** (real versions, Anthropic-supported). Others: list them in the bootstrap script that runs `npx skills`.
3. **Your own skills** (`zz-*`, `pocock-loop`) → keep as **real files in the repo**, managed by chezmoi. Your source, not a dependency.
4. **Use one `AGENTS.md`** as the shared context file; symlink `CLAUDE.md` to it. Codex/Cursor/OpenCode read it for free.
5. **Don't** build the "manifest + auto-restore" flow for `npx skills` yet — the reinstall-from-lockfile command isn't shipped. Revisit when `vercel-labs/skills#549` lands.

## Caveat

The agent-skills ecosystem is young and moving fast (the `skills` lockfile, npm-as-registry proposals, Cursor's "agent plugins" — all in flux). Don't over-engineer; the chezmoi + pinned-plugins move is safe and reversible.

## Sources

- chezmoi: https://www.chezmoi.io/ · comparison: https://www.chezmoi.io/comparison-table/ · dotfiles utilities: https://dotfiles.github.io/utilities/
- `npx skills` (vercel-labs): https://github.com/vercel-labs/skills · npm: https://www.npmjs.com/package/skills · `skills install` issue: https://github.com/vercel-labs/skills/issues/549 · agent-skills spec: https://agentskills.io
- Claude Code plugins: https://code.claude.com/docs/en/plugins · discover/install: https://code.claude.com/docs/en/discover-plugins · official marketplace: https://github.com/anthropics/claude-plugins-official
- Codex CLI: https://developers.openai.com/codex/skills · AGENTS.md: https://developers.openai.com/codex/guides/agents-md · config: https://developers.openai.com/codex/config-reference
- Cursor: https://cursor.com/docs/rules · 2.4 changelog (Subagents, Skills): https://cursor.com/changelog/2-4
- OpenCode: https://opencode.ai/docs/rules/ · https://opencode.ai/docs/config/ · https://opencode.ai/docs/commands/
- Vercel KB — Agent Skills: https://vercel.com/kb/guide/agent-skills-creating-installing-and-sharing-reusable-agent-context
- antfu/skills-npm proposal: https://github.com/antfu/skills-npm/blob/main/PROPOSAL.md · pixi/skills argument: https://pavel.pink/blog/pixi-skills/
