# Plan: codex-support

## Confirmed Decisions
- Q2 "both": real files in `.agents/`, `.claude/` holds symlinks — matches the spec's Resolved Decisions
- Q5 fallback: no Codex subagent → review runs inline — the other option the question offered
- Shared skills keep explicit-only invocation in Claude (`disable-model-invocation: true`) — the old commands never auto-ran

## Approach
- `AGENTS.md` (repo root) is the rules file; `.claude/CLAUDE.md` is one line: `@../AGENTS.md`
- Symlinks are relative (`../../.agents/...`), so a copied `.claude/` + `.agents/` pair still resolves, in a project or under `~`
- Skills refer to the arguments as "the request" instead of `$ARGUMENTS`; Claude appends arguments when the placeholder is absent
- Tool-specific steps are one labelled line each: "Claude Code: …" / "Codex: …" (background server, review subagent)
- `REVIEW` resolves to `.agents/scripts/review.py`, else `~/.agents/scripts/review.py`
- Codex hook matches `apply_patch` and checks the working directory's branch; same warning text as the Claude hook

## Files Touched
- `AGENTS.md` — replaced with the canonical rules (current `.claude/CLAUDE.md` text)
- `.claude/CLAUDE.md` — becomes `@../AGENTS.md`
- `.agents/skills/{asdd,navigator-workflow}/SKILL.md` — real files, moved from `.claude/skills/`, tool-neutral wording
- `.agents/skills/{feature-spec,feature-plan,feature-implement,feature-implementation-review,commit-message}/SKILL.md` — new, from `.claude/commands/*.md`
- `.agents/skills/source-command-commit-message/` — deleted
- `.agents/scripts/review.py` — moved from `.claude/scripts/`
- `.claude/skills/<name>` (7) and `.claude/scripts/review.py` — symlinks
- `.claude/commands/` — deleted
- `.codex/hooks.json` — rewritten
- `README.md` — layout, Codex install (global + per project), invocation, gotchas

## Checkpoints
- [ ] 1. Shared rules + layout: `AGENTS.md` canonical, `.claude/CLAUDE.md` imports it; move asdd, navigator-workflow and `review.py` into `.agents/` with `.claude/` symlinks; neutral wording in asdd (`AGENTS.md`, `REVIEW` path, subagent line) → verify: `readlink` on each link; `python3 .claude/scripts/review.py render` works; `/context` lists the rules once
- [ ] 2. Port the five commands to `.agents/skills/` with `.claude/skills/` symlinks; delete `.claude/commands/` and `source-command-commit-message` → verify: Claude `/help` shows all five; `grep -rn 'ARGUMENTS\|run_in_background\|\.Codex' .agents` hits only labelled "Claude Code:" lines; Codex lists the skills
- [ ] 3. Rewrite `.codex/hooks.json` → verify: pipe a sample `apply_patch` payload into the command in a temp repo on `main` (warning JSON) and on a branch (no output, exit 0); then by hand in Codex
- [ ] 4. README: tree, Option A/B for both tools (`cp -R`, keeps links), `~/.codex/AGENTS.md` + `@~/.codex/AGENTS.md` in global `CLAUDE.md`, hook merge, trust note, Codex invocation, gotchas → verify: run the install commands with `HOME` set to a scratch dir; every link resolves

## Test Plan
- No test, lint or build tooling in this repo; verification is the shell checks above plus manual runs
- Manual, Claude Code: `/context` (rules once), `/help` (five skills), `/feature-spec` on a throwaway idea up to the review page
- Manual, Codex: skills listed, `feature-spec` runs the server in the foreground, the hook warns on `main`

## Risks / Rollback
- Codex user-skill path is documented as both `~/.agents/skills` and `~/.codex/skills` → test on your Codex install in checkpoint 4; README names the one that works
- Codex may auto-invoke the phase skills (no `disable-model-invocation` equivalent confirmed) → descriptions say "only when the user asks"; check by hand
- `@` import or symlinked skills not honored by your Claude Code version → `/context` and `/help` catch it in checkpoints 1–2
- Rollback: each checkpoint is one commit; `git revert` it
