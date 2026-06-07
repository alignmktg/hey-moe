# Priorities — as of 2026-05-11

Roughly ordered. Moe keeps this current.

1. **Sandcastle AFK runner — finish & adopt** (brilliant-apps). Scaffold + Docker image done. Left: `claude setup-token` → `.sandcastle/.env`; review `prompt.md` + `main.mts`; commit branch `feat/sandcastle-afk-runner`. Then it's usable.
2. **Vercel envs — dev / staging / prod restructure** (brilliant-apps). Interim 2-project setup (Hobby; Custom Environments when Pro lands). Unblocks pushing to `dev` without waiting on Adrian. Needs a low-traffic window for the domain swap + a Stytch allowlist update + telling Adrian. Issue: `brilliant-apps/.scratch/infra/001-three-tier-vercel-environments.md`.
3. **Second brain / PIM — build it.** Research done (KB: `../../docs/research/2026-05-11-obsidian-second-brain-kb.md`, 36 grill questions). Next: grill → PRD → build. Key fork to decide: runtime (vendor-agnostic opencode/pi vs Claude Code + Routines). This `.scratch/moe/` setup is the stopgap until it exists.
4. **Floorplan furniture planner — build it.** PRD + 11 tracer-bullet issues ready (`~/code/floorplan/.scratch/v1/`). Next: `/triage` or start ticket 001 (no blockers). AI floorplan parsing (ticket 004) is the priority feature. Decide if `floorplan` is the repo name.
5. **brilliant-apps backlog** — triage `ai-tooling/001` (better document upload/parsing) and `ai-tooling/002` (add WebSearch tool). Both `needs-triage`, scope TBD; both probably want a grill → PRD pass.

## Parked / waiting

- Adrian using `dev-` like prod — resolved by #2 once shipped.
- Repo names placeholder: `floorplan`, future PIM repo.
