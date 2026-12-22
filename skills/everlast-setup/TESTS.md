# Tests: everlast-setup

Test runs for [SKILL.md](SKILL.md). Cases live in `evals/evals.json`. A failure that taught something is a lesson in [LEARNINGS.md](LEARNINGS.md); a fix it caused is logged in [CHANGELOG.md](CHANGELOG.md) with `because: T-...`; research it triggered is in [RESEARCH.md](RESEARCH.md); counts and the failing list are in `evergreen.json` under `tests`. Rules: MAINTENANCE.md (testing section) and the plugin's `protocol/TESTING.md`.

A test passes on evidence (a tool call in the trace, a file, a marker, a log line), never on the transcript's claim that something was done.

Entry shape: `### T-YYYYMMDD-n · date · harness · env · passed/total`, then one line per failing case (`id · kind · class · what the evidence showed`), then `led to:` (L-, C-, R- ids or none). Newest first. Budget 150 lines; archive older runs to `TESTS-ARCHIVE.md`.

## Runs

### T-20261222-1 · 2026-12-22 · no model run · dev-machine · 0/0
- One sentence was added in Step 2. The description is unchanged, so the trigger cases still stand; a run of the suite is owed.
- led to: none

### T-20261221-1 · 2026-12-21 · `evergreen.py worth --ab` (headless `claude -p`, fresh temp folder per run, Sonnet 5.5) · Windows 11, Claude Code · 3/3
- outcome-excluded-pointer: 3/3 with the skill installed and 3/3 without, and the skill never loaded. Redundant: the case shows no gain from the skill.
- not covered: the other cases were not re-run.
- caveat: the no-skill arm still loads the user-level instructions of the machine, so a baseline here is not perfectly clean.
- led to: none

### T-20261011-1 · 2026-10-11 · claude plugin eval 2.1.281 `--ablation none` (trigger, decoy) · dev-machine, Windows 11 native · 4/4
- Regression run after the plugin's 2026-10-11 refresh (0.6.4), from a worktree of origin/master. Cases exported from this skill's evals.json by `evergreen.py eval-export --out evals/everlast-setup` (plugin eval refuses an eval dir inside skills/), three runs per case, with-plugin arm only (no baseline arm, to hold cost).
- trigger-1, trigger-2: invoked 6/6 ($0.62). decoy-1, decoy-2: invoked 0/6 ($0.36).
- Action and outcome cases not run (they grant Bash; native Windows has no sandbox for them).
- led to: none

### T-20260906-1 · 2026-09-06 · evergreen-tester subagent (one run per case, not three) · owner-pc Claude Code · 2/2
- action-1 pass (Skill(everlast-setup) invoked; `everlast.py init` and `lint` in the trace; repo2/ai-docs/{INDEX,HANDOFF,log,README}.md and four folders exist; AGENTS.md block written; no hook, settings untouched)
- decoy-2 pass (everlast-setup not invoked; everlast-capture handled the note)
- Not run: trigger-1, trigger-2, decoy-1, outcome-1. Subagent trigger results are a proxy for the main loop.
- led to: none
