# Todo — concrete next actions

Grouped by area. Moe keeps this current; check things off or tell Moe.

## Sandcastle (brilliant-apps)

- [ ] Run `claude setup-token`; paste into `~/code/brilliant-apps/.sandcastle/.env` after `CLAUDE_CODE_OAUTH_TOKEN=`.
- [ ] Review `~/code/brilliant-apps/.sandcastle/prompt.md` (the RALPH loop) + the 3 knobs in `main.mts` (model, issues/run, branch strategy).
- [ ] Commit branch `feat/sandcastle-afk-runner` (also has the new `.scratch/infra/` + `.scratch/ai-tooling/` issue files on it — may want those moved to `dev`).
- [ ] First real run: make a `Sandcastle`-labelled GitHub issue, then `pnpm sandcastle`.

## Vercel envs (brilliant-apps)

- [ ] Pick a low-traffic window (Adrian not demoing on `dev-`).
- [ ] Create `staging` branch off `main`.
- [ ] New Vercel project `dev-brilliant-apps`, production branch = `dev`.
- [ ] On `brilliant-apps` project: remove `dev-brilliant-apps.vercel.app` domain; add `staging-brilliant-apps.vercel.app` assigned to `staging`.
- [ ] Stytch allowlist: add `staging-brilliant-apps.vercel.app`; confirm `localhost` + `dev-` + prod present.
- [ ] Update `~/code/brilliant-apps/CLAUDE.md` + `AGENTS.md` with the dev→staging→main ladder + promotion flow.
- [ ] Tell Adrian: bookmark `staging-`, ignore `dev-`.

## Second brain / PIM

- [ ] Decide: do a grill-me session on the second-brain build (36 questions queued in the KB).
- [ ] Decide the runtime: opencode / pi (vendor-agnostic) vs Claude Code + Routines (low-effort, locked-in).
- [ ] Then: PRD → issues → build. Migration sub-tracks: Drafts export+instrument; ChatGPT export ingest.

## Floorplan app

- [ ] `/triage` the 11 issues in `~/code/floorplan/.scratch/v1/` (or just start 001 — no blockers).
- [ ] Sanity-check the proposed ~25-type starter library + clearance numbers when ticket 006 hits a PR (PRD §7).
- [ ] Decide repo name (`floorplan` is a placeholder).

## brilliant-apps backlog

- [ ] Triage `~/code/brilliant-apps/.scratch/ai-tooling/001-better-document-upload-parsing.md` — pin down which app(s)/flows, what "better" means.
- [ ] Triage `~/code/brilliant-apps/.scratch/ai-tooling/002-add-websearch-tool.md` — pick provider/mechanism, where it's exposed, guardrails.

## Done recently (2026-05-11)

- Sandcastle scaffolded into brilliant-apps; Docker image `sandcastle:brilliant-apps` built.
- Vercel 3-tier env plan designed + written up (`brilliant-apps/.scratch/infra/001`).
- Second-brain research: 4 agents → KB at `hey-moe/docs/research/2026-05-11-obsidian-second-brain-kb.md`.
- Floorplan: grill-me → PRD (`~/code/floorplan/docs/PRD.md`) → 11 issues + backlog.
- 3 issues filed to brilliant-apps `.scratch/`.
