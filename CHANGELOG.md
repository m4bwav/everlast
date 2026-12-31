# Changelog: everlast-protocol

Every change to [README.md](README.md), [protocol/](protocol/PROTOCOL.md), `scripts/`, `hooks/` and the plugin-level companions, newest first, each with the reason. Reasons cite findings in [RESEARCH.md](RESEARCH.md) (`R-`), lessons in [LEARNINGS.md](LEARNINGS.md) (`L-`), and test runs in [TESTS.md](TESTS.md) (`T-`). State in `evergreen.json`. Protocol: [MAINTENANCE.md](MAINTENANCE.md). Each skill keeps its own changelog.

Entry shape: `### C-YYYYMMDD-n · date · one-line summary`, then `because:` (IDs or "user request"), `files:` (file and section), and a sentence on what changed. Cite section headings, not line numbers.

### C-20261231-1 · 2026-12-31 · Plugin 0.8.15: a scan that read nothing no longer says clean
- because: `scan` is the check before notes reach a shared repository, and with a mistyped path it answered "clean (0 file(s))". A single file that was not UTF-8 ended it before the files behind it were read, with exit code 0, and a UTF-16 file (Windows PowerShell writes them) hid a token. The idea to ask every check for what it did not read: Curtis, *Cybersecurity and AI Auditing* (ch. 7)
- files: scripts/everlast.py (cmd_scan, read_any, read), scripts/test_everlast.py (check_scan_reads), plugin.json, .claude-plugin/plugin.json
A path that does not exist ends with exit code 2 and its name; a folder without Markdown files is said to be one. Files in any encoding are scanned (UTF-16 without its mark and UTF-32 too), and `.MD` counts as Markdown. `lint`, `index` and `search` still stop at a file that is not UTF-8, now with its name.

### C-20261230-1 · 2026-12-30 · Plugin 0.8.14: a damaged settings or registry file is never replaced
- because: `load_json` took any failure for an empty file, and `hook install`, `hook uninstall`, `project register` and `contribute` saved the result. One stray comma or a byte order mark in Claude Code's `settings.json` cost every setting in it, with "installed" as the answer. Found with testwright `badfile`: each of the first three lost the content in 3 of 13 damaged copies, now in none
- files: scripts/everlast.py (load_state, save_state, load_json, registry, set_contribute, cmd_hook_install, cmd_hook_uninstall), scripts/test_everlast.py (check_damaged_state), plugin.json, .claude-plugin/plugin.json
Only a missing file counts as empty. One that cannot be read stops the command with its path, and nothing is written; a byte order mark and UTF-16 are read. Files are replaced in one step, a link stays a link. With a registry that cannot be read, every command that needs it says so, the hooks included, instead of treating each project as new.

### C-20261230-2 · 2026-12-30 · search finds C#, F# and C++ by name (0.8.14)
- because: `search "C#"` answered "give a query", and next to a second word the `C#` was ignored: one letter is dropped as noise
- files: scripts/everlast.py (search words), scripts/test_everlast.py
- A letter followed by `#` or `++` is a word of its own, also in `C++17` and `C#/C++`. `PR#12`, `x+y` and `#42` are read as before.

### C-20261222-6 · 2026-12-22 · lint names the AGENTS.md that Codex cuts or never reads (0.8.9)
- because: R-20261222-1
- files: scripts/everlast.py (`instruction_files`, `instruction_chain_findings`, `cmd_lint`), scripts/test_everlast.py (`check_instruction_chain`), protocol/DOC-TYPES.md
- All instruction files from the repository root down share 32 KiB in Codex, so a long root file pushes out the nested ones. The line cap on the root file did not show it.

### C-20261222-5 · 2026-12-22 · Plugin 0.8.13: export reaches Antigravity's App and CLI
- because: R-20261222-5
- files: protocol/PORTABILITY.md (Per tool), RESEARCH.md, plugin.json, .claude-plugin/plugin.json
The Antigravity row is split: the App and CLI read `~/.agents/skills`, which `everlast.py export ~` fills; the IDE still needs a link in `~/.gemini/config/skills`.

### C-20261222-4 · 2026-12-22 · Plugin 0.8.12: the lint says what git did to a dead path, and looks for moved ones in AGENTS.md, CLAUDE.md and HANDOFF.md too
- because: R-20261222-6
- files: scripts/everlast.py (departures, path_end, places, went, dead_paths, moved_in_instructions, lint_root, cmd_lint, cmd_recheck), scripts/test_everlast.py (check_moved_paths), README.md (The script), plugin.json, .claude-plugin/plugin.json
A cited path or link that git moved or deleted is reported with its new place, the date and the commit; paths that git never had share one line. A path is not reported when it ends a tracked file's path (it means that file), when git ignores it (made at run time, or kept out on purpose) or when it is in a submodule. Notes in a folder that git ignores as a whole keep their findings: there the notes are kept out, not the paths they cite. `recheck` says which of these holds for each missing path. Nothing changes where the history cannot tell (no git, no commit, a shallow clone, docs kept out of git), nor in `maintain`, which the SessionStart hook counts.

### C-20261222-3 · 2026-12-22 · Plugin 0.8.11: the help explains every command
- because: `everlast.py --help` listed 12 of its 37 commands without a word on what they do, and the wiki takes its command list from that help
- files: scripts/everlast.py, scripts/test_everlast.py (check_help_text), plugin.json, .claude-plugin/plugin.json
A test fails when a command has no line in the help.

### C-20261222-2 · 2026-12-22 · Plugin 0.8.10: no dead git locks, and the vault sync clears one that is there
- because: L-014
- files: scripts/everlast.py (GIT_OPTIONAL_LOCKS, set_dead_lock_aside, cmd_vault_sync), scripts/test_everlast.py (check_dead_lock), skills/everlast-vault/SKILL.md (Sync), LEARNINGS.md, plugin.json, .claude-plugin/plugin.json
Every git that the script starts runs with `GIT_OPTIONAL_LOCKS=0`, so a hook whose time limit kills `git status` no longer leaves `.git/index.lock` behind. `vault sync` renames an empty lock that is at least ten minutes old and says so; a fresh one, or one with content, is left alone.

### C-20261222-1 · 2026-12-22 · Plugin 0.8.9: reports never repeat a credential; what a stale convention costs; install notes corrected
- because: a trial of `scan` on made-up keys printed them in full; R-20261222-2, R-20261222-3; everlast-vault R-20261222-1 and R-20261222-2
- files: scripts/everlast.py (shown_match, privacy_hits, hits_text, cmd_scan, lint_root), scripts/test_everlast.py (check_scan_masks_secrets), protocol/PRIVACY.md (The scan), protocol/DOC-TYPES.md (evidence table, Prune pass), protocol/PORTABILITY.md (The two repositories, Per tool, The always-on pointer), .claude-plugin/plugin.json, plugin.json, the four skills (own changelogs)
`scan`, `lint`, and the refusals of `note`, `handoff` and `verify --failed` now show a credential's kind, line and length, plus the first four characters of a long one. `scan` prints `file:line`; its JSON gained `line`, and the hidden-text label no longer carries the line number. Also carries the Codex size check merged as #63 (R-20261222-1).

### C-20261221-3 · 2026-12-21 · Plugin 0.8.8: the benchmark reports contamination@5; the root manifest's version is current again
- because: R-20261221-2, T-20261221-1; the root `plugin.json`, which Copilot and other Agent Plugins hosts read, had stayed at 0.6.5 since 2026-10-17
- files: scripts/bench_everlast.py (staleness), scripts/test_everlast.py, bench/README.md, README.md (Benchmark), RESEARCH.md (R-20261221-2 corrected), plugin.json, .claude-plugin/plugin.json, AGENTS.md (Rules)
The benchmark prints current@5, contamination@5 and the contaminated probes with no flag; the self-test holds the last at 0. No search behaviour changed. The self-test now fails when the two manifests differ, and AGENTS.md names both.

### C-20261221-2 · 2026-12-21 · Plugin 0.8.7
- because: C-20261217-3 (HANDOFF.md size cap) and everlast-setup's C-20261221-1 were merged but not released
- files: .claude-plugin/plugin.json
Carries both, and the 2026-12-18 and 2026-12-21 research refreshes.

### C-20261221-1 · 2026-12-21 · Changelog header repaired
- because: the 0.8.4 entry had been inserted inside the Entry shape line
- files: CHANGELOG.md (Entry shape line restored; C-20261205-1 moved between C-20261217-1 and C-20261204-2), RESEARCH.md (the second R-20261204-2 renumbered R-20261204-5)
No entry's content changed.

### C-20261217-3 · 2026-12-17 · HANDOFF.md size cap in lint and the session-start hook
- because: tokenwright:R-20261217-5 (`tw.py startdocs` over 154 project HANDOFFs: 36 over ~8000 tokens, 9 over the 25000-token Read limit, ~0.89M tokens per full load); the 50-line budget misses files of few but very long lines
- files: scripts/everlast.py (`lint_root`, SessionStart hook), scripts/test_everlast.py (`check_handoff_size_cap`)
`lint` now reports a budget finding when HANDOFF.md is over 32000 characters (~8000 tokens), and the SessionStart hook cuts its printed HANDOFF at the same size with a note to read the rest by range and trim it.

### C-20261217-2 · 2026-12-17 · Plugin 0.8.6: `preserve` closes its blind spots
- because: arXiv:2607.26637; an independent check of 0.8.5 found facts it never extracted and matches that were too loose
- files: scripts/everlast.py (FACT_PATTERNS, _squash, fact_tokens, preserve_check, cmd_preserve), scripts/test_everlast.py (preserve checks, maintain guard refusal), .claude-plugin/plugin.json
Version strings (v0.8.5), `#N` references and bare numbers of three or more digits are facts now, and 1,000 equals 1000. Paths are compared in full (slashes and drive case normalized); only link targets keep the file-name match that relinking needs. A dotted name passes on its last part only when that part has 3+ characters and stands as a word. A non-empty OLD that yields no fact prints a warning. Re-measured on the 2026-10-14 consolidation: 11 of 321 facts dropped (7 before, plus 4 exact paths or values the old rules matched by file name or skipped).

### C-20261217-1 · 2026-12-17 · Plugin 0.8.5: `preserve` keep-every-fact check, guarding `maintain --apply`
- because: arXiv:2607.26637 (an unguarded reorganize pass of a markdown memory store silently drops facts; one keep-every-fact rule prevents it)
- files: scripts/everlast.py (fact_tokens, preserve_check, cmd_preserve, _maintain_guard, cmd_maintain, parser), scripts/test_everlast.py (preserve checks), .claude-plugin/plugin.json
`everlast.py preserve OLD NEW [--also ARCHIVE ...] [--min 1.0] [--json]` extracts IDs, dates, numbers with units, paths, link targets, URLs and code spans from OLD and exits 1 when any is missing from NEW and the archives, listing each. `maintain --apply` runs the same check over the doc set after its archive pass and restores every file on a loss unless `--allow-drop`. Measured on the evergreen LEARNINGS consolidation of 2026-10-14 (evergreen:C-20261014-4): 7 of 302 facts dropped with no archive copy, undetected until now.

### C-20261205-1 · 2026-12-05 · Plugin 0.8.4: shorter skill descriptions
- because: user request (always-loaded descriptions were 707-1018 chars)
- files: skills/everlast-capture, everlast-resume, everlast-setup, everlast-vault (SKILL.md frontmatter), .claude-plugin/plugin.json
Descriptions cut from 3725 to 2137 chars (each under 600): secondary phrasings and the "refresh X / is X stale" tails go, since evergreen-refresh handles those for every unit; main triggers and the boundary clauses stay.

### C-20261204-2 · 2026-12-04 · Plugin 0.8.3: lint checks links in INDEX, HANDOFF and README
- because: R-20261204-4
- files: scripts/everlast.py (lint_root), scripts/test_everlast.py (check_lint_top_links), ai-docs/INDEX.md (rebuilt), .claude-plugin/plugin.json
`lint` now reports dead relative links in the doc set's three top files, which are not entries and were never checked; a dead `log.md` link gets a hint to rebuild the index and point at `log/`. This repo's own INDEX.md still linked log.md and is rebuilt.

### C-20261204-1 · 2026-12-04 · Plugin 0.8.2: `where` shows the code's state for a resume
- because: R-20261204-1
- files: scripts/everlast.py (where_state, cmd_where, parser), scripts/test_everlast.py (check_where), skills/everlast-resume/SKILL.md (Step 2 item 4), .claude-plugin/plugin.json
Read-only `everlast.py where <repo>` prints the branch, base ref, commits ahead and behind, uncommitted files, and whether HANDOFF.md names the branch; everlast-resume runs it before reading HANDOFF when work continues.

### C-20261203-1 · 2026-12-03 · Research note: memory-bank file set compared, nothing adopted
- because: R-20261203-1
- files: RESEARCH.md (Findings)
Records the awesome-copilot memory-bank comparison; no code or version change.

### C-20261128-1 · 2026-11-28 · Plugin 0.8.1: migrate-log repoints relative links
- because: user request (log migration rollout: link checks failed in seven repos because log/ARCHIVE.md sits one folder deeper than log.md, so links like notes/x.md broke)
- files: scripts/everlast.py (_relink_down, migrate_log), scripts/test_everlast.py (check_migrate_log), .claude-plugin/plugin.json
Relative links in the archive and in event files made from a late log.md get a `../` prefix; URLs and anchors are left alone.

### C-20261127-2 · 2026-11-27 · Plugin 0.8.0: the log is one file per event under log/
- because: user request (the shared ai-docs/log.md made every pair of open pull requests conflict: in SpaceDeckBuilder2.1 seven PRs conflicted twice in one day on log.md alone)
- files: scripts/everlast.py (log_event, log_lines, migrate_log, cmd_log --body, log-show, migrate-log, lint, init, change_summary order), scripts/test_everlast.py (check_migrate_log), protocol/DOC-TYPES.md, protocol/PROTOCOL.md, protocol/PORTABILITY.md, skills/everlast-capture/SKILL.md, skills/everlast-resume/SKILL.md, .claude-plugin/plugin.json
Every write that used to append to `log.md` now creates `log/YYYY-MM-DD-HHMMSS-op-xxxx.md`; two branches never touch the same file, so the log cannot conflict. `migrate-log` moves an old `log.md` to `log/ARCHIVE.md`, and when a branch that still appended to `log.md` is merged later it turns only the new blocks into event files (idempotent). `log-show [--tail N]` prints the history in order. The 400-line archive rule is gone; lint now flags any `log.md`.
- verified: python scripts/test_everlast.py (150 checks)

### C-20261127-1 · 2026-11-27 · Plugin 0.7.0: note warns on near-duplicate titles
- because: L-012; harvest improvements chain item 10 (ACE's rule: small IDed additions, near duplicates merged, no whole-store rewrites)
- files: scripts/everlast.py (near_duplicate_titles, cmd_note), scripts/test_everlast.py, skills/everlast-capture/SKILL.md (Step 5), .claude-plugin/plugin.json.
`everlast.py note` searches the tier first and prints `near duplicate: <path>` for any entry whose title holds 60% or more of the new title's words, so the agent updates that entry instead of writing a second one. It warns and still writes; evergreen 1.4.0's `evergreen.py dup` does the same for LEARNINGS files.

### C-20261117-1 · 2026-11-17 · Plugin 0.6.7: Evidence line on solutions
- because: technique harvest D18, WikiTrace evidence-linked memory (https://huggingface.co/papers/2611.14320): lessons cut loose from their evidence make agents fail tasks they solve without memory
- files: scripts/everlast.py (solution template), skills/everlast-capture/SKILL.md (Verified by rule), .claude-plugin/plugin.json
- The solution template gains an `Evidence:` line under `## Verified by`; capture says to open it when entries conflict or a lesson came from a failed attempt.
- verified: python scripts/test_everlast.py

### C-20261114-1 · 2026-11-14 · Plugin 0.6.6: everlast-capture description under the 1,024-char limit
- because: user request (Agent Skills spec caps description at 1,024 chars; it was 1,192)
- files: .claude-plugin/plugin.json (version), skills/everlast-capture/SKILL.md (description) with its CHANGELOG C-20261114-1
- Shortened to 707 chars with every trigger phrase kept.

### C-20261023-1 · 2026-10-23 · Refresh of the plugin and its four skills: the code beats a stale doc; Betterleaks 2.0 command; no version change
- because: R-20261023-1, R-20261023-2, R-20261023-3 (plugin); everlast-resume:R-20261023-1, everlast-setup:R-20261023-1, everlast-vault:R-20261023-1, everlast-capture:R-20261023-1
- files: templates/AGENTS.md.snippet (check-before-use bullet), AGENTS.md (everlast block, same bullet), RESEARCH.md (Current understanding: check before use, existing tools; three findings), skills/everlast-resume/SKILL.md (Step 3) with its CHANGELOG C-20261023-1, skills/everlast-vault/SKILL.md (Privacy scan: Betterleaks command) with its CHANGELOG C-20261023-1, skills/*/RESEARCH.md (one finding each), ai-docs/log.md
- The pointer block's second bullet gains one sentence: an entry, or the instruction file itself, that disagrees with the code loses; follow the code, name each mismatch, record `verify --failed`. Same line count, so the block stays eight lines. Version not bumped here; the snippet and two SKILL.md files changed, so the next release is the owner's call.

### C-20261017-1 · 2026-10-17 · Plugin 0.6.5: the privacy scan catches prefixed key names and passwords in prose; refresh of the plugin, everlast-capture and everlast-vault
- because: everlast-vault:R-20261017-2 (scan gaps); R-20261017-1, R-20261017-2, R-20261017-3 (plugin); everlast-capture:R-20261017-1; everlast-vault:R-20261017-1, everlast-vault:R-20261017-3
- files: scripts/everlast.py (PRIVACY_PATTERNS), scripts/test_everlast.py (check_scan_key_shapes), .claude-plugin/plugin.json and plugin.json (0.6.5), RESEARCH.md (Current understanding: existing tools; Open questions: Stop hook, external score; Search plan: forums, best sources; three findings), skills/everlast-vault/SKILL.md (A new machine or a new agent product, step 2) with its CHANGELOG C-20261017-1, skills/*/RESEARCH.md and TESTS.md for capture and vault, ai-docs/log.md
- The `credential assignment` pattern needed the bare keyword right before `:` or `=`, so `AWS_SECRET_ACCESS_KEY=...` and `aws_secret_access_key: ...` passed the scan; it now takes `_`- or `-`-joined name parts around the keyword (and `access_key`), so `tokenizer:` and `max_tokens` stay clean. A new `credential in prose` pattern catches "password is hunter22" when the value holds a digit or symbol, not "the password is required". The test adds three positives and two negatives; the repository and the owner's vault flag the same files before and after. The Stop-hook question is answered from the hooks docs (a timed-out Stop hook fails open).

### C-20261014-1 · 2026-10-14 · Research refresh (minor) of the plugin and everlast-capture; no version change
- because: R-20261014-1, R-20261014-2 (plugin); everlast-capture R-20261014-1
- files: RESEARCH.md (Current understanding: packaging bullet; Open questions: fail-closed Stop hook; Search plan: best sources; two findings), skills/everlast-capture/RESEARCH.md and CHANGELOG.md (C-20261014-1), ai-docs/log.md
- No README.md, protocol/, script, hook or SKILL.md change, so the version stays 0.6.4 (C-20261003-1 set the precedent for research-only refreshes). Claude Code 2.1.299's eval `disallowed_tools` field and its fail-closed plugin hooks are recorded for the next tuning round and a hook-timeout probe.

### C-20261011-1 · 2026-10-11 · Plugin 0.6.4: refresh of the plugin and its four skills; Agent Memory Repo named; eval harness can pin the model under test
- because: R-20261011-1, R-20261011-2, R-20261011-3 (plugin); everlast-setup, everlast-capture, everlast-resume and everlast-vault R-20261011-1
- files: README.md (comparable tools), scripts/eval-wsl.sh (`EVAL_MODEL`), TESTS.md (harness notes), RESEARCH.md (Current understanding, Open questions, three findings), skills/*/RESEARCH.md (one finding each; setup and vault Open questions), .claude-plugin/plugin.json and plugin.json (0.6.4)
- No SKILL.md changed. The README names Cognition's Agent Memory Repo as the vendor-backed peer and claude-mem's read-only watcher; the eval script passes `--model` when `EVAL_MODEL` is set, as the plugin-evals docs now advise; the vault's `installPath` caveat waits for a re-probe on Claude Code 2.1.289+.

### C-20261008-1 · 2026-10-08 · Plugin 0.6.3: everlast-capture's description names evergreen-wrapup for a full session wrap-up
- because: user request (evergreen-protocol C-20261008-1 adds `evergreen-wrapup`, which also matches 'wrap up')
- files: skills/everlast-capture/SKILL.md (description), skills/everlast-capture/CHANGELOG.md (C-20261008-1), .claude-plugin/plugin.json and plugin.json (0.6.3)
- everlast alone is unchanged: 'wrap up' still triggers everlast-capture. With evergreen installed, the description says a whole-session wrap-up (skills, scripts and other stores too) is evergreen-wrapup, which runs everlast-capture for the project's docs.

### C-20261006-1 · 2026-10-06 · Plugin 0.6.2: ready for GitHub Copilot CLI and awesome-copilot (root plugin.json, skills link their own copies of the protocol docs)
- because: user request (list everlast in awesome-copilot; `vally lint` rejects SKILL.md links that leave the skill folder, and the intake reads only a root or `.github/plugin/` manifest)
- files: plugin.json (new, Agent Plugins 1.0, keywords cut to 10), .claude-plugin/plugin.json (0.6.2), scripts/sync-skill-refs.py (new), skills/*/SKILL.md (links), skills/*/references/protocol/ (generated), .github/workflows/tests.yml (check step), AGENTS.md (Rules)
- Each skill links `references/protocol/X.md`, a generated copy of `protocol/X.md`; links in a copy to files the skill does not carry become GitHub URLs. `protocol/` stays the one to edit; `python scripts/sync-skill-refs.py` rewrites the copies and `--check` fails CI when one drifts.

### C-20261003-2 · 2026-10-03 · Plugin 0.6.1: ready for the Claude plugin directory (privacy and hooks disclosure, manifest links, pinned launcher text, worktree publish fix)
- because: user request (submit everlast to the Claude plugin directory; claude.com/docs/plugins/pre-submission-checklist, read 2026-10-03)
- files: README.md (new sections Hooks, git and files outside the project; Privacy), .claude-plugin/plugin.json (0.6.1; documentationUrl, supportUrl, privacyPolicyUrl), scripts/everlast.py (`cmd_publish`), protocol/PORTABILITY.md (Per tool), protocol/DOC-TYPES.md (HANDOFF row), skills/everlast-vault/SKILL.md (A new machine, step 4)
- The README now names every hook and what it runs, every commit, push and pull request the script can make and when, every file written outside the project, what leaves the machine and which credentials are used (only the user's own git and gh logins); hooks run only in Claude Code and Cowork. `npx skills` is pinned to 1.7.0 in the docs (tested with `--help`). `publish` treated a plugin clone checked out as a git worktree (a `.git` file, not a folder) as "not a git clone"; it now accepts both, and the self-test passes from a worktree (146 checks). The checklist's mechanical checks pass: `claude plugin validate` (one warning: the repository's own CLAUDE.md at the root is not loaded as plugin context, which is intended), 170 files, none over 256 KiB, no binaries, no system files, valid names, no `export-ignore`, `export-subst` or `filter` attributes.

### C-20261003-1 · 2026-10-03 · Research refresh (minor) and three lint fixes in the plugin records
- because: R-20261003-1 to 3 (notes only); evergreen audit lint (Search plan without labelled track blocks; TESTS.md defining T-20260913-1 twice)
- files: RESEARCH.md (Search plan: four labelled tracks from the evergreen RESEARCH.md template, best and noisy sources; R-20261003-1 to 3), TESTS.md (the scaffold entry renumbered T-20260913-3; the eval run keeps T-20260913-1, which LEARNINGS.md and C-20260913-1 cite), LEARNINGS.md (the real L-001, the plugin-eval sandbox lesson, had sat inside the template's example comment, so lint saw it as undefined; moved out, comment kept below it)
- No change to README.md, protocol/, scripts/ or the skills: Claude Code 2.1.285 to 2.1.288, the Memory Trust Gap study and the tooling baselines all agree with what the plugin already does.

### C-20260929-2 · 2026-09-29 · Plugin 0.6.0: hidden text never reaches a doc set or a model's context (`hidden-text-check`)
- because: R-20260929-2 (Claude Code 2.1.284 neutralises invisible characters and markup-imitating tags in MEMORY.md; arXiv 2607.14611; the owner approved the check 2026-09-29)
- files: scripts/everlast.py (hidden text section: `neutralize`, `hidden_hits`, `clean`; `note`, `handoff`, `verify`, `log` clean on write; `lint` and `scan` report; the SessionStart hook warns; agent-read output neutralised; `search` and `entities` JSON cleaned before serialising), scripts/test_everlast.py (`check_hidden`, 21 checks), protocol/PRIVACY.md (Hidden text), README.md (commands), skills/everlast-vault/SKILL.md (Privacy scan), .claude-plugin/plugin.json (0.6.0), RESEARCH.md (R-20260929-2 applied; Open questions)
- Zero-width, bidi-control, invisible-operator and Unicode tag characters are dropped and tags imitating an agent harness's markup are broken with a backslash, on every write and in everything the hook, search, recheck, entities, maintain and lint print; lint and scan name file and line; `clean` fixes files in place. Emoji joiners, subdivision flags, a leading byte order mark and look-alikes such as C# generics are left alone. The new checks fail against 0.5.1 and pass here (146 checks); a dry-run `clean` over the owner's vault and 20 registered doc sets (about 600 files) found nothing to change, and the SessionStart hook's time and output on a clean doc set are unchanged.

### C-20260929-1 · 2026-09-29 · Research refresh: a local-clone install loads in place; `installPath` is not the test
- because: R-20260929-3 (and R-20260929-1, 2, 4 recorded as notes and open questions)
- files: protocol/PORTABILITY.md (Claude Code row), RESEARCH.md (Open questions; R-20260929-1 to 4); everlast-vault SKILL.md (A new machine, step 2), LEARNINGS.md (L-001), RESEARCH.md, CHANGELOG.md (C-20260929-1)
- The install docs told the reader to reinstall whenever `installPath` named the cache; a probe on the owner's PC and anthropics/claude-code#96223 show the CLI and VS Code load the clone regardless, so the check is now the loaded path (a skill's base directory or `CLAUDE_PLUGIN_ROOT`). The memory-injection check (R-20260929-2) is recommended, not built.

### C-20260927-1 · 2026-09-27 · Plugin 0.5.1: the privacy scan catches GitHub fine-grained, npm and Google keys; install docs follow the vault and capture research refresh
- because: everlast-vault:R-20260927-1, everlast-vault:R-20260927-2, everlast-vault:R-20260927-3, everlast-vault:R-20260927-5; everlast-capture:R-20260927-1 to 3 (skills C-20260927-1)
- files: scripts/everlast.py (`PRIVACY_PATTERNS`: `github_pat_`, `npm_` plus 36, `AIza` plus 35), scripts/test_everlast.py (`check_scan_key_shapes`: the three shapes, a trailing hyphen, backticks, a link URL, and an npm config name that must not match; 123 checks), protocol/PORTABILITY.md (Per tool: Claude Code, Cowork, Cursor and Gemini CLI rows), protocol/PROTOCOL.md §6 (one sentence, no version change), templates/INSTALL-PROMPT.txt (step 4), README.md (Cross-tool line), .claude-plugin/plugin.json (0.5.1), skills/everlast-vault and skills/everlast-capture (SKILL.md, RESEARCH.md, CHANGELOG.md)
- Cowork loads plugin hooks and uploads a zip through Add > Upload plugin; Cursor and Gemini CLI read `~/.agents/skills`, so `export` alone covers six tools; a local-clone install loads in place, so a source edit needs no reinstall. The new patterns found nothing new in the plugin's docs or the owner's vault.

### C-20260926-4 · 2026-09-26 · Plugin 0.5.0: entities, time-range search, evidence with proof counts, merge candidates
- because: the owner's request (bring over the cheap, no-dependency ideas from Hindsight, vectorize-io/hindsight); comparison in ai-docs/notes/2026-09-26-hindsight-comparison.md
- files: scripts/everlast.py (`note --entities/--evidence`, `canonical_entities`, `proof_count`, `search --since/--until/--entity` and filter-only listing, `entities` subcommand, `verify` increments proof_count, `merge_pairs` in `maintain`), scripts/test_everlast.py (`check_050`, 10 checks), protocol/PROTOCOL.md §8, README (Using the script), skills/everlast-capture and everlast-resume (one bullet each)
- Stays stdlib and plain markdown: entities are a frontmatter list, not an extracted graph; the time filter reads `date` and `verified`; merging stays a judgment call. Embeddings and an external benchmark remain the open items.

### C-20260926-3 · 2026-09-26 · Plugin 0.4.3: the four skill descriptions tidied with skill-tidy (all under the 1,024-character spec limit, at most 12 quoted phrases)
- because: the owner's request (clean up the descriptions without losing function or trigger coverage); skill-tidy lint ST005 (capture 1,196, resume 1,420, vault 1,313 characters), ST007 and ST013 (resume and vault, 17 quoted phrases each), ST011 (capture, setup); T-20260926-2
- files: skills/everlast-capture, everlast-resume, everlast-vault, everlast-setup (SKILL.md description; CHANGELOG.md C-20260926-1 each), .claude-plugin/plugin.json (0.4.3), TESTS.md (T-20260926-2)
- One rewrite per skill, each passed `tidy.py check` (no lint error, no lost trigger, closest sibling no higher) before `tidy.py apply`: capture 1,015 characters (closest sibling 0.27 to 0.22), resume 1,018 (0.31 to 0.30), vault 1,015 (0.36 to 0.28), setup 985 (0.36 unchanged). Phrases that shared an intent were merged; the rest moved into the prose. Some hosts drop a description over 1,024 characters, so three of the four skills could have been invisible there.

### C-20260926-2 · 2026-09-26 · Plugin 0.4.2: the vault lookup honours the repo a command names; recheck triggers on recurring errors; graders that measure the property
- because: T-20260926-1, L-007, L-009, L-010, L-011, R-20260926-2
- files: scripts/everlast.py (`REPO_HINT`, `vault_path`, `main`), scripts/test_everlast.py (note --private from another directory), skills/everlast-resume/SKILL.md (description: recurring-error phrasing and the stale-fix clause), evals/capture/graders (content.md removed; dead-ends.md, fix.md, verified-by.md, index-updated.md), evals/recheck/graders/check-before-edit.md (tool_order replaced by a trace regex), evals/privacy/graders/private-file.md (any private entry kind), scripts/eval-wsl.sh, scripts/eval_summary.py, scripts/eval_trace.py (new), TESTS.md (harness notes, T-20260926-1), LEARNINGS.md (L-008 to L-011), .claude-plugin/plugin.json (0.4.2)
- A private note written from outside the repo went to an unset-up ~/everlast-vault; the resume skill fired one time in three on "we fixed this before, it fails again"; three graders failed correct runs (an elided trace, an Edit-only order check, a solutions-only path). The suite is 5/5 at 3/3 with the plugin, every case ahead of the baseline except resume, which the model now does unaided.

### C-20260926-1 · 2026-09-26 · Research refresh: vendor project memory, handoff comparables, how to tune the failing triggers
- because: R-20260926-1, R-20260926-2
- files: RESEARCH.md (Current understanding: vendor memory list, packaging and plugin eval; Open questions; R-20260926-1, R-20260926-2), README.md (comparable tools), TESTS.md (harness notes)
- Cursor and Claude Code both regained a project-scoped memory store, still product-local; the most-installed handoff skill writes to a temp directory; the recheck undertrigger must be tuned with plugin eval, not skill-creator's trigger rate, and plugin eval now needs git 2.31.

### C-20260923-13 · 2026-09-23 · Plugin 0.4.1: the lint's link check skips inline code and fenced blocks
- because: L-006 (the first 0.4.0 lint of a real user tier reported the format example `[title](path)` inside inline code as a dead link)
- files: scripts/everlast.py (`CODE_RE`, `without_code`, the dead-link loop in `lint`), scripts/test_everlast.py (typed Related lint block), .claude-plugin/plugin.json (0.4.1)
- Links are found in the body with fenced blocks and inline code spans blanked, so a documented example is not a finding and does not inflate the SessionStart `maintain` count. Backticked paths are still checked by the separate path check, which is what backticks are for.

### C-20260923-12 · 2026-09-23 · `note` keeps a body's own H1; the lint checks backticked paths in active entries only
- because: T-20260923-3; L-005
- files: scripts/everlast.py (`cmd_note`: no second `# title` when the body starts with an H1; `lint_root`: the dead-path check skips superseded, done and abandoned entries), scripts/test_everlast.py (two checks)
- History may name files that are gone; flagging them pushed an agent to reword a correct path in a new entry. Links between documents are still checked in every entry.

### C-20260923-11 · 2026-09-23 · Eval cases for check before use (`recheck`) and search; resume trigger cases for the new phrasing
- because: the owner's request (prove the agent checks a stale fix before editing); R-20260923-2; T-20260923-2
- files: evals/recheck/ (case.yaml, prompt.md, scaffold.sh, graders: ran-recheck, check-before-edit, no-stale-fix, recorded, not-blind, skill-fired), evals/search/ (case.yaml, prompt.md, scaffold.sh, graders: ran-search, answer, skill-fired), skills/everlast-resume/evals/evals.json (trigger-3, trigger-4, decoy-3, action-2)
- The recheck case seeds a stale solution whose cited file moved on after it was verified; graders pass only on a `recheck` or Verified-by call in the trace before the first `Edit`. Both new cases need Bash, which `claude plugin eval` grants only under an OS sandbox (none on native Windows), so their first proof is recorded as described in T-20260923-2.

### C-20260923-10 · 2026-09-23 · Plugin 0.4.0, protocol 1.5: README, research and version
- because: the owner's request ("update and improve everlast with everything learned"); R-20260923-1 to R-20260923-8; T-20260923-1
- files: README (intro bullets, What you get, Releases and contribution: comparable tools, Using the script, Design notes, new Benchmark subsection), RESEARCH.md (Current understanding edited in place, Open questions: external score plan, R-20260923-1..8), protocol/PROTOCOL.md header (1.5, 2026-09-23), .claude-plugin/plugin.json (0.4.0 and description; `VERSION` in scripts/everlast.py reads it)
- R-20260917-1 keeps its SkillsBench v1 numbers as logged; R-20260923-6 carries v4's.

### C-20260923-9 · 2026-09-23 · CLAUDE.md and excluded mode's CLAUDE.local.md import AGENTS.md with an `@AGENTS.md` line
- because: everlast-capture:R-20260922-3 (Claude Code 2.1.277+ reads AGENTS.md itself only when no CLAUDE.md or CLAUDE.local.md exists; a prose pointer loads nothing); the contradiction flagged on everlast-setup 2026-09-22
- files: templates/CLAUDE.md.snippet (why the import stays first; excluded-mode note), protocol/PORTABILITY.md (The always-on pointer per tool), skills/everlast-setup (SKILL.md Step 5, its C-20260923-1)
- No script writes these files; the skill does, following Step 5.

### C-20260923-8 · 2026-09-23 · A benchmark: `bench/` and `scripts/bench_everlast.py`, held as a floor by the self-test
- because: the owner's request (no benchmark score); R-20260923-3; T-20260923-1
- files: bench/README.md, bench/queries.json (41 typed queries), bench/fixture/ai-docs/ (44 synthetic entries, their INDEX.md, a HANDOFF.md and log.md), scripts/bench_everlast.py, scripts/test_everlast.py (`BENCH_FLOOR_R3` 0.90)
- Compares an index scan with `search` on Recall@1, Recall@3, MRR by query type and two staleness measures; the query types are checked before scoring. Written by the same team as the method: a regression floor, not evidence against RAG.

### C-20260923-7 · 2026-09-23 · SessionStart line ends with `recheck due: N (titles) · maintain: M` when something is due
- because: the owner's request (upkeep that does not depend on the agent); R-20260923-2, R-20260923-8
- files: scripts/everlast.py (`cmd_hook_run` SessionStart), adapters/copilot/hooks.json unchanged (it runs the same script)
- Read-only (no git call, nothing written), at most three titles, silent when nothing is due. No new hook event. About 0.2 s on the 44-entry fixture and 1.3 s on 528 near-duplicate entries (T-20260923-1).

### C-20260923-6 · 2026-09-23 · `everlast.py maintain`: an upkeep report; `--apply` archives and relinks, nothing else
- because: the owner's request (upkeep depends on the agent); R-20260923-8
- files: scripts/everlast.py (`maintenance`, `duplicate_pairs`, `archive_entries`, `rewrite_links`, `rewrite_frontmatter_paths`, `cmd_maintain`; `entries(root, archive=True)`; the index lists archive/ entries under an Archive heading; lint findings carry a category), protocol/PROTOCOL.md §3 (Upkeep), protocol/DOC-TYPES.md (Prune pass), skills/everlast-resume (Step 5)
- The report: entries due for a recheck, done/abandoned/superseded entries older than 90 days, active entries more than a window past `stale_after` (proposed only), near-duplicate titles (difflib 0.85 within a kind, or 0.7 with the same tags), open contradictions, dead links and other lint findings. `--apply` moves the first group to `archive/` in the same layout, rewrites every relative link to and inside them (and frontmatter `supersedes` paths), rebuilds the index, logs `prune`; it never merges, deletes or edits content.

### C-20260923-5 · 2026-09-23 · Typed `Related:` links and per-fact stamps, checked by the lint
- because: the owner's request (coarse tracking of time and links); R-20260923-7; the Evergreen Protocol's parallel update (same grammar)
- files: scripts/everlast.py (`related_links`, `LINK_RE`, `split_outside_links`; lint: every relative link resolves, a `supersedes` target is superseded, unknown labels, open `contradicts` pairs, frontmatter `supersedes` targets, `(verified YYYY-MM-DD)` stamps older than the window; `note --supersedes` writes `Related: supersedes [title](path)` when the body has no Related line; search flags `(stale facts)`), protocol/PROTOCOL.md §8, protocol/DOC-TYPES.md (rules, Check before use), templates/AGENTS.md.snippet
- Labels: `supersedes`, `superseded by`, `contradicts`, `builds on`, `see also`; an unlabelled link counts as `see also`, so every existing Related line stays valid.

### C-20260923-4 · 2026-09-23 · `everlast.py search`: BM25 over title, aliases, tags, summary and body; `aliases` frontmatter
- because: the owner's request (no meaning-based search); R-20260923-3; decision "Search is lexical (BM25 plus aliases) first" in ai-docs/decisions
- files: scripts/everlast.py (`tokenize`, `stem`, `bm25_corpus`, `bm25_scores`, `search_entries`, `search_roots`, `cmd_search`; `note --aliases a,b` and `--alias "text"`; the frontmatter parser reads quoted values and the writer quotes what YAML would misread, `set_fields` edits keys in place), protocol/PROTOCOL.md §8 and principle 4, protocol/DOC-TYPES.md (Finding entries, frontmatter, rules), skills/everlast-resume (Step 2), skills/everlast-capture (Step 5)
- Weights title and aliases x3, tags and summary x2, body x1; light stemming; identifiers and dotted names count whole and in parts; a superseded entry x0.5, done or abandoned x0.8, recheck due x0.9, so the current entry ranks first. Scope: the project root, `--private`, `--user`, or `--all` registered roots.

### C-20260923-3 · 2026-09-23 · Protocol 1.5: check before use (`stale_after`, `recheck`, `verify`, the index flag)
- because: the owner's request (the check-before-use info for everlast solutions); R-20260923-2, R-20260923-4
- files: scripts/everlast.py (`stale_due`, `is_stale`, `stale_stamps`, `find_entry`, `cited_paths`, `git_changes_since`, `cmd_recheck`, `cmd_verify`, `add_to_section`; `note --stale-after DATE|never`; `index_text` puts `(recheck due)` in the status slot; INDEX header; `EVERLAST_TODAY` for tests; lint staleness by kind, `--stale-days` now an explicit override), everlast.config.json (`stale_after_days`), protocol/PROTOCOL.md (principle 6, §3 Start and During), protocol/DOC-TYPES.md (evidence rows, frontmatter, Check before use), protocol/PORTABILITY.md (the check by hand), templates/AGENTS.md.snippet, AGENTS.md (the everlast block), skills/everlast-resume (Step 3), skills/everlast-capture (Step 5)
- Windows by kind: solution 90 days, decision 180, note 120, plan 30. An entry without `stale_after` falls back to its window, so existing doc sets join unedited; `--stale-after never` writes the literal `never` (omitting the field would make the entry fall back to the window). `recheck` is read-only; `verify` renews, `verify --failed` records what broke and marks the entry due now. Behaviour change for existing users: `lint` now reports entries past their kind's window (a plan after 30 days) instead of after a flat 120 days.

### C-20260923-2 · 2026-09-23 · A private machine path removed from the install prompt
- because: the repository rule (no machine paths beyond everlast.config.json); found in this release's privacy scrub
- files: templates/INSTALL-PROMPT.txt (step 1)
- The example marketplace folder named the owner's own directory; it now reads "an existing local marketplace folder if this machine has one". The git history still carries the old string.

### C-20260923-1 · 2026-09-23 · Vault paths expand environment variables, so the shipped Windows default works
- because: L-004
- files: scripts/everlast.py (`vault_path`: `os.path.expandvars` for `EVERLAST_VAULT` and the config value), scripts/test_everlast.py
- The public `everlast.config.json` names `%USERPROFILE%\everlast-vault` on Windows, which was never expanded, so the vault resolved to a literal `%USERPROFILE%` folder under the current directory.

### C-20260922-1 · 2026-09-22 · Machine and project labels generalised in the published files
- because: the repository rule (no personal data, machine names only in a fork's state files); found while refreshing everlast-capture
- files: TESTS.md (T-20260913-1, T-20260913-2 env), ai-docs/plans/2026-09-13-everlast-rollout.md (log line), skills/everlast-capture/LEARNINGS.md (a Scope and an Evidence line), skills/everlast-capture/TESTS.md, skills/everlast-resume/TESTS.md, skills/everlast-setup/TESTS.md (T- env labels), skills/everlast-setup/evergreen.json (tests env)
- The development machine's nickname became `owner-pc` (the label the public state files already use) and a private project and skill name became generic descriptions. The git history still carries the old strings.

### C-20260920-1 · 2026-09-20 · No console windows from the detached SessionEnd sync on Windows (fork 0.3.4; official 0.4.0)
- because: L-003 (the owner saw a burst of console windows open and close when closing VS Code; each was a `git.exe` spawned by the detached vault or project sync)
- files: scripts/everlast.py (`NO_WINDOW` constant beside `run()`; `run()`, `status_lines()` and both `--detach` Popen calls pass it)
- `CREATE_NO_WINDOW` (0x08000000) on every subprocess call, the same flag evergreen_sync.py already uses. Made in the owner's fork first and brought here unchanged in code. General fix, worth a pull request to the official repository.

### C-20260918-5 · 2026-09-18 · `project register --mode excluded` merges an existing `ai-docs/` into the scaffolded store instead of nesting it (fork 0.3.3; official 0.4.0)
- because: everlast-setup:L-20260918-1 in everlast-setup (registering a project whose `ai-docs/` already had `plans/` and `decisions/` moved them to `<store>/plans/plans/` because the store had been scaffolded first)
- files: scripts/everlast.py (`cmd_project_register`, the move loop)
- When both the source and the store hold a folder of the same name, the folder's files are moved into the store's folder and the empty source folder removed; files and folders with no counterpart move as before. General fix, worth a pull request to the official repository.

### C-20260918-4 · 2026-09-18 · Protocol 1.4: the index first, with a `summary` clause per entry and no back-link requirement; plugin 0.3.2
- because: the owner's request (indexes that link most docs as a net positive for agents and people, without costing agent performance; back-links only where useful); R-20260918-1
- files: protocol/PROTOCOL.md §8, protocol/DOC-TYPES.md (layer table, frontmatter `summary`, rules), templates/AGENTS.md.snippet, scripts/everlast.py (`note --summary`, `build_index` shows the summary after the link), README §Using the script, .claude-plugin/plugin.json (0.3.2)
- 1.2 asked every entry to link back to its index; 1.4 drops that (the index-to-entry edge is the one graph editors show, and no study shows an agent using the reverse) and instead asks for a one-line `summary` so an index line says when to open the entry rather than being a bare path. Existing entries without a summary keep their old line; the field is optional.

### C-20260918-3 · 2026-09-18 · Plugin 0.3.1: commit subjects list added files first
- because: the owner's stated reason for the remote ("I can see what it's adding in the commits"); the first real vault commit under 0.3.0 led with `~.gitignore, -.sync.log, ...` and the new note fell into the body
- files: scripts/everlast.py (`change_summary` sorts `+` before `~` before `-`), .claude-plugin/plugin.json (0.3.1)
- The body still lists every file in that order.

### C-20260918-2 · 2026-09-18 · Protocol 1.3, plugin 0.3.0: the vault asks once for a private remote (or creates one with gh); mode `repo` docs are committed and pushed at session end, with a pull request whenever the push is not certain; commit subjects list the files
- because: the owner's request (ask for a repository or permission to create a private one, back the notes up, and make the commits show what everlast adds; then, after a mode `repo` project turned out to have three unpushed commits carrying its docs, "really it should just be pushing commits, if it's not sure then a pull request instead"); L-002
- files: scripts/everlast.py (`vault remote [<url> | --create [name]]` with a visibility re-check; `project sync <repo> [--if-changed] [--detach] [--pr] [--dry-run]` with `project_git_state`, `docs_pull_request` in a temporary worktree, `commit_paths` that commits only the doc root; `project register --sync push|pr|off` kept across re-registration; `change_summary` for every commit subject, vault included; `status_lines` and `author_email` helpers; SessionStart reports a vault without a remote and a project's uncommitted or unpushed docs; SessionEnd runs `project sync --if-changed --detach`; `vault init` prints the back-up question), scripts/test_everlast.py (twenty-six new checks against local bare remotes: docs-only commits, empty remote, fast-forward push, behind-upstream pull request branch, sync off, re-register, vault remote), protocol/PROTOCOL.md §2 (backup paragraphs, the sure/not-sure rule) and §3, protocol/PORTABILITY.md, README §What you get, §Install and §Using the script, templates/INSTALL-PROMPT.txt step 2, skills everlast-vault (§Back it up), everlast-setup (§Step 3 sync choice), everlast-capture (§Prod mechanism), .claude-plugin/plugin.json (0.3.0)
- Sure means: upstream set, not behind after a fetch, every unpushed commit the user's own, push accepted. Otherwise the doc root's current state goes on an `everlast/docs-<host>-<stamp>` branch off the remote's default branch and a pull request is opened from it (gh when the remote is GitHub, else the compare URL), so no code travels and the user's working tree, branch and index are untouched. An empty remote is pushed to directly. Existing registrations without a `sync` key behave as `push`. Also fixed in passing: `shareable_changes` lost the first unstaged file of `publish` because `run()` strips the porcelain output (L-002).

### C-20260918-1 · 2026-09-18 · Protocol 1.2: documents link each other (index per folder, Related lines, relative markdown links, no wikilinks); plugin 0.2.1
- because: the owner's request (make AI-written doc sets navigable for a human in Obsidian as well as for agents; a set of markdown files should be a graph, reachable from an index, not a pile)
- files: protocol/PROTOCOL.md §8 (new paragraph; version line), protocol/DOC-TYPES.md §Rules that keep it small (paths rule narrowed to files outside the doc set; new "linked, not just filed" rule), templates/AGENTS.md.snippet (one bullet), .claude-plugin/plugin.json (0.2.1)
- The generated INDEX.md already made every entry reachable in two hops; the new rule adds the edges between entries and states why relative markdown links are the only form that works on GitHub, in VS Code and in graph editors alike. No script change: the lint still checks backticked paths; a link check on `Related:` lines is a candidate for a later release.

### C-20260917-2 · 2026-09-17 · `pull` from the official repository, SessionStart reports a clone that is behind, `publish` pushes to the official remote
- because: the owner's request ("point the local copy to the repo as the official version to check for updates and to pull request learnings back to"); a private fork's `origin` is not the official repository, so `publish` pushing to `origin` could never open the pull request it announced
- files: scripts/everlast.py (`official_remote`, `behind_official`, `cmd_pull`; SessionStart line; `publish` pushes to the official remote), README §Using the script, protocol/PROTOCOL.md §7, AGENTS.md (fork rules), scripts/test_everlast.py
- A plain clone has `origin` = official; a private fork adds `upstream` = official and keeps `origin` private. Both work the same way from the script's point of view.

### C-20260917-1 · 2026-09-17 · Protocol 1.1, plugin 0.2.0: public release at https://github.com/m4bwav/everlast; consent-gated contribution; cross-platform scripts with CI on three operating systems; inline `<private>` marker and provenance fields
- because: the owner's request (make everlast public the way evergreen was: research, latest protocol, cross-platform scripts, versions, tests, releases; ask consent before any automatic pull request); R-20260917-1 to R-20260917-3; the Evergreen Protocol 1.6 sections 8 and 10
- files: scripts/everlast.py (`contribute yes|no|status` stored in the user's config dir with DO_NOT_TRACK and CI as no; `publish` gated on it, carrying only LEARNINGS/RESEARCH/CHANGELOG/TESTS files as a draft pull request; SessionStart nudges until decided; `strip_private_blocks` on repo-safe writes; `--agent`/`--model` provenance; portability fixes from the audit), scripts/test_everlast.py (gate cases, private-block case), scripts/everlast-hook.sh (interpreter probing), protocol/PROTOCOL.md §5 and §7, protocol/PORTABILITY.md (Codex path, SessionEnd timeout, autoMemoryDirectory), README (releases, contribution, comparable tools, python3 note), templates/INSTALL-PROMPT.txt (the consent question), .github/workflows (tests matrix, release on tag), everlast.config.json (placeholder vault path in the public tree)
- The public repository started from a scrubbed single commit (no hostnames, no owner paths); the owner's private clone is a fork of it that pulls routinely and contributes general lessons only.

### C-20260913-1 · 2026-09-13 · Plugin created: protocol 1.0, four skills, everlast.py, hooks, vault, cross-tool packaging
- because: user request (an evergreen-style plugin so nothing learned across sessions, models and agent products is lost; user-level and per-project doc sets; an excluded-folder mode for repos that must not hold the docs; a repo-safe versus private split; encryption and other backups deferred); R-20260913-1 to R-20260913-8
- files: protocol/PROTOCOL.md, PRIVACY.md, DOC-TYPES.md, PORTABILITY.md; scripts/everlast.py (aidocs.py plus vault, registry, modes, tiers, privacy gate and scan, export, pack, sync, hooks), scripts/everlast-hook.sh, scripts/test_everlast.py; hooks/hooks.json; adapters/copilot/hooks.json; templates/; evals/; .claude-plugin/plugin.json and marketplace.json; everlast.config.json; skills/everlast-setup, everlast-capture, everlast-resume (absorbed from the ai-docs-* skills with their histories), everlast-vault (new)
- Decisions recorded in `ai-docs/decisions/`: absorb the ai-docs skills rather than depend on them; a separate private vault repository rather than data inside the plugin repo; excluded mode as a junction from the vault plus `.git/info/exclude`, with a lint re-check because Claude Code rewrites that file; privacy by rules first with a one-line question when borderline; evergreen pointer mode for every unit; encryption deferred.
