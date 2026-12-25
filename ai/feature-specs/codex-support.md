# Feature Spec: codex-support

## Summary
Make the template work in both Claude Code and OpenAI Codex from one shared source, so a change to a rule or skill is made once.

## Requirements
- `AGENTS.md` is the canonical behavioral rules file; `.claude/CLAUDE.md` holds only `@AGENTS.md` (plus any Claude-only lines)
- Each skill (asdd, navigator-workflow, feature-spec, feature-plan, feature-implement, feature-implementation-review, commit-message) exists as one file; the other tool reaches it through a symlink
- Shared skill text is tool-neutral: no `$ARGUMENTS`, `run_in_background`, Agent tool or `CLAUDE.md` wording that only one tool understands
- Where a step really differs by tool (background server, review subagent), the skill says what to do in each
- `review.py` resolves to one real file from both tools; the `.Codex/` path bug is gone
- `.codex/hooks.json` warns on `apply_patch` edits on `main`/`master`, checking the branch of the working directory
- `.claude/settings.json` hook is unchanged
- README covers installing for Codex (global and per project) next to Claude Code
- The auto-converted files (`AGENTS.md`, `.agents/`, `.codex/`) are replaced, not kept alongside

## Non-Goals
- Windows support for the symlinks
- Changing what any phase does, or `review.py` behavior
- Tools other than Claude Code and Codex

## Edge Cases
- Codex project not trusted → project `.codex/hooks.json` doesn't load; README says so
- Edit made outside a git repo → hook prints nothing, exits 0
- Existing `~/.codex/AGENTS.md` or `~/.claude/CLAUDE.md` at install → README says merge, not overwrite
- Symlinked skill copied by `cp` without `-L`/`-a` → README's install commands keep it working

## Acceptance Criteria
- `/context` in Claude Code lists the rules from `AGENTS.md` once, not twice
- Claude Code `/help` still shows the five commands; Codex lists the same skills
- Editing a shared skill once changes it in both tools (`readlink` confirms one target)
- Codex hook warns on `main` and is silent on a feature branch, tested by hand
- `grep -r '\.Codex' .` finds nothing

## Resolved Decisions
- The five commands become skills in both tools; `.claude/commands/` is removed — Claude Code runs user-invocable skills as `/name`, so one skills folder serves both
- Real skill files live in `.agents/skills/`; `.claude/skills/` exists too, holding only symlinks to them — `.agents/` is tool-neutral
- `review.py` lives in `.agents/scripts/`; `.claude/scripts/review.py` is a symlink to it
- In Codex, `serve --once` runs in the foreground, so the session waits for Save
- On Codex, `/feature-implementation-review` uses a subagent if one is available, otherwise runs inline in the session
