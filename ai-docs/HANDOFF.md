# Handoff

## Current state
Plugin 0.8.9 (2026-12-22). All five units were refreshed on 2026-12-21 and 2026-12-22. New in 0.8.9: `scan`, `lint` and the refusals mask the credentials they find and name file and line; the install notes for the Desktop app, the skills CLI, Betterleaks 2 and `age` are current; capture, setup and resume know what a stale convention in an instruction file does (arXiv 2612.33355). `python scripts/test_everlast.py` is the self-test (about 35 s, CI repeats it on three systems). Releases: raise both manifests, merge, push the tag; the workflow makes the release.

## In progress
- Suite re-runs owed for capture, resume and vault (their text changed on 2026-12-22, the descriptions did not). Trigger and decoy cases run natively for about 1 USD per skill; action cases need WSL2 (`scripts/eval-wsl.sh`, from PowerShell).
- The vault's action and outcome cases have never run.
- External score (LongMemEval-V2 or a STALE-style probe): planned, not built. `bench/` reports recall and contamination@5 on the bundled fixture.

## Decisions made this session
- Reports show a credential's kind, line and length, never the value; names and addresses stay readable because a reader has to judge them.
- The "trust the code" line in the pointer block stays although one study found no effect: it costs a line, and another study found a large one.
- The regex scan stays the privacy gate; Betterleaks is an optional second pass for credentials.
- Search stays lexical first ([decision](decisions/2026-09-23-search-is-lexical-bm25-plus-aliases-first-embeddings-deferre.md)); `maintain --apply` only archives and relinks; `recheck` stays read-only.

## Dead ends hit
- A shell heredoc collapses doubled backslashes in a Python patch script: write the script with an editor, or build the backslash with `chr(92)`.
- The self-test needs a git clone with a remote that points at the public repository; an unpacked archive fails in the publish and pull checks.

## Next single action
Run the trigger and decoy cases of capture, resume and vault, then add one action case for the vault that proves a sync by the commit it makes.
