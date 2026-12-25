# AI Spec Driven Development (ASDD) — Workflow Template

Canonical copy of my ASDD commands + skills, for both Claude Code and OpenAI
Codex from one shared source. Install globally so every project gets them, or
copy the template into a single project's root when that project needs its own
variant (see below).

## What's in here

```
AGENTS.md                    # behavioral guidelines — how code gets written (the real file)
.agents/                     # shared by both tools — the real files live here
├── skills/
│   ├── asdd/                # phase structure + principles
│   ├── feature-spec/        # Phase 0 + 1 — orient, then write a spec
│   ├── feature-plan/        # Phase 2 — research, then write a plan
│   ├── feature-implement/   # Phases 3-6 — build it, one checkpoint at a time
│   ├── feature-implementation-review/ # optional — review the whole feature diff
│   ├── commit-message/      # Phase 7 — commit message, summary, PR description
│   └── navigator-workflow/  # pair programming, tests-first
└── scripts/review.py        # renders spec/plan as an HTML review page, saves answers
.claude/                     # Claude Code
├── CLAUDE.md                # one line: @../AGENTS.md
├── settings.json            # PreToolUse hook — warns on edits to main/master
├── skills/<name>            # symlinks → ../../.agents/skills/<name>
└── scripts/review.py        # symlink → ../../.agents/scripts/review.py
.codex/                      # Codex
└── hooks.json               # PreToolUse hook — same warning, for apply_patch
```

Every skill and rule exists once. Claude Code reaches the shared files through
relative symlinks, so editing `.agents/skills/feature-spec/SKILL.md` changes it
in both tools. Each skill is a phase command: `/feature-spec` in Claude Code,
and the `feature-spec` skill in Codex. Where a step really differs by tool —
the background review server, the review subagent — the skill has one labelled
line for each.

Four layers, each answering a different question:

| Layer | Question | Loads |
| --- | --- | --- |
| `AGENTS.md` | *How* should code be written? | every session |
| `skills/asdd/SKILL.md` | *What order*, and which gates? | when a command runs |
| `skills/<command>/SKILL.md` | What do I do *right now*? | when you run the command |
| `settings.json` / `hooks.json` | What fires *no matter what*? | registered at startup |

The first three are context — the agent reads them and follows them, but
nothing forces compliance. The hooks are the only deterministic layer: they run
as shell commands at fixed points regardless of what the agent decides. Each
tool has one `PreToolUse` hook — on `Edit`/`Write`/`NotebookEdit` in Claude
Code, on `apply_patch` in Codex — that checks the current branch and warns when
it's `main` or `master`. It **warns, it does not block** — it exits 0 and
injects a message. A backstop for the branch rule in `SKILL.md`, not a
replacement for it.

`.claude/CLAUDE.md` is a supported project memory location, equivalent to a
root `CLAUDE.md`. It holds only `@../AGENTS.md`, which imports the shared rules,
so Claude Code and Codex read the same text.

`AGENTS.md` is adapted from
[andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills),
with its "loop independently" guidance reworked — running ahead autonomously is
exactly what ASDD's per-checkpoint stop exists to prevent.

## What loads when

Two different sequences run, and conflating them is what makes the file layout
confusing.

**At session start** — broadest scope first, all concatenated, none overriding:

```
~/.claude/CLAUDE.md        (if installed globally; imports ~/.codex/AGENTS.md)
  └─ ./CLAUDE.md and/or ./.claude/CLAUDE.md   ← behavioral rules, always in context
                                                (.claude/CLAUDE.md imports ./AGENTS.md)
     └─ ~/.claude/settings.json + ./.claude/settings.json
                                              ← hooks registered, not read as text
        └─ skill + command descriptions       ← names only; bodies load on demand
```

Codex follows the same shape: `~/.codex/AGENTS.md`, then the repo's
`AGENTS.md`, then `.codex/hooks.json`, then skill descriptions.

Command and skill *bodies* are not in context at startup. Claude knows
`/feature-spec` exists; it doesn't know what's in it until you run it. That's
deliberate — it keeps startup context small.

**During a feature** — each command pulls in what it needs:

```
/feature-spec <req>   → loads the asdd + feature-spec skills
                      → reads AGENTS.md context already in scope
                      → writes ai/feature-specs/<name>.md + .html
                      → starts the review server, prints the URL   ⏸ you

  you answer Open Questions on the page, then click Save
  Claude folds the answers into the markdown and re-renders the page

/feature-plan <name>  → re-reads the spec, promotes answers to
                        Resolved Decisions, researches the code
                      → writes ai/plans/<name>.md + .html
                      → starts the review server, prints the URL   ⏸ you

/feature-implement    → checks the branch (hook also fires on first edit)
                      → checkpoint 1 → verify → report → ⏸ you commit
                      → checkpoint 2 → verify → report → ⏸ you commit
                      → ... then docs, changelog, manual test steps

/commit-message       → reads the diff, drafts message + PR description
                      → you run the commit
```

The ⏸ marks are where Claude stops and you act: answering questions, running the
next command, and committing each checkpoint.

## The workflow

1. `/feature-spec <requirement>` → writes `ai/feature-specs/<name>.md`, parking
   any genuine ambiguity in **Open Questions** rather than guessing at it, and
   opens the review page. **Stop.**
2. On the review page, answer the Open Questions, then click Save. Claude folds
   the answers into the markdown under each question and re-renders the page.
3. `/feature-plan <name>` → promotes those answers to **Resolved Decisions** in
   the spec, then writes `ai/plans/<name>.md` and opens its review page. Refuses
   to plan while any question is unanswered. Running it is your go-ahead.
4. `/feature-implement <name>` → builds it **one checkpoint at a time**, stopping
   after each so you can commit before the next begins.
   - Optional: `/feature-implementation-review <name>` → reviews the whole feature
     diff against the spec, plan, and contract, and opens a review page of findings
     you mark `fix` or `skip`. It needs at least one ticked checkpoint, and it
     doesn't make any fixes. The review itself runs in a subagent on a higher-grade
     model (Opus), so your main session stays on its own, cheaper model. In
     Codex it uses a subagent if one is available, and otherwise runs inline.
5. Self-verify — tests, lint, build must be green (or explicitly note what
   tooling doesn't exist).
6. Update whatever docs the repo already has — a changelog entry if it keeps
   one, README/API docs if the change is user- or API-facing. If it has no
   README/API docs, ask whether to start one. Never create docs unasked.
7. Give manual test instructions.
8. `/commit-message` → commit message, summary, PR description.

Planning never starts on a spec with open questions, and implementation never
starts without a plan file. Running each command is your go-ahead.

**Git stays in your hands.** The workflow never creates, switches or deletes
branches and never commits — checkpoints are commit-sized units of work that get
handed to you with a message, not commits Claude runs. Before writing any code,
`/feature-implement` checks the branch: on `main` it stops and suggests a branch
name for you to create, and on a branch that looks unrelated to the plan it asks
first. `/commit-message` drafts; you commit.

## Where specs and plans live

Both commands write into an `ai/` directory at the project root:

```
ai/
├── feature-specs/<name>.md   # what and why, plus Open Questions → Resolved Decisions
└── plans/<name>.md           # how, files touched, checkpoints, test plan, risks
```

**Commit the `.md` files.** They're the durable record of what was decided and
why — the part that survives a lost session and explains the diff six months
later. Slugs match between the two directories, so a spec and its plan always
share a filename.

The `.html` review pages and `.answers.json` files are generated and local, so
`.gitignore` excludes them. Regenerate a page with `render` at any time.

## The review page

Specs and plans open as a simple HTML page with text boxes for Open Questions
and the checkpoints shown read-only. Start it from the spec or plan command, and it
runs on `127.0.0.1:8765` only. Nothing leaves the machine.

When you click **Save answers**, the server writes `<name>.answers.json` and
exits. Claude then runs `apply`, which writes the answers into the markdown and
re-renders the page. Answers are never kept only in the browser.

Running `review.py serve` by hand, outside a command, works the same way.
Requires Python 3 and no packages.

## Installing

Both tools install from the same files. `AGENTS.md` and `.agents/` are needed
either way; skip the Claude Code or Codex lines for a tool you don't use.

### Option A — globally (recommended)

Copy into your home folder, and every project on the machine gets the workflow
with no per-project setup:

```bash
# shared — both tools
mkdir -p ~/.agents/skills ~/.agents/scripts ~/.codex
cp -R .agents/skills/. ~/.agents/skills/
cp .agents/scripts/review.py ~/.agents/scripts/
cp AGENTS.md ~/.codex/AGENTS.md   # skip if you already have one — merge instead

# Claude Code
mkdir -p ~/.claude/skills ~/.claude/scripts
cp -R .claude/skills/. ~/.claude/skills/     # symlinks → ~/.agents/skills/<name>
cp -R .claude/scripts/. ~/.claude/scripts/   # symlink → ~/.agents/scripts/review.py
printf '@~/.codex/AGENTS.md\n' > ~/.claude/CLAUDE.md   # skip if you already have one — add the line instead

# settings.json merges, it does not copy — see below
cp ~/.claude/settings.json ~/.claude/settings.json.bak 2>/dev/null || echo '{}' > ~/.claude/settings.json.bak
jq -s '.[0] * .[1]' ~/.claude/settings.json.bak .claude/settings.json > ~/.claude/settings.json

# Codex — hooks.json merges the same way
cp ~/.codex/hooks.json ~/.codex/hooks.json.bak 2>/dev/null || echo '{}' > ~/.codex/hooks.json.bak
jq -s '.[0] * .[1]' ~/.codex/hooks.json.bak .codex/hooks.json > ~/.codex/hooks.json
```

**`cp -R` keeps the symlinks.** It copies each link as a link, and the links
are relative, so `~/.claude/skills/feature-spec` resolves to
`~/.agents/skills/feature-spec`. Editing the file under `~/.agents/` changes it
for both tools.

**`~/.claude/CLAUDE.md` imports the Codex rules file.** Both tools then read one
global copy of the rules, at `~/.codex/AGENTS.md`, which is where Codex looks
for it.

**Upgrading from the commands-based version.** Older installs put the phase
commands in `~/.claude/commands/` and real skill folders in `~/.claude/skills/`.
Remove them first, or the old copies shadow the new skills and `cp` can't put a
link where a folder already is:

```bash
rm ~/.claude/commands/{feature-spec,feature-plan,feature-implement,feature-implementation-review,commit-message}.md
rm -r ~/.claude/skills/asdd ~/.claude/skills/navigator-workflow ~/.claude/scripts/review.py
```

**`settings.json` merges rather than copies.** You almost certainly already
have a `~/.claude/settings.json` holding things like `model` and `tui`. A plain
`cp` replaces that file wholesale and those settings are gone — `cp` knows
nothing about JSON. `jq -s '.[0] * .[1]'` combines the two objects instead,
with the right-hand file winning on any shared key.

It reads from `.bak` rather than the live file because the shell creates the
`>` output file *before* `jq` runs, emptying the very file being read. The
`.bak` sidesteps that and doubles as your undo.

Installed globally, the branch hook fires in **every** repo on the machine,
including ones where working on `main` is deliberate. That is the intent: it
warns, it never blocks, so a wrong guess costs one line of output and a
question you can wave off. To scope it more tightly, drop the `jq` lines
above and copy the files into individual projects' `.claude/settings.json` and
`.codex/hooks.json` instead.

`~/.codex/AGENTS.md` (and `~/.claude/CLAUDE.md`, which imports it) is global
memory: it applies to every project on the machine, ASDD-driven or not. If you
already have one, merge rather than overwrite.

A project-local `.claude/` still takes precedence, so a project that outgrows
the generic version can override it without disturbing anything else.

**Codex skill folder.** Codex's docs name both `~/.agents/skills` and
`~/.codex/skills` as the personal skills folder. If Codex doesn't list the ASDD
skills, link them into the other one:

```bash
mkdir -p ~/.codex/skills && ln -s ~/.agents/skills/* ~/.codex/skills/
```

### Option B — per project

Copy the template into the project root instead. Use this when the project
needs a customized variant — multi-repo layouts being the main case.

```bash
cp -R AGENTS.md .agents .claude .codex /path/to/project/
```

Codex reads `AGENTS.md` directly; Claude Code reads `.claude/CLAUDE.md`, which
imports `../AGENTS.md`. If the project already has an `AGENTS.md` or a root
`CLAUDE.md`, merge the rules into its `AGENTS.md` rather than keeping two sets
of overlapping rules.

Codex loads a project's `.codex/hooks.json` only when it trusts the project. If
the branch warning never fires in Codex, check that the folder is trusted.

**Don't install both ways.** A global rules file and a project copy are both
loaded and concatenated, not overridden — you'd get the same rules twice. Pick
one scope.

## Setting up a new project

1. **Run `/init` first, before copying anything in.** It generates a root
   `CLAUDE.md` describing the project's *facts* — build commands, architecture,
   conventions it discovered. Doing this on a clean tree avoids any question
   about how `/init` reacts to an existing `.claude/CLAUDE.md`.
2. **Install per Option A or B above.** You now have two CLAUDE.md files, and
   that's fine — see below.
3. Tighten anything generic in `.agents/skills/asdd/SKILL.md` — if the project
   has real test/lint commands, name them explicitly in Self-Verify.
4. **Confirm what each verification command actually checks**, not what it looks
   like it checks. Bundler builds commonly strip types without checking them, so
   a green build is not a green typecheck. Write down which command covers what;
   a verification phase that quietly checks less than you think is worse than
   one you know is thin.
5. **If the project has more than one repo** (like fengshui-shifu's split
   API/UI), don't just copy this template as-is — it assumes a single repo.
   You'll need to add repo-targeting logic:
   - a "determine repo scope" step in the `feature-spec` and `feature-plan` skills
   - `ai/feature-specs/` and `ai/plans/` living inside *each* repo, not at a
     shared top level
   - the `commit-message` skill checking each repo independently via `git -C <repo>`
     instead of a bare `git diff`
   - See the fengshui-shifu project's `.claude/` for a worked multi-repo example.
6. Restart Claude Code and run `/help` to confirm `/feature-spec`,
   `/feature-plan`, `/feature-implement`, `/feature-implementation-review` and
   `/commit-message` all appear. In Codex, check that the same five skills are
   listed.

## Verifying what actually loaded

`CLAUDE.md` has no trigger — it loads unconditionally at session start, before
you type anything. That makes it easy to *assume* it loaded when it didn't.

**Run `/context`.** Loaded files are listed under **Memory files**. If
`.claude/CLAUDE.md` appears there, with `AGENTS.md` imported under it, it was
processed. If it doesn't, Claude
can't see it. That's the whole check — no configuration needed.

In fullscreen mode the per-item breakdown is collapsed to keep the grid
visible, so use `/context all` there to see the file list.

Worth running once after installing, and once after a `/compact` in a long
session. The docs promise a *project-root* `CLAUDE.md` is re-read and
re-injected after compaction, but don't say whether `.claude/CLAUDE.md` gets
the same treatment. If it disappears from `/context` after a compact, move the
file to the project root — behavioral rules silently dropping out of long
sessions is the worst time to lose them.

## Two CLAUDE.md files is the intended state

After `/init` plus an install you'll have both `./CLAUDE.md` and
`./.claude/CLAUDE.md`. Nothing breaks. Both are project scope, and Claude Code
concatenates discovered memory files rather than overriding one with the other.
Run `/context` to confirm — loaded files appear under **Memory files**.

They carry different content on purpose:

| File | Contains | Owned by |
| --- | --- | --- |
| `./CLAUDE.md` | project facts — build commands, architecture, layout | the project |
| `./.claude/CLAUDE.md` | `@../AGENTS.md` — imports the behavior rules: simplicity, surgical diffs, verifiable goals | this template |

**Don't merge them.** Merging looks tidier but destroys the ownership split:
`.claude/CLAUDE.md` is re-copyable whenever this template improves, while a
merged file makes every project a manual fork — the drift problem described
under Maintenance.

**Do watch for contradictions.** If two instructions conflict, Claude may pick
one arbitrarily. `/init` sometimes emits behavioral lines ("prefer X", "run
tests before committing") that overlap the template file. Skim its output once
and delete anything that restates or fights the behavioral rules.

## Naming gotchas (learned the hard way)

Behaviour notes are as of **August 2026** — re-test before trusting them on a
much newer Claude Code.

- **Don't name a command `/plan`** — it collided with a built-in. Use
  `/feature-plan` instead.
- **Skills auto-generate a matching slash command** from their folder name
  (`.claude/skills/asdd/` → `/asdd`). If the skill is meant as background
  reference material rather than something to run directly, set
  `user-invocable: false` in its frontmatter to keep it out of the `/` menu.
- **The phase commands are skills, not `.claude/commands/` files**, so both
  tools can share them. Each sets `disable-model-invocation: true`, so Claude
  Code runs it only when you type `/<name>`, as it did with commands. Codex
  has no confirmed equivalent; each description says to run only when asked.
- **A skill file sitting directly in `.claude/` (not in its own folder under
  `skills/`) won't be picked up at all.** `CLAUDE.md` is the exception:
  `.claude/CLAUDE.md` and `./CLAUDE.md` are both valid project memory
  locations. Confirm with `/context` — loaded files show under **Memory files**.
- **In Codex, run a phase by naming its skill** — pick it from the skills list
  (`$` or `/skills`), then give the same argument you'd give the Claude
  command.
- **Project `.claude/` doesn't inherit from parent directories.** If Claude Code
  is launched inside a subfolder, it reads that subfolder's `.claude/`, not one
  further up. Launch from wherever `.claude/` actually lives. This is separate
  from `~/.claude/`, which *does* apply everywhere — see Installing above.

## Maintenance

When the workflow itself improves (new phase, better template field, a sharper
principle), edit the files **here** first.

If you installed globally, re-run the copy commands in Option A and every
project picks up the change. If any projects hold local overrides, they've
forked deliberately — re-apply the improvement to each one by hand, and keep
the list short. Local copies are the ones that drift.
