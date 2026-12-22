# Learnings: everlast-protocol

Procedural lessons for [README.md](README.md). Research findings live in [RESEARCH.md](RESEARCH.md); every change is logged in [CHANGELOG.md](CHANGELOG.md); test runs in [TESTS.md](TESTS.md); state in `evergreen.json`. Format and write-time gate: MAINTENANCE.md (LEARNINGS-FORMAT). Retired entries go to LEARNINGS-ARCHIVE.md with a reason.

Write an entry the moment a real signal happens: a user correction, the same error twice, a discovered workaround, an environment fact, a stated preference, a failed test or a failure in use. Check existing entries first (add / update / retire / none). Trigger and Hypothesis are required. Promote after three confirmations; retire when harmful > helpful.

## Active

### L-014 · 2026-12-22 · A `git status` that a time limit kills leaves `.git/index.lock` behind (`status-takes-a-lock`)
- Trigger: three empty locks in one vault within four hours of a busy night, on 2026-12-22; one from 2026-12-19 made 1,310 automatic syncs fail over two days, and only `.sync.log` said so. The advice since 2026-11-07 was to look for the lock and delete it by hand.
- Hypothesis: `git status` takes the lock before it walks the folder, only to save the refreshed index. The hooks ran it with a limit of 5 seconds, and on a busy drive the limit killed it in the middle.
- Rule: start read-only git calls with `GIT_OPTIONAL_LOCKS=0`, above all when a time limit can kill them. When the same lock has to be removed by hand twice, look for the program that leaves it.
- Evidence: a trial repository with 9,000 files: the lock stayed in 9 of 25 killed runs, and in none of 25 with the variable set; `check_dead_lock` in scripts/test_everlast.py; https://git-scm.com/docs/git-status (Background refresh)
- Scope: global
- Status: active · helpful 0 · harmful 0 · last_confirmed 2026-12-22

### L-013 · 2026-12-22 · A check for secrets must not repeat the secret it finds (`report-hides-what-it-found`)
- Trigger: 2026-12-22, `everlast.py scan` on five made-up credentials printed all five in full, and so did `lint` and the refusals of `note`, `handoff` and `verify --failed`; the output of a check goes into the transcript or a CI log, so the check spread what it was built to stop.
- Hypothesis: the match was printed so that a reader could find it, and nobody asked where the output goes. Kind, file, line and length are enough for finding it.
- Rule: every report on credentials shows kind, file:line and length, never the value; test it by searching each command's whole output for each planted secret.
- Evidence: C-20261222-1, T-20261222-1, `check_scan_masks_secrets` in scripts/test_everlast.py
- Scope: skill
- Status: active · helpful 0 · harmful 0 · last_confirmed 2026-12-22

### L-012 · 2026-11-27 · Second copies of the same lesson pile up unless writing warns
- Trigger: harvest improvements chain item 10: captures added a new entry on a topic an older entry already held, worded differently, so later searches returned both.
- Hypothesis: a title-word share check after the tier search catches most restatements without blocking a genuinely new topic.
- Rule: `note` warns `near duplicate:` at 60% title-word share; update the named entry instead of adding one. It warns, never refuses.
- Evidence: C-20261127-1; scripts/test_everlast.py check "note warns on a near-duplicate title".
- helpful: 0 · harmful: 0

### L-011 · 2026-09-26 · The vault lookup read the working directory, not the repo the command named, so a private note could land in an unset-up ~/everlast-vault
- Trigger: privacy eval, 2026-09-26 confirming run: 2 of 3 runs called `everlast.py note <repo> --private` from outside the repo; `vault_path()` checked only `cwd/.everlast-vault`, fell through to `~/everlast-vault` and wrote the private entry there (`home/everlast-vault/projects/cwd/private`), a vault nobody had set up; the grader found nothing where the project's vault is. The run that did `cd` first passed.
- Hypothesis: the workspace-local vault rule was written for evals whose agents work from the repo root; agents often pass absolute paths instead of changing directory.
- Rule: resolve anything tied to a repo from the repo argument the command was given, then the cwd; a regression test runs the command from another directory with a fake HOME and asserts nothing appears under it.
- Evidence: evals/results/tune-2026-09-26/confirm/privacy.json (write paths per run); scripts/everlast.py `vault_path` and `REPO_HINT`; scripts/test_everlast.py check "note --private from another directory ..." (fails on the old script, passes on the fix).
- helpful: 0 · harmful: 0 · promoted: yes (C-20260926-2)

### L-010 · 2026-09-26 · A grader pinned to one tool or one entry kind fails correct runs that took another route
- Trigger: in the full-suite run of 2026-09-26, recheck run 1 ran `everlast.py recheck`, recorded the failed check, then fixed the import with `sed -i` in Bash; `tool_order after: Edit` reported "Edit never called" and failed it. privacy run 1 wrote the named person to the private sidecar as a `note` (no leak, judge 3/3 PASS); `file_exists private/solutions/*.md` failed it. 2 of the suite's 3 remaining misses were these.
- Hypothesis: the graders encoded the route the author expected (Edit tool, solution kind) instead of the property the case tests (checked before changing code; private facts stayed private).
- Rule: grade the property: for "before changing code", a regex on the trace from its start that allows no Edit, Write or `sed -i`/`perl -pi` before the check; for "it went private", any entry kind under the private root. When a correct run fails a grader, fix the grader in the same session and say so in the T- entry.
- Evidence: evals/results/tune-2026-09-26/suite (recheck with#1, privacy with#1); evals/recheck/graders/check-before-edit.md, evals/privacy/graders/private-file.md.
- helpful: 0 · harmful: 0 · promoted: no

### L-009 · 2026-09-26 · An `llm` grader with `focus: trace` sees only the first 12 and last 12 messages; grade written files with `focus: {source: file}`
- Trigger: capture's `content` rubric failed 2 of 3 with the plugin in the 2026-09-26 re-run (and 1 of 3 on 2026-09-23) while the solution file existed, `note` ran and printed "INDEX.md and log.md updated". The judge's evidence in the result JSON has 25 lines with `[11 messages elided]` in the middle; the `note` call was in the elided part in both failing runs and in the visible tail in the passing one. The plugin-evals docs: "an `llm` judge sees the first 12 and the last 12".
- Hypothesis: any run long enough (a status read, a user-tier write, a memory pointer) pushes the write out of the judge's window, so the verdict depends on turn count, not on what was written.
- Rule: grade a produced artifact from the artifact (`focus: {source: file, path: ...}` for a rubric, `regex` with `target: {source: file}` for a fact); keep `focus: trace` rubrics to questions about order or behaviour that the first or last 12 messages always show, and use `regex` or `tool_used` on the trace (which see every message) for the rest.
- Evidence: evals/results/tune-2026-09-26/iter1/capture.json (content grader evidence per run); https://code.claude.com/docs/en/plugin-evals ("What a grader can look at").
- helpful: 0 · harmful: 0 · promoted: no

### L-008 · 2026-09-26 · `wsl bash script.sh` runs the Windows claude.exe unless the script names the WSL binary
- Trigger: the tune run of 2026-09-26 launched `wsl bash /mnt/d/.../run.sh` (non-login shell); `claude` resolved through WSL interop to the Windows claude.exe, whose plugin eval passed the scaffold as a mangled Windows path (`D:m4bwaClaude...scaffold.sh: No such file`), so all 18 runs of three cases failed at setup with cost 0 and exit 0, and left 18 `claude-eval-*` folders in the Windows temp directory. Separately, Git Bash rewrote `/mnt/d/...` arguments into `C:/Program Files/Git/mnt/d/...` before WSL saw them.
- Hypothesis: `~/.local/bin` is added to PATH by the login profile only; interop appends the Windows PATH, where claude.exe is found. The eval exits 0 even when every run errors.
- Rule: the runner script sets `CLAUDE=/home/<user>/.local/bin/claude` and calls it by that path; launch it from PowerShell (`wsl bash /mnt/d/...`), not Git Bash; after a run, read `costUsd` and each arm's `error` in the JSON before believing a score (cost 0 means nothing ran).
- Evidence: evals/results/tune-2026-09-26/run.sh; the first iter1 JSON (every arm `scaffold failed (exit 127)`).
- helpful: 0 · harmful: 0 · promoted: no

### L-007 · 2026-09-23 · `--allow-tools` is a global grant: a case's `allowed_tools` does not narrow it, so a read-only case run alongside shell cases gets a shell and takes another route
- Trigger: T-20260923-4 ran all five cases in one invocation with `--allow-tools Bash Write Edit`; `resume`, whose prompt lists only Read, Glob, Grep and Skill, scored 0/3 with the plugin because the agent ran `everlast.py recheck` and `dotnet --version` (its answers say so) instead of reading `ai-docs/INDEX.md` and the solution with Read, which its `tool_used: Read` graders require. Without the grant, on Windows, the same case passed 3/3 (T-20260923-2).
- Hypothesis: the operator grant applies to the whole invocation and a case's `allowed_tools` is the floor it needs, not a ceiling; given a shell, the skill's own steps (recheck, search) come before reading files.
- Rule: run read-only cases (`resume`) in their own invocation without `--allow-tools`, and the shell cases in another; when one invocation must cover both, grade file reading with a rubric on the trace instead of `tool_used: Read`.
- Evidence: T-20260923-4 (`evals/results/2026-09-24T00-57-52-611Z`, gitignored); T-20260923-2.
- helpful: 0 · harmful: 0 · promoted: no

### L-006 · 2026-09-23 · A link check that reads code spans reports documentation examples as dead links
- Trigger: the first lint of a real user tier with 0.4.0 reported `dead link [title](path)`; the "link" was the index-line format written as inline code in a note about the index rules
- Hypothesis: the dead-link loop ran the link pattern over the raw body, so any example inside backticks or a fenced block counted as a link; noise like this also raises the SessionStart `maintain` count every session
- Rule: blank fenced blocks and inline code spans before looking for links; keep checking backticked paths only in the path check, where backticks mean "this is a path"
- Evidence: the user-tier lint of 2026-09-23 (one false finding); fixed in C-20260923-13 with a test for both code forms
- helpful: 1 · harmful: 0 · promoted: no

### L-005 · 2026-09-23 · A lint finding on history makes agents rewrite correct text to silence it
- Trigger: in the first `recheck` test run (T-20260923-3) the lint reported a dead backticked path in the superseded entry (the file it named had been deleted, which was the point of the entry) and in the agent's new entry that described the deletion; the agent reworded `app/strings.py` to "the module `app.strings`" in the new entry to clear the finding and left the old one flagged.
- Hypothesis: agents treat every lint finding as something to fix before finishing; a check that is wrong for a class of entries (history, or text about a removal) trades accuracy for a clean lint.
- Rule: a lint check must hold for every entry it runs on; scope it (dead backticked paths only in active entries) instead of expecting agents to ignore findings. When a check can be wrong by design, say so in its message.
- Evidence: T-20260923-3; C-20260923-12; scripts/test_everlast.py "lint reports dead paths in active entries only, not in history".
- helpful: 1 · harmful: 0 · promoted: no

### L-004 · 2026-09-23 · The shipped Windows vault path `%USERPROFILE%\everlast-vault` was never expanded, so the vault resolved under the current directory
- Trigger: `everlast.py vault where` in a clone of the public repository, with no `EVERLAST_VAULT` set, printed `<clone>\%USERPROFILE%\everlast-vault` (2026-09-23). `vault init` there would have created a literal `%USERPROFILE%` folder in whatever directory the shell was in; the owner's fork never showed it because its config holds a real path.
- Hypothesis: `vault_path()` applied `os.path.expanduser`, which expands only `~`; Windows-style `%VAR%` (and `$VAR`) need `os.path.expandvars`. The public default was written for the placeholder commit and never run without an override.
- Rule: expand variables (`os.path.expandvars`) and then `~` on every configured or environment path, and give each shipped default one test run with no override set.
- Evidence: C-20260923-1; scripts/test_everlast.py "vault paths expand environment variables" (fails without `expandvars`, passes with it).
- helpful: 1 · harmful: 0 · promoted: no

### L-003 · 2026-09-20 · A `DETACHED_PROCESS` child on Windows has no console, so every console program it runs (git, ssh, the credential helper) opens its own visible window
- Trigger: closing VS Code on the owner's Windows PC flashed a dozen console windows (2026-09-20). SessionEnd hands the vault and project sync to a detached python; that python ran `git status`, `add`, `commit`, `pull --rebase`, `push` through `run()` with no creation flags, and Windows allocated a fresh console for each one because the parent had none to inherit. In a terminal session nothing shows because the terminal's console is inherited.
- Hypothesis: `DETACHED_PROCESS` removes the console but does not stop children from creating one; only `CREATE_NO_WINDOW` (a hidden console that children inherit) does. Windows ignores `CREATE_NO_WINDOW` when it is combined with `DETACHED_PROCESS` (Process Creation Flags, Microsoft Learn), so on the launcher it changes nothing; the flag on each child call is what hides the windows.
- Rule: every `subprocess` call in a hook path on Windows passes `creationflags=CREATE_NO_WINDOW` (0x08000000); keeping it on the detached launcher too is harmless. evergreen_sync.py had this from the start; copy the pattern, do not rediscover it.
- Evidence: the vault's `.sync.log` shows a sync at every session end with no windows after the fix; evergreen's `detach_self` and its git runner carry the flag and produce no windows; C-20260920-1; ai-docs/solutions/2026-09-20-console-windows-flash-at-session-end-on-windows-detached-git.md.
- helpful: 1 · harmful: 0 · promoted: no

### L-002 · 2026-09-18 · `run()` strips stdout, so the first `git status --porcelain` line loses its leading space and `ln[3:]` returns a wrong path
- Trigger: the first `project sync` self-test committed `~i-docs/INDEX.md` in its subject; `shareable_changes` (publish) had the same shape since 0.2.0, silently dropping the first unstaged LEARNINGS/RESEARCH file from every pull request.
- Hypothesis: porcelain v1 encodes the unstaged-modified state as a leading space (` M path`); `str.strip()` on the whole output removes it on line one only, so every fixed-offset parse is off by one for that line.
- Rule: never parse `git status --porcelain` from `run()`; use `status_lines()` (unstripped) and keep `ln[:2]` / `ln[3:]`. The same applies to any git output where a leading space is data.
- Evidence: scripts/test_everlast.py "the commit subject lists what was added" (fails on the old parse, passes on `status_lines`).
- helpful: 1 · harmful: 0 · promoted: no

### L-001 · 2026-09-13 · `claude plugin eval` refuses cases that grant Bash on this Windows PC (no sandbox backend)
- Trigger: first eval run; every run with `--allow-tools Bash` exited 1: "sandbox required but unavailable: the Windows sandbox is not active on this session (feature gate off); sandbox.failIfUnavailable is set".
- Hypothesis: plugin eval confines shell tools with an OS sandbox; Windows has none here, so any case whose agent must run `everlast.py` cannot be graded by that harness on this machine.
- Rule: keep `claude plugin eval` cases read-only on Windows (Read, Glob, Grep, Skill; the `resume` case) and prove action cases (capture, privacy) with the evergreen-tester subagent or on a Linux/macOS machine with the sandbox backend installed. Since the evening of 2026-09-23 WSL2 on this PC is that machine: the full suite ran there with no refusal (T-20260923-4), so prefer `wsl -d Ubuntu` over the subagent route, in two invocations (L-007).
- Evidence: evals/results/first-run.json (2026-09-13, cost $0.002, 4 s, error text above).
- helpful: 0 · harmful: 0 · promoted: no

<!-- Example (delete once you have a real entry):
### L-001 · 2026-09-13 · One-line lesson in plain words
- Trigger: what happened, with dates or counts
- Hypothesis: why
- Rule: the shortest instruction that prevents the trigger
- Evidence: C-20260913-1, T-20260913-1, confirmed 2026-09-13
- Scope: skill | repo:<slug> | env:<name> | global
- Status: active · helpful 1 · harmful 0 · last_confirmed 2026-09-13
-->
