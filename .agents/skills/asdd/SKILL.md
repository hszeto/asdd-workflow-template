---
name: asdd
description: AI Spec Driven Development workflow for this project. Use whenever the user invokes /feature-spec, /feature-plan, /feature-implement, or /commit-message, or asks to build a feature "the spec-driven way." Governs the phase structure — Orient, Feature Spec, Plan, Implement, Self-Verify, Docs & Changelog, Manual Test, Summary & Handoff.
user-invocable: false
---

# ASDD — AI Spec Driven Development

A spec-first workflow: nothing gets implemented without a spec whose open
questions are answered, and a plan written from it. Everything else follows
from that.

## Phase structure

0. **Orient** — read `AGENTS.md` (if present) and skim the existing codebase's
   conventions before writing anything. Don't assume patterns from memory;
   confirm them against the actual files. When researching external sites or
   competitors (e.g., design patterns, navigation), use browser automation to
   explore real implementations. Never create accounts, sign up, authenticate, or
   make purchases — use public pages only for research and reference.
1. **Feature Spec** → `ai/feature-specs/<name>.md`. Genuine ambiguity goes in
   **Open Questions** rather than being guessed at — don't invent acceptance
   criteria to fill a section. Stop. Running `/feature-plan` is the go-ahead.
2. **Plan** (via `/feature-plan`) → `ai/plans/<name>.md`. Open Questions must be
   answered first — on the review page or in the file — and are promoted to
   **Resolved Decisions** in the spec before planning begins. Never plan on
   assumed answers. Stop. Running `/feature-implement` is the go-ahead.
3. **Implement** (via `/feature-implement`) in checkpoints, **one at a time** —
   verify a checkpoint, report it with its commit message, then stop and wait
   for the user to commit before starting the next. Running checkpoints
   back-to-back leaves both sets of changes in one working tree and destroys the
   split. Pause on real ambiguity to ask rather than guess. Do not commit; see
   Principles.
3a. **Review (optional)** — via `/feature-implementation-review`, after
   Implement. Reviews the whole branch diff against the spec, plan, and contract,
   and opens a review page of findings. Never fixes code; accepted fixes go back
   through Implement as new checkpoints. Skip it for small changes. The review
   runs in a fresh-context subagent; the main session keeps its own model.
   - Claude Code: a subagent on a higher-grade model (Opus).
   - Codex: a subagent if one is available, otherwise inline in the session.
4. **Self-Verify** — run tests, linter, and build/typecheck. Confirm what each
   command actually verifies rather than what it appears to; bundlers commonly
   strip types without checking them, so a green build is not a green
   typecheck. Must be green before moving on. If any of these don't exist in
   this project, say so explicitly in the plan's Test Plan section rather than
   silently skipping verification.
5. **Docs & Changelog** — update docs that exist; never create one unasked.
   README/API docs get updated when the change is user- or API-facing. If the
   repo has none, ask whether to start one — "no" is a fine answer. A changelog
   gets an entry when the repo keeps one, and is skipped when it doesn't.
6. **Manual Test Instructions** — concrete, copy-pasteable steps to see the
   feature working.
7. **Summary & Handoff** — summary, and hand off to `/commit-message` for the
   actual commit message and PR description.

## Review page

Spec and plan files are reviewed in the browser, not in chat. The markdown is
the record; the page is the view. Resolve the script first: `REVIEW` is
`.agents/scripts/review.py` if this project has it, otherwise
`~/.agents/scripts/review.py`. It uses only the Python standard library.

1. **Render:** `python3 $REVIEW render ai/<dir>/<name>.md`
   writes the `.html` next to it.
2. **Serve:** run `python3 $REVIEW serve ai/<dir>/<name>.html --once`.
   Tell the user the URL (`http://127.0.0.1:8765/`) in one line. The command
   exits after the first save.
   - Claude Code: run it in the background (`run_in_background`); its exit
     notifies you.
   - Codex: run it in the foreground; the session waits until the user saves.
3. **Apply:** when the server exits, run `python3 $REVIEW apply
   ai/<dir>/<name>.md`. This writes answers into the markdown as
   `  - Answer: ...` lines under each question, deletes the answers file, and
   re-renders the page.
4. **Next round:** if there are still open questions, say so in one line and
   start step 2 again. Otherwise report what changed.

Answers are written under the question they answer, so the markdown stays the
single record. Don't edit the `.html` or `.answers.json` by hand.

## Principles

- **Write short.** Spec and plan files are working documents someone has to
  read and approve, not prose. Bullets over paragraphs, one line per bullet,
  no restating what an earlier section already said. A spec or plan that
  doesn't fit on one screen is a signal the feature should be split, not a
  reason to keep writing. Leave a section out rather than padding it.
- Planning never begins on a spec with open questions, and implementation never
  begins without a plan file.
- Status headers (e.g. "Status: Draft/Approved") are intentionally excluded
  from spec/plan files. Approval is the user running the next command.
  Resolved Decisions are not an exception: they record what was decided.
- **Git is hands-off.** Never create, switch, rename or delete branches, and
  never commit — no `git checkout`, `git checkout -b`, `git branch`,
  `git branch -d`, `git commit`, or `git push`. Reading state (`git status`,
  `git diff`, `git branch --show-current`) is fine. Work on whatever branch is
  already checked out. If on `main`, ask whether that is on purpose or a branch
  is wanted, and suggest a name — but let the user create it; agreeing a branch
  should exist is not permission to create it. Checkpoints are commit-sized
  units of work, not commits to run: report each as ready and hand over its
  message. The user runs every git write themselves.
- **Checkpoints bound scope, not just timing.** Every changed line in a
  checkpoint should trace to its plan entry. Don't improve adjacent code,
  reformat, or refactor what isn't broken along the way — that noise is what
  makes a checkpoint impossible to review or revert cleanly. See `AGENTS.md`
  for the full behavioral rules.
- A feature branch is worth preferring even when working solo, but creating it
  is the user's call — suggest it, don't run it.
- When exploring the codebase or researching an approach, do it dynamically
  at runtime (read the actual files) rather than relying on hardcoded
  assumptions about structure.
