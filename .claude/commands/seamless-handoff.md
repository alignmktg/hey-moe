---
description: Compaction-safe session wrap — asks what you want, then writes a handoff doc whose last section is the resume prompt
argument-hint: "[trailing free text — the next session's first instruction]"
disable-model-invocation: true
---

Compaction-safe session wrap. The durable cross-session memory is the repo: the issue tracker (per `docs/agents/issue-tracker.md`) for in-flight work, `docs/handoff/<timestamp>-<slug>.md` for the session wrap. The handoff doc's last section IS the resume prompt — no separate resume block, because chat scrollback gets compacted and a file does not.

Flow: quick read-only state sync → ask the user 2-3 multiple-choice questions → execute per their answers (reconcile tracker issues, sweep `.scratch/moe/`, write the handoff doc).

## ALWAYS print this usage hint as the FIRST line of output, every invocation

```
seamless-handoff [trailing free text]
flow: state sync → ask you 2-3 questions → reconcile tracker issues + sweep .scratch/moe/ (if present) + write handoff doc, per your answers
```

Print verbatim before any other output, including state sync.

## Argument parsing

Parse from `$ARGUMENTS`:

| Input                | Effect                                                                                                                                                                      |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| _trailing free text_ | The next session's first instruction. When present, skip the "next task" question — this text IS the answer — and inline it verbatim under USER CONTEXT in the handoff doc. |

No other flags. The command asks what the user wants in Step 2 rather than taking flags.

## Ground rules (always apply)

- **One throat to choke.** No parallel agents for any step. All work in the main thread.
- **Truth order:** filesystem > git > this command > prior memory. Verify before asserting. Memories older than ~7 days are stale by default — re-derive from current state.
- **The handoff doc is the artifact.** Chat output is ephemeral. Put the load-bearing detail in the file.
- **Bias toward most-recent planning + go-forward actions.** Older history compresses; current state stays full-resolution.
- **Repo-qualify everything.** Full clickable URLs for PRs. Cite tracker issues per the repo's convention (GitHub: `<org>/<repo>#N` + URL; local markdown: absolute file path). For Linear, issue key + full URL.
- **The repo's `docs/agents/issue-tracker.md` owns the tracker** — where issues live, how to read/update them, and post-creation conventions. No doc → ask before mutating any issue.
- **No emojis.**
- **No Linear writes.** This command does not touch Linear. If work shipped or hit a milestone, it flags that in the chat echo (one line) so the user can decide — it does not post.

## Step 1 — State sync (always run, read-only — no mutations yet)

Establish ground truth before asking anything:

1. `git status` · `git log --oneline -10` · `git worktree list`
2. `gh pr list --author @me --state open --json number,url,title,baseRefName,state` — capture URLs + states for any PR touched this session.
3. Dev server: detect any local dev server still running (e.g. `lsof -iTCP -sTCP:LISTEN -n -P | grep -i -E 'node|vite|next'` or check the port the repo's `dev` script uses). Record port + owning PID, or "not running". Don't assume a hardcoded port.
4. Latest handoff: `ls -t docs/handoff/*.md 2>/dev/null | head -1`, then read it. Run its §0 validity check before treating any claim in it as live.
5. Scan tracker issues touched or referenced this session (per the tracker doc — GitHub: `gh issue view` each; local markdown: read the files) — note any whose status/labels or comment log has drifted from what actually happened. Don't fix yet; just count.

Print a short state summary to the user: branch state, open PRs, dev-server status, # of tracker issues that look stale, whether a `.scratch/moe/` desk exists.

## Step 2 — Ask the user what they want

Use AskUserQuestion with 2-3 questions, with options shaped by what Step 1 found:

1. **Wrap depth** (header: "Depth"):
   - "Full wrap" — reconcile tracker issues, sweep `.scratch/moe/` if present, write the handoff doc. _(Recommended — list first.)_
   - "Handoff doc only" — write the doc; skip the tracker reconcile and the desk sweep.
   - "State summary only" — print the Step 1 summary; write nothing, change nothing.
   - (Custom is auto-offered.)

2. **Next session's first task** (header: "Next task") — _skip this question entirely if trailing free text was passed; that text is the answer_:
   - "Continue <name the most recent thread>" — _(Recommended — list first.)_
   - "You decide" — act as project lead; recommend the best next actions in the handoff doc.
   - "Pick from the open tracker issues" — choose the highest-priority ready/untriaged issue and make that the next task.
   - (Custom is auto-offered — the user types the task.)

3. **Conditional third question** — only ask if Step 1 surfaced something that needs a call, e.g.:
   - If ≥1 tracker issue drifted: "Reconcile the N stale tracker issues?" → Yes / No / Show me which first.
   - Else if >1 worktree has uncommitted work: "Which worktree's state matters to the next session?" → list them.
   - If nothing needs a call, ask only the first two questions.

Honor the answers in Step 3. If the user picked "State summary only", stop after Step 2 — done.

## Step 3 — Execute per the answers

Run only the parts the user chose:

- **Reconcile tracker issues** (if "Full wrap" or the conditional yes): for each drifted issue, update status to match reality and append a dated progress comment — via the tracker's own interface (GitHub: `gh issue edit`/`comment`/`close`, applying the repo's label vocabulary; local markdown: flip the `status:` frontmatter and append under `## Comments`). Do NOT create new issues unless the user asked — discovered tangents go in the handoff doc's TANGENTS section.
- **Sweep `.scratch/moe/`** (if "Full wrap" AND the directory exists): read `inbox.md`; file each item into `priorities.md` (big rocks) or `todo.md` (concrete next actions, grouped by area); remove filed items from `inbox.md`. Anything ambiguous: leave it in `inbox.md` with a one-line note. Touch `priorities.md` / `todo.md` only where something changed. Skip silently if the directory doesn't exist.
- **Write the handoff doc** (if "Full wrap" or "Handoff doc only"):
  1. Timestamp from `date "+%Y-%m-%d-%H%M"`. Slug ≤6 kebab-case words. Path: `docs/handoff/<timestamp>-<slug>.md` (create `docs/handoff/` if needed).
  2. If `docs/handoff/_template.md` exists, follow its structure exactly — it's the contract. Otherwise use the structure below.
  3. **§0 validity check is non-negotiable.** Every claim that can rot — commit shas, PR state, branch ahead/behind, dev-server port, tracker issue statuses, plan-doc state — gets a runnable check the next session can execute to confirm it's still true.
  4. **The doc's LAST section is RESUME** — written so the next session can consume it cold after `/clear` or compaction.
  5. If a plan/spec doc exists and its status moved this session (e.g. `docs/specs/*.md`, `~/.claude/plans/*.md`), update it.

### Built-in handoff doc structure (use when `docs/handoff/_template.md` is absent)

```
# Handoff — <slug> — <timestamp>

## 0. Validity check (run this first, before trusting anything below)
- <claim> → `<command>` → expect <result>
- <claim> → `<command>` → expect <result>
(cover: branch state, each cited PR's state, dev-server port, key tracker issue statuses, any plan-doc state)

## 1. What happened this session
- <bullets, most recent first>

## 2. Current state
- Branch: <name> — <ahead/behind which remote>
- Worktrees: <list if more than one matters>
- PR(s): <full URL — state — base branch>
- Dev server: <port + PID, or "not running">
- Tracker issues touched: <issue ref/link — current status>
- Uncommitted: <one-line summary, or "clean">

## 3. RESUME — next session reads this cold

ON-START (run in order, don't skip):
1. Re-run §0 validity check. Wherever live state disagrees with this doc, live state wins.
2. `git fetch origin && git status && git log --oneline -10`
3. `gh pr view <#>` for each PR cited above.
4. Dev-server port check (see §2).
5. Fetch the tracker issues cited in §2 (e.g. `gh issue view <N> --comments`).

NEXT TASK:
<from the user's Step 2 answer or the trailing free text — with a concrete first action. If "You decide" was chosen, recommend best next actions here.>

CONVENTIONS (project-specific, non-negotiable):
- <pull from CLAUDE.md and any relevant feedback memories>

GOTCHAS hit this session:
- <traps the next session should know about, or "none">

DO-NOTS:
- <list, or "none beyond standard">

TANGENTS TO CAPTURE (discovered, not yet an issue file):
- <path-worthy ideas, or "none">

USER CONTEXT (verbatim trailing text from the /seamless-handoff invocation):
<text, or "none">

BEFORE ENDING THE NEXT SESSION:
- Update any plan/spec doc if status moved.
- Run /seamless-handoff so the chain self-perpetuates.
```

## Step 4 — Echo to chat (always, last)

Short block, no ceremony:

- `Handoff: <absolute path to the doc just written>` — or "No doc written (state summary only)" if that's what was chosen.
- One-line state summary: branch · open PR URLs+states · dev-server status.
- **Only if something shipped or hit a milestone this session:** one line — "Shipped/milestoned this session: <list>." Omit this line entirely otherwise.

## Post-compaction directive

If the user provided trailing free text, treat it as an explicit next-session instruction: skip the "next task" question and inline the text verbatim under USER CONTEXT in the handoff doc's RESUME section.

If no trailing text and the user picked "Continue the most recent thread", the NEXT TASK is the most recent thing discussed this session. If they picked "You decide" — or nothing meaningful was discussed — act as project leader and recommend the best next actions in the NEXT TASK section.

## What this command does NOT do

- Does NOT touch Linear (no status flips, no comments, no project updates) — it only flags ship/milestone candidates in the chat echo.
- Does NOT push to git, force-push, or merge PRs.
- Does NOT spawn parallel agents.
- Does NOT modify CLAUDE.md, MEMORY.md, or settings files.
- Does NOT delete prior handoffs (chronological sort handles "latest").
- Does NOT create new tracker issues unless the user asked — discovered tangents go in the handoff doc's TANGENTS section.

---

`$ARGUMENTS`
