# Research: everlast-resume

Findings that back [SKILL.md](SKILL.md). Changes they caused are logged in [CHANGELOG.md](CHANGELOG.md); procedural lessons live in [LEARNINGS.md](LEARNINGS.md); test runs and their evidence in [TESTS.md](TESTS.md); schedule and state in `evergreen.json`. Protocol: MAINTENANCE.md.

Topic: how agents retrieve and consolidate prior session knowledge from repo docs (progressive disclosure, index-first loading, memory consolidation passes). Tier `moderate` (moderate until the 2026-09-23 check moved it). Last refresh 2026-12-22 (the code wins over a stale doc, adopted in Step 3); next due per `evergreen.json`. The suite's shared findings live in `../everlast-capture/RESEARCH.md`; this file keeps what this skill's own claims depend on.

## Current understanding

- Index-first, entries on demand is the pattern every current source converges on: Claude Code loads MEMORY.md's first 200 lines and topic files on demand; Karpathy's llm-wiki queries through `index.md`; skill folders themselves are progressive disclosure (description, then body, then references). Loading more than the matching two or three entries is the measured cost without the benefit (everlast-capture:R-20260906-1).
- Doc sets that nobody re-verifies decay. The 391-session study (arXiv 2606.19121) shows agent-kept indexes drifting and the agent trusting its own earlier notes over the code, and 2026 studies measured how rarely agents check on their own: about one source check in five, superseded constraints acted on about three times in four, and 61 to 74 points gained when the check is forced (R-20260923-2). Hence Step 3: before acting on a stale entry, `recheck` it (read-only: stale or not, cited files changed in git, its proof), re-run the proof only when that is safe, and record `verify`, or `verify --failed` and supersede. GitHub Copilot Memory does the same with code citations.
- Consolidation is a defined operation now (Anthropic Dreams, the Managed Agents research preview: merge duplicates, replace contradicted entries with the latest value, absolute dates, rebuild the index, write a new store and leave the input for review; ACE-style delta updates with helpful/harmful tagging in the evergreen plugin's own research). Claude Code's "Auto Dream" never shipped (R-20260923-1). The prune pass copies that vocabulary and the "entry by entry, never regenerate" rule; its deterministic, reversible part (archive and relink) is `everlast.py maintain --apply`, and the judgment items stay with the agent.
- An index line matches only the words its author chose. When none matches, `everlast.py search` (BM25 over title, aliases, tags, summary and body) finds what the index words differently; lexical search held up against vector search in 2026 tests at this scale (R-20260923-2).
- Handoff files work when they are replaced, not appended, and end in one next action (the handoff skill family, everlast-capture:R-20260906-3). A SessionStart hook can inject HANDOFF.md so the resume skill does not read it twice.
- No benchmark measures doc reuse for coding agents in general (VibeMemBench, everlast-capture:R-20260922-5, is the first neutral memory benchmark); this skill's evidence is the file reads in the trace, a `recheck` before the first edit, and the changed index and log after a prune. The plugin's `bench/` scores the retrieval step (index scan against search) as a regression floor.

## Open questions

- (resolved 2026-09-23) Claude Code's Auto Dream never shipped (R-20260923-1); there is nothing to defer to. `maintain` covers the deterministic part of the prune pass.
- What lint threshold (five findings, 25 log entries) actually triggers a useful prune rather than churn? Adjust from use.
- Whether a repeat-task probe (same failing command in two fresh sessions) can be run cheaply enough to become a standing eval.
- Does Step 3 hold up in use: how often does an agent run `recheck` on a `(recheck due)` entry without being told, and how often does a safe re-run of a stored proof turn up a stale fix? The `recheck` eval case measures the first; it needs a sandboxed (Linux or macOS) runner for `claude plugin eval`.

## Search plan

Four tracks; every refresh runs at least one query on each (scope each to the period since the last refresh; add the year). Protocol §4 explains the tracks and how tooling, practice and testing findings are judged.

Subject (the goal and the latest thinking on reaching it):

- `code.claude.com/docs/en/memory` (MEMORY.md load rules, AGENTS.md loading); `platform.claude.com managed agents dreams`; `docs.github.com copilot memory` (validation before use, expiry)
- `stale memory OR "superseded constraint" OR revocation agent benchmark <year>` (follow-ups to 2605.06527, 2608.25553, 2609.11060)
- `"progressive disclosure" agent context loading <year>`; `agent memory consolidation dedupe supersede <year>` (ACE, MemSkill follow-ups)

Tooling (skills, plugins, MCP servers, scripts, knowledge graphs built for this subject):

- `path:SKILL.md resume OR "pick up" OR consolidate OR prune memory` on GitHub sorted by recently updated; jl-cmd/claude-dream and grandamenium/dream-skill releases
- compound-engineering-plugin `ce-plan` recall behaviour (how it reads `docs/solutions`)

Practice (how others use AI agents on this goal, and everything in between):

- `site:arxiv.org agent notes OR memory "self-referential" OR drift longitudinal coding <year>` (follow-ups to 2606.19121)
- `"claude code" resume session handoff workflow <year>`; hn.algolia.com `agent memory decay` by date

Testing (how work on this subject is verified, and how skills for it are tuned):

- `"context file" ablation repeat task agent docs <year>`; `LongMemEval OR MemoryAgentBench code <year>` (still conversational only?)
- `path:SKILL.md memory consolidation test OR eval` on GitHub

Best sources (primary first): code.claude.com/docs, platform.claude.com (Dreams), arxiv.org 2606.19121 and citing papers, github.com/EveryInc/compound-engineering-plugin, the evergreen plugin's RESEARCH.md (memory consolidation literature). Noisy: vendor memory benchmarks read alone.

## Findings log

### R-20261222-1 · 2026-12-22 · Subject: the code-wins sentence is contested
- Summary: everlast-protocol:R-20261222-2. 2612.33355 saw no effect of "trust the code" in the system prompt (12.5% with and without it on Haiku, 16.7% against 13.9% on Sonnet, one run per cell), where 2610.30571 reported a turn from 90% to 91% the other way with a user-level sentence. Both may hold; the rule stays and gains an action: look at one place in the code that already uses the convention.
- Track: subject
- Sources: https://arxiv.org/abs/2612.33355, https://arxiv.org/abs/2610.30571
- Magnitude: 0.2
- Applied: C-20261222-1

### R-20261218-1 · 2026-12-18 · Quiet (shared pass with the plugin)
- R-20261218-1: Claude Code 2.1.348 presents MEMORY.md as recall, not rules, matching resume reading ai-docs as the record and native memory as pointers. No SKILL.md change.
- Magnitude: 0.1
- applied: note only

### R-20261030-1 · 2026-10-30 · Quiet check, all tracks
- Summary: nothing newer since last_checked for everlast-resume; subject, tooling, practice, testing: nothing new. Sources: web searches (Claude Code changelog, arXiv agent memory, Dependabot changelog, npm compromises).
- Magnitude: 0
- Applied: none

Newest first. One entry per material finding; a quiet refresh gets one entry saying so. `Track` is subject, tooling, practice, or testing.

### R-20261106-1 · 2026-11-06 · Quiet; takeover benchmark lead
- Summary: arXiv 2611.07307, "Take It From Here: Evaluating Coding Agents On Project Takeover" (submitted 2026-11-05, abstract read 2026-11-06; ReqMemBench), may fit the planned external score. skills.sh baseline: handoff 1,103,333 installs, claude-handoff 461,289.
- Track: testing. Sources: https://arxiv.org/list/cs.SE/new
- magnitude 0.1 · applied: none

### R-20261023-1 · 2026-10-23 · Subject: a doc that disagrees with the code wins nine times in ten unless one sentence says otherwise; Step 3 adopts the rule
- Summary: arXiv 2610.30571 (v1 2026-10-22): with a stale instruction file, Claude Code and Codex CLI followed the file over the existing code in 90.1% of choices (Claude Code noticed the conflict in 79 of 80 runs and followed the file anyway); one user-level sentence giving the code precedence and asking for each inconsistency to be reported moved that to 91.4% following the code and every run reporting the conflicts. Step 3 forced checks only for entries already stale by date or by cited-file changes; an entry that is fresh by date but contradicts the code was not covered. Response: adopt; Step 3 now says the code wins, the mismatch is named and the entry gets `verify --failed`, and the pointer block carries the same sentence (everlast-protocol:C-20261023-1). Also since 10-11 (everlast-protocol:R-20261014-1, everlast-protocol:R-20261017-1, everlast-protocol:R-20261023-2): Claude Code 2.1.304 re-sends the skill list after compaction and stops re-sending it on resume; nothing changes Step 2's index-first order. Tooling: claude-mem v15 makes index, inspect, fetch its default recall, the same order as Step 2 (note). Testing: arXiv 2610.30698 (validity-state corruption costs 30 to 41 points, an oracle check restores it) backs Step 3; nothing new for the suite.
- Track: subject, practice, tooling, testing
- Sources: https://arxiv.org/abs/2610.30571, https://github.com/WenJing95/stale-docs-data (conditions/B_fix.md, numbers.md), https://github.com/anthropics/claude-code/releases/tag/v2.1.304, https://github.com/thedotmack/claude-mem/releases/tag/v15.0.0, https://arxiv.org/abs/2610.30698
- Magnitude: 0.45
- Applied: C-20261023-1 (SKILL.md Step 3)

### R-20261011-1 · 2026-10-11 · Quiet: resume-side fixes in Claude Code 2.1.293 and 2.1.295; reading docs goes with less testing
- Summary: 2.1.295 stops an async SessionStart hook's unchanged context being re-added on every resume; 2.1.293 fixes Claude treating its own pre-compaction actions as done, and rules now load when a file is viewed with `cat` or `grep` in Bash; 2.1.290 attaches a subdirectory AGENTS.md when a file under it is @-mentioned. arXiv 2608.20195 (agent-facing files are 60.5% of agents' documentation reads; reading goes with less immediate testing, adjusted OR 0.39) supports forcing `recheck` and `verify` before acting. Tooling, practice and testing otherwise quiet (see the plugin's R-20261011-1 to 3).
- Track: subject, testing
- Sources: https://code.claude.com/docs/en/changelog, https://arxiv.org/abs/2608.20195
- Magnitude: 0.15
- Applied: none (RESEARCH.md only)

### R-20261003-1 · 2026-10-03 · Subject, testing (minor): stale memory is over-trusted unless flagged or pre-resolved; resume no longer double-loads CLAUDE.md
- Summary: The Memory Trust Gap (arXiv 2609.01852, 2026-09-01, Qwen3 0.6B to 8B): the stale stored value was used 92 to 100% of the time when it looked current and did worse than no memory; exposing metadata restored the larger models, and only resolving the conflict before retrieval restored the small ones. That backs Step 3 as written (the index's `(recheck due)` flag is the metadata; `maintain` archiving superseded entries is the pre-resolution) and adds nothing to do. Human-inspired memory architecture (arXiv 2605.08538, Microsoft Research): deduplication-based consolidation drove most of the quality gain (97.2% retention precision, 58% smaller store), support for merge candidates first in the prune pass. Claude Code 2.1.286 (2026-09-30) no longer attaches a folder's CLAUDE.md a second time after resume or compaction; 2.1.288 SessionStart hooks from synced plugins now run in cloud sessions, so the HANDOFF injection reaches them. Since 2026-09-23 the plugin also recorded the installPath probe, hidden-text neutralisation and the eval hillclimbing guide (plugin everlast-protocol:R-20260929-1 to 3): none changes this skill's steps. Tooling and practice: no resume or consolidation skill with adoption or evals appeared (claude-mem v13.29.0 adds a work-state list; compound-engineering 3.30.x unchanged in recall). Testing: nothing new; the `recheck` trigger question stays open.
- Track: subject, testing
- Sources: https://arxiv.org/abs/2609.01852, https://arxiv.org/abs/2605.08538, https://code.claude.com/docs/en/changelog, https://github.com/thedotmack/claude-mem/releases
- Magnitude: 0.2
- Applied: note (C-20261003-1)

### R-20260923-2 · 2026-09-23 · Subject: check before use and search change how a task starts
- Summary: From the plugin's R-20260923-2 and everlast-protocol:R-20260923-3. GitHub Copilot Memory re-validates every memory against the current code before use and expires unused ones (pull-request merge rate 90% with memory, 83% without). Agents checked a memory's source about one episode in five and acted on a superseded constraint 74.7 to 77.3% of the time; forcing the check added 61 to 74 points (2608.25553). Probing the environment with read-only tools to re-check stored memories lifted a pass rate from 39% to 73% (2609.11060); the best system in STALE recognised 55.2% of invalid memories (2605.06527). On retrieval, grep beat vector search in 8 of 8 harness and model pairs when results came back inline (2605.15184), and semantic search helps most added on top of grep (Cursor, +12.5%). Applied: Step 2 runs `search` before concluding nothing was recorded; Step 3 checks a stale entry before acting on it, re-running its proof only when that is safe; Step 4 records with `verify`; Step 5 starts with `maintain`.
- Track: subject, testing
- Sources: https://docs.github.com/en/copilot/concepts/agents/copilot-memory, https://arxiv.org/abs/2608.25553, https://arxiv.org/abs/2609.11060, https://arxiv.org/abs/2605.06527, https://arxiv.org/abs/2605.15184, https://cursor.com/blog/semsearch
- Magnitude: 0.6 (the skill trusted a `verified:` date and told the agent to judge it; the evidence says the check has to be forced)
- Applied: C-20260923-1

### R-20260923-1 · 2026-09-23 · Subject: correction, Claude Code "Auto Dream" never shipped
- Summary: This file named "Anthropic Dreams / Auto Dream" as the source of the consolidation vocabulary and asked whether Auto Dream was GA. A `/memory` toggle appeared in Claude Code 2.1.81 (2026-03-20); `/dream` returned "Unknown skill: dream" (anthropics/claude-code#38461, 2026-03-24); "dream" is absent from the changelog through 2.1.280 and from the memory docs. Dreams is the Managed Agents research preview (beta header `dreaming-2026-04-21`, blog 2026-05-19) and works on Managed Agents memory stores. The vocabulary stands; the attribution and the open question were wrong.
- Track: subject
- Sources: https://github.com/anthropics/claude-code/issues/38461, https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md, https://code.claude.com/docs/en/memory, https://platform.claude.com/docs/en/managed-agents/dreams, https://claude.com/blog/new-in-claude-managed-agents
- Magnitude: 0.3
- Applied: C-20260923-1 (RESEARCH.md Current understanding, Open questions, Search plan)

### R-20260906-1 · 2026-09-06 · Initial research (all four tracks, shared with the suite)
- Summary: The pass that created the suite is logged in everlast-capture:R-20260906-1 to everlast-capture:R-20260906-4. Specific to this skill: index-first loading with a cap of two or three entries, the re-verify/supersede feedback loop as the answer to index sickness, the Dreams-shaped prune pass, HANDOFF injected by SessionStart so it is not read twice, and the absence of any benchmark for doc reuse (evidence is trace reads and changed files).
- Track: subject
- Sources: https://code.claude.com/docs/en/memory, https://platform.claude.com/docs/en/managed-agents/dreams, https://arxiv.org/abs/2606.19121, https://github.com/cablate/llm-atomic-wiki
- Magnitude: n/a (initial)
- Applied: C-20260906-1
