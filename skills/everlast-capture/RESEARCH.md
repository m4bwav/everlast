# Research: everlast-capture

Findings that back [SKILL.md](SKILL.md). Changes they caused are logged in [CHANGELOG.md](CHANGELOG.md); procedural lessons live in [LEARNINGS.md](LEARNINGS.md); test runs and their evidence in [TESTS.md](TESTS.md); schedule and state in `evergreen.json`. Protocol: MAINTENANCE.md.

Topic: how AI coding agents capture session knowledge in modular, on-demand repo documentation. Tier `moderate`. Last refresh 2026-12-22 (four-track pass, quiet); next due per `evergreen.json`. This is the suite's research hub: `everlast-setup` and `everlast-resume` keep only the findings specific to their own claims and point here for the rest.

## Current understanding

- Always-on context has a measured cost and a narrow benefit. ETH Zurich (arXiv 2602.11988, rev. 2026-06-23; SWE-bench, several agents) found repo context files did not raise success and cost over 20% more tokens, while their *instructions* were followed well and their *repository overviews* were not useful; a Codex study of 124 PRs (arXiv 2601.20404) found AGENTS.md cut wall-clock 28.6% and output tokens 16.6%. Read together: keep always-on text short and rule-shaped, put everything else behind an index. This is the reason for the layers.
- Claude Code's auto-memory (code.claude.com/docs/en/memory, 2026-06) stores four typed notes (user, feedback, project, reference), loads the first 200 lines or 25KB of MEMORY.md (whichever comes first), and explicitly skips anything derivable from the codebase, anything the CLAUDE.md files already say, and "debugging fixes"; since 2.1.214 entries carry a `modified` timestamp, and a write near or over the limit now warns or errors (docs read 2026-09-27). Debugging dead ends, verified commands and decision rationale are therefore nobody's job by default; that is the gap this skill fills. `.claude/rules/` with `paths:` frontmatter gives path-scoped always-on rules; `/doctor` proposes CLAUDE.md trims; `InstructionsLoaded` hook logs which files loaded. Since 2.1.277 (2026-09-18) Claude Code reads a repository's AGENTS.md itself, but by default only when no CLAUDE.md or CLAUDE.local.md exists in the working directory or above; with one, only the CLAUDE.md files load unless CLAUDE.md imports AGENTS.md with an `@AGENTS.md` line, and a pointer written in prose loads nothing (Bedrock and telemetry-off sessions fixed in 2.1.281; a `claude-md-and-agents-md` value under the built-in `agents-md` plugin's `pluginConfigs`, user or managed settings only, loads both; `InstructionsLoaded` does not fire for an AGENTS.md read directly). Claude Code 2.1.283 added `/doctor prompt-audit`, which leads with stale paths, stale commands and contradicting instruction files: a native checker for the always-on layer, not for doc sets (R-20260927-3).
- Agent-maintained doc sets decay. A 391-session action study (arXiv 2606.19121) documents "index sickness": agent-kept indexes drifted from the files and the model fell back to self-referential reasoning. Hence a generated index (from frontmatter, never hand-edited) and a lint that runs at resume time.
- Shape: Karpathy's llm-wiki gist (2026-04, 5k stars in two weeks) settled the pattern of an immutable source layer, an LLM-owned wiki with `index.md`, an append-only `log.md`, and three operations (ingest, query, lint); Every's compound-engineering plugin (25.3k stars, 36 skills, 14 hosts by 2026-09-27; `ce-handoff` and Compound Packs added in September; v3.29.0 on 2026-09-25 lets a learning declare `retire_when`, R-20260927-2) writes learnings to `docs/solutions/` and plans to `docs/plans/` and has its planning skill read them back. The suite's folder names follow these so files stay portable.
- Handoff files are a commodity (mattpocock/skills `handoff`, softaworks session-handoff and clones): done, in progress, decisions with reasons, failed approaches, one next action, under 50 lines. Adopted as HANDOFF.md rather than re-invented. The most-installed handoff skills are deliberately temporary (mattpocock `handoff`, ~1.0M installs on 2026-10-17, about 7.9K a day, writes to the OS temp dir; `claude-handoff`, ~384K, starts a background session; compound-engineering's `ce-handoff` writes under /tmp with repo, branch and HEAD), so HANDOFF.md is the durable, versioned variant. Handoff Debt (arXiv 2606.02875, 724 takeover runs on small open models) measured notes cutting the successor's prompt tokens 42 to 63% against the repository alone; its schema carries the latest validation command and its evidence.
- Consolidation vocabulary comes from Anthropic's Dreams (the Managed Agents research preview, beta header `dreaming-2026-04-21`, announced 2026-05-19): merge duplicates, replace contradicted entries with the latest value, absolute dates, rebuild the index, and write a new store while leaving the input store untouched for review. Adopted as the prune pass, whose deterministic part is now `everlast.py maintain --apply`. Claude Code's "Auto Dream" never shipped (R-20260923-1), so nothing in Claude Code consolidates memory files on its own.
- Check before use is where the 2026 evidence points for a stored fix: agents check a memory's source about one time in five and act on superseded constraints about three times in four unless forced, and forcing the check adds 61 to 74 points; GitHub Copilot Memory cites code and re-validates it before use (R-20260923-2). So a solution must carry a proof the next session can re-run, a recheck date (`stale_after`), and the other names it will be searched by (`aliases`). A date is the wrong trigger for a workaround whose truth hangs on something outside the repo: compound-engineering's `retire_when` (PR #1772, from arXiv 2609.12039 "Reality Is the Final Verifier") names the outside change and a check for it, and a met condition counts as contradicting evidence (R-20260927-2).
- Prod mechanism: Claude Code has Stop (with `stop_hook_active`), SessionStart (stdout injected as context) and PreCompact hooks; Stop can block once with `{"decision":"block","reason":...}`. Copilot CLI hooks (`.github/hooks/*.json`) misfired per prompt in interactive mode until github/copilot-cli#991 was closed (2026-04-08); 1.0.87 (2026-09-21) merges sessionStart `additionalContext`, and since 1.0.86 custom agents read AGENTS.md or CLAUDE.md only with `include-custom-instructions: true`. The instruction-file line plus the skill description are the portable prods; the hook is a Claude Code extra.
- The first neutral benchmark of memory for coding agents, VibeMemBench (arXiv 2609.23570, 2026-09-20; 111 targets from 90 repositories; five open-weight solvers, no Claude or GPT; one community critique, jjakimoto/research-issues#1670, argues its memory-off and injection arms are not comparable), found four systems that ingest the full history beat memory-off in only 1 of 12 pairings, while injecting verified experience gave +0 to +4.5 points and fewer steps for every solver; 69.3% of failures were the fix buried in raw transcript, and the records that helped were about four or five lines with an explicit fix and a file, directory or identifier anchor. Before it, LoCoMo, LongMemEval and MemoryAgentBench tested conversational recall and vendor benchmarks were self-run. Evidence for this skill is self-made: the file exists with the required headings, the index line exists, and a repeat-task probe consults `solutions/` before re-experimenting. Linters for context files exist (cclint, YawLabs/ctxlint cross-references paths against the codebase) and shaped the dead-path check.
- Nothing in the MCP registry (`search=memory`, 30 servers, mostly hosted vector stores plus Letta) does this job; claude-mem (hook-driven transcript memory, large user base, stars unverified) is complementary, not a substitute: it stores observations, this stores curated, git-tracked, human-readable entries. Since 2026-09-06: claude-mem is at ~101.4k stars (v14.0.1, 2026-10-17: a work-state view, a paid TeamBrain team tier, opt-out telemetry; R-20261017-1); new file-first servers (bettermemory, memory-fabric, project-memory) have 0 to 1 stars; Funes claims transcript recall is cheaper than a written handoff on two tasks of its own authors'.

- Automatic skill creation (2026-09-06 pass): no shipped product installs a skill unasked (Gemini CLI's experimental Auto Memory drafts SKILL.md files into a `/memory inbox` for review); Anthropic's internal `/skillify` leaked as interactive community ports with tiny adoption, Every's `/ce-compound` writes solutions not skills, the "self-improving skills" Stop-hook pattern updates existing skills only. The literature is clear on the costs: triggering accuracy falls past roughly 64 to 128 skills (Dynamic Agent Skills survey), model-generated skills show non-trivial negative transfer without a baseline (arXiv 2605.23899), skills evolved in one context lose 4.8 to 7.5 points when moved (arXiv 2606.23127), and SkillOps-style merge/repair/retire keeps a library healthy where plain growth does not. Claude Code itself caps the skill listing at about 1% of context (default `skillListingBudgetFraction` 0.01, 1536 chars per description, least-invoked skills evicted silently; community-documented from source, not in the changelog) and ships `/skill-doctor` (2.1.261) for unused-skill and cost reports; since 2.1.299 `/reload-skills` re-sends the full skill list, which the release notes call the way to get skills back after compaction, so a skill can also drop out of view after a compaction (R-20261014-1); `/rewind` dropped the listing too until 2.1.301 fixed it (R-20261017-1), and since 2.1.304 compaction re-sends the list itself (R-20261023-1). Vercel measured skills unused in 56% of relevant tasks while an 8KB always-on index hit 100%. Policy adopted: evidence-gated, overlap-gated, budget-gated, repo-scoped, trial-until-tested, retire-on-non-use, one per session, report not ask.
- Lessons hold better as checks than as text: Cursor's `principle-encode-lessons-in-structure` skill ("the instruction is the symptom"), TRACE (arXiv 2606.13174: 57.5% of corrections still violated with memory-only storage; compiling them into runtime checks cuts that) and a study of instruction-file smells (arXiv 2606.15828: rules that belong in lint or CI in 62% of AGENTS.md and CLAUDE.md files). An eight-month single-project case study (arXiv 2609.05510) kept 59 of 154 decisions and 47 of 186 dead ends after triage: a store that ingests everything becomes noise.

## Open questions

- Does the 1% listing budget apply identically to plugin and junctioned skills, and is `/skill-doctor` output readable from a file? (Affects `skill-budget` accuracy and the rollback signal.) (resolved 2026-10-23, R-20261023-1) A compaction dropped the listing until 2.1.304, which re-sends it; `/rewind` did until 2.1.301.

- (resolved 2026-09-22) skills.sh install counts come from `skills.sh/api/search?q=<term>`; `/api/skills` returns 404.
- (resolved 2026-09-23) Auto Dream is not in Claude Code: a `/memory` toggle appeared in 2.1.81 (2026-03-20), `/dream` answered "Unknown skill: dream" (anthropics/claude-code#38461, 2026-03-24), and "dream" is absent from the changelog through 2.1.280 and from the memory docs (R-20260923-1). Dreams belongs to Managed Agents memory stores and never touches repo files, so the prune pass has nothing to defer to.
- (resolved 2026-09-22) Copilot CLI #991 was closed 2026-04-08, so a `sessionEnd` variant of the nudge hook for Copilot CLI is possible (everlast-setup).
- (resolved 2026-09-23) Excluded mode writes a CLAUDE.local.md, which stops Claude Code 2.1.277+ from reading the repository's AGENTS.md unless it imports it; everlast-setup Step 5 now puts `@AGENTS.md` first in CLAUDE.md and in excluded mode's CLAUDE.local.md (everlast-setup C-20260923-1), and the contradiction is cleared.
- HANDOFF sections: add `Last verified (command and result)` and branch/HEAD lines, as the Handoff Debt schema and `ce-handoff` do? That is a protocol DOC-TYPES change, not this skill's to make alone.
- (resolved 2026-09-27) A hand-written pointer in `~/.codex/memories/` is not safe: OpenAI's docs call the files generated state and say to keep required guidance in AGENTS.md, and Phase 2 of the consolidation has a model rewrite MEMORY.md (R-20260927-1). The Codex pointer goes in `~/.codex/AGENTS.md`.
- Should `retire_when` become a frontmatter field that `note` writes and `recheck` runs, as compound-engineering does? SKILL.md now asks for a `Retire when:` line in the body; the field is a script and DOC-TYPES change for the plugin (R-20260927-2).
- (resolved 2026-09-27) Update and supersede eval cases: the plugin-evals docs name `tool_used` on `Edit`, or a content grader, for a file the run only edited (R-20260927-4). The cases are not written yet.
- Does a Stop-hook nudge measurably raise capture rate without annoying the user? Watch the use log and the user's reaction; retire the hook if `harmful` climbs.
- (resolved 2026-09-22) The Karpathy gist is karpathy/442a6bf555914893e9891c11519de94f (2026-04-04, 5k+ stars); claude-mem ~94.5k stars.

## Search plan

Four tracks; every refresh runs at least one query on each (scope each to the period since the last refresh; add the year). Protocol §4 explains the tracks and how tooling, practice and testing findings are judged.

Subject (the goal and the latest thinking on reaching it):

- `code.claude.com/docs/en/memory` (auto-memory types, what it skips, MEMORY.md limits, rules dir) and `code.claude.com/docs/en/hooks` (Stop, SessionStart, PreCompact fields)
- `site:arxiv.org AGENTS.md OR "context file" coding agent study <year>`; follow-ups to 2602.11988 and 2601.20404
- `"progressive disclosure" OR "just-in-time" context agent documentation <year>`; `agent decision record OR ADR agents <year>`
- `karpathy llm wiki <year>` and derivatives; `agents.md spec changes <year>`
- Official forums, announcements first, then known issues since `last_checked`: anthropics/claude-code issues (no Discussions; `gh search issues -R anthropics/claude-code memory OR AGENTS.md --sort updated`), github.com/orgs/community/discussions/categories/copilot-conversations, forum.cursor.com/c/announcements/latest.json, community.openai.com/c/codex/latest.json. Staff posts are primary, user posts are leads.
- `skill library size accuracy OR "negative transfer" agent skills <year>` (2607.10113 follow-ups); `claude code skill listing budget skillListingBudgetFraction`; `claude code changelog skill-doctor`

Tooling (skills, plugins, MCP servers, scripts, knowledge graphs built for this subject):

- `path:SKILL.md handoff OR "session notes" OR "lessons learned" OR "docs/solutions"` on GitHub code search sorted by recently updated; `npx skills find handoff`, `npx skills find documentation`; skills.sh install counts via `skills.sh/api/skills`
- github.com/EveryInc/compound-engineering-plugin releases (`docs/solutions` shape); mattpocock/skills handoff; claude-mem releases
- `https://registry.modelcontextprotocol.io/v0/servers?search=memory` and `?search=knowledge`

Practice (how others use AI agents on this goal, and everything in between):

- `"how I use" OR "my workflow" "claude code" OR codex OR cursor docs OR "lessons learned" OR handoff <year>`; hn.algolia.com `agent memory file` by date
- `site:arxiv.org agent "documentation" OR "knowledge base" longitudinal OR "action research" coding <year>`
- `site:anthropic.com/engineering OR site:simonwillison.net OR site:latent.space memory OR "context engineering" <year>`

Testing (how work on this subject is verified, and how skills for it are tuned):

- `cclint OR ctxlint OR AgentLint releases <year>` (context-file linters); `"context file" ablation with without docs agent <year>`
- `path:SKILL.md documentation test OR eval` on GitHub; promptfoo `file-exists` or trajectory assertions for coding agents
- `LongMemEval OR MemoryAgentBench OR BEAM <year>` only to confirm none covers repo-doc reuse

Best sources (primary first): code.claude.com/docs (memory, hooks), arxiv.org (2602.11988, 2601.20404, 2606.19121 and citing papers), github.com repos named above, platform.claude.com (Dreams), docs.github.com (Copilot CLI hooks), promptfoo.dev/docs. Noisy: SEO "2026 guide to CLAUDE.md" pages, vendor memory benchmarks read alone, Medium (403), scraped skill mega-directories.

Refresh notes (2026-09-27): skills.sh `q=learnings` is noise (inflated counts), `q=handoff` and `q=memory` work; compound-engineering releases plus PR pages are high yield; code.claude.com/docs/en/plugin-evals for grader advice; jczhu.com for Codex memory internals; GitHub code search needs auth from the researcher and was skipped.

Refresh notes (2026-09-22): `skills.sh/api/search?q=` for install counts; the MCP registry's `updated_since`; HN Algolia with `numericFilters=created_at_i>` a date; GitHub release tag pages (the raw Claude Code CHANGELOG starts at 2.1.269); raw.githubusercontent.com instead of blob or tree URLs, which return 404 to fetchers; developers.openai.com/codex now redirects to learn.chatgpt.com. Noisy: SEO "AGENTS.md guide" pages.

## Findings log

### R-20261222-1 · 2026-12-22 · Subject: stale conventions, fact-level edits, a source per fact
- Summary: everlast-protocol:R-20261222-2 and everlast-protocol:R-20261222-3 (2612.33355, 2612.33038, 2612.28144). For this skill: a convention written into `AGENTS.md` is the text most worth keeping true, an update changes only the fact that changed, and a merged entry names the source of each fact. Tooling, practice and testing: nothing new for capture (everlast-protocol:R-20261222-4).
- Track: subject, tooling, practice, testing
- Sources: https://arxiv.org/abs/2612.33355, https://arxiv.org/abs/2612.33038, https://arxiv.org/abs/2612.28144
- Magnitude: 0.25
- Applied: C-20261222-1

### R-20261218-1 · 2026-12-18 · Quiet (shared pass with the plugin)
- R-20261218-1 in the plugin RESEARCH.md: Claude Code 2.1.347 no longer overwrites MEMORY.md lines another session added, so mirroring a pointer into native memory is safe beside a parallel session. No SKILL.md change.
- Magnitude: 0.1
- applied: note only

### R-20261216-1 · 2026-12-16 · Pointer: steering docs with test-enforced examples (arXiv:2609.05364)
- Summary: SMART (arXiv:2609.05364) suggests a doc that steers agents carry a worked example with exact values a test enforces, and that struggles of sub-agents be logged per doc to find rewrites; full note in chainwright:R-20261216-3.
- Track: practice. Sources: https://arxiv.org/abs/2609.05364
- magnitude 0.1 · applied: none

### R-20261204-1 · 2026-12-04 · Practice: bug-receipt status line (VERIFIED, PARTIAL, BLOCKED) is already covered
- Summary: github/awesome-copilot `skills/bug-receipt` (MIT, last commit 2026-08-14) closes a defect with a seven-row receipt (problem, baseline, root cause, change, proof, gaps, evidence source) and a status VERIFIED, PARTIAL or BLOCKED, plus a Node validator for a JSON form whose invariants say VERIFIED needs an observed baseline, a located cause, a change, all checks passed and no gaps. This skill already demands the same proof in a different shape: a solution needs `## Verified by` (lint warns when missing), `recheck` reads it, `verify --failed` records a failed recheck, and `evergreen-tune` ends each `C-` entry with `verified: <evidence>` or `verified: none`. Measured 2026-12-04 over the solution entries in the local repositories and worktrees: 47 files, 10 without a `Verified by` heading, 3 distinct entries once worktree copies are folded (one has no headings, one uses `## Verify`, one is a reference page filed as a solution), and lint already flags all three. Nothing measured would change with a status word; the one idea worth keeping is the evidence-source marker (executed now, supplied, mixed). Revisit if a recheck ever reuses a fix whose proof was only supplied by the user.
- Track: practice. Sources: https://github.com/github/awesome-copilot/tree/main/skills/bug-receipt
- magnitude 0.1 · applied: none

### R-20261120-1 · 2026-11-20 · Quiet (shared pass with the plugin)
- Summary: covered by the plugin's R-20261120-1: Claude Code 2.1.322 to 2.1.330 quiet on memory files; claude-mem 16 is a UI release. Nothing changes this skill. Tooling, practice, testing: nothing new.
- Magnitude: 0.1
- applied: none

### R-20261103-1 · 2026-11-03 · Quiet check
- Summary: Claude Code 2.1.311 to 2.1.317 touch compaction (PreCompact output cap 10,000 characters, idle compaction in VS Code and Desktop, earlier summary kept when compaction shortens its request) but nothing on how a capture is written or where; claude-mem v15.9.0 privacy fix noted at plugin level. Subject, tooling, practice, testing: nothing that changes the skill. Sources: https://github.com/anthropics/claude-code/releases/tag/v2.1.317, https://github.com/thedotmack/claude-mem/releases/tag/v15.9.0.
- Magnitude: 0.1
- Applied: none

### R-20261030-1 · 2026-10-30 · Quiet check, all tracks
- Summary: nothing newer since last_checked for everlast-capture; subject, tooling, practice, testing: nothing new. Sources: web searches (Claude Code changelog, arXiv agent memory, Dependabot changelog, npm compromises).
- Magnitude: 0
- Applied: none

Newest first. One entry per material finding; a quiet refresh gets one entry saying so. `Track` is subject, tooling, practice, or testing.

### R-20261106-1 · 2026-11-06 · Quiet; takeover benchmark lead
- Summary: arXiv 2611.07307, "Take It From Here: Evaluating Coding Agents On Project Takeover" (submitted 2026-11-05, abstract read 2026-11-06; ReqMemBench), exists as described; the abstract says about 5% of attempts fully deliver. The 4.95% figure came from the listing, so check the paper before citing that exact number. Claude Code 2.1.318 compaction fix only.
- Track: testing. Sources: https://arxiv.org/list/cs.SE/new
- magnitude 0.1 · applied: none

### R-20261023-1 · 2026-10-23 · Quiet for capture: compaction no longer drops skills from the listing; the code-beats-doc rule lands in resume and the pointer block
- Summary: Claude Code 2.1.304 (10-19) sends the skill list again after compaction and `/reload-skills` now sends only new or changed skills, which answers this unit's open question: a compaction alone no longer takes a skill out of view (the 1% listing budget still evicts). 2.1.309: a nested CLAUDE.md over the size limit loads only its start. Nothing on auto-memory, MEMORY.md or the Stop and SessionEnd hooks through 2.1.310. arXiv 2610.30571 (stale instruction files override the code in 90% of choices; one sentence reverses it) is about reading, so it changed everlast-resume Step 3 and the pointer block, not capture's writing rules; capture's existing rule to supersede a fix that changed already covers the follow-up. Tooling: handoff 1,036,580 installs, claude-mem v15 three-step recall, compound-engineering v3.32.0 (nothing on `docs/solutions`): nothing new to adopt. Practice: HN memory launches of the week (Mnemolith, TenseMem, Renor) all low engagement. Testing: nothing new.
- Track: subject, tooling, practice, testing
- Sources: https://github.com/anthropics/claude-code/releases/tag/v2.1.304, https://github.com/anthropics/claude-code/releases/tag/v2.1.309, https://arxiv.org/abs/2610.30571, https://skills.sh/api/search?q=handoff, https://github.com/thedotmack/claude-mem/releases/tag/v15.0.0
- Magnitude: 0.15
- Applied: RESEARCH.md only (Current understanding: automatic skill creation; Open questions)

### R-20261017-1 · 2026-10-17 · Quiet: Claude Code 2.1.300 to 2.1.302 leave capture's claims alone; `/rewind` was a second way skills left the listing; handoff passes 1M installs
- Summary: 2.1.300 to 2.1.302 change nothing in auto-memory, MEMORY.md limits, what auto-memory skips, AGENTS.md loading or the Stop `decision: block` contract. 2.1.301 fixed skills no longer being listed to the model after `/rewind`, a second listing-loss path beside compaction (`/reload-skills`); 2.1.300 fixed SessionEnd hooks sometimes not running on exit with a background command alive. The hooks docs say a Stop hook that times out lets the session stop (plugin RESEARCH.md R-20261017-1). Tooling: mattpocock `handoff` 1,001,489 installs (+23.7K in three days, about 7.9K a day), `claude-handoff` 396,676, both still temporary; claude-mem v14.0.1 (101.4k stars) adds a paid team tier and telemetry, still transcript memory; compound-engineering v3.31.0 nothing on `docs/solutions`; bettermemory (0 stars) checks a memory's cited paths and symbols against git, a reference only. Practice: Cursor staff advise AGENTS.md pointers over copies (everlast-protocol:R-20261017-3). Testing: nothing new for capture.
- Track: subject, tooling, practice, testing
- Sources: https://github.com/anthropics/claude-code/releases/tag/v2.1.301, https://github.com/anthropics/claude-code/releases/tag/v2.1.300, https://skills.sh/api/search?q=handoff, https://github.com/thedotmack/claude-mem/releases, https://github.com/0Mattias/bettermemory
- Magnitude: 0.15
- Applied: C-20261017-1 (RESEARCH.md Current understanding, Open questions, Search plan)

### R-20261014-1 · 2026-10-14 · Quiet: Claude Code 2.1.299 leaves capture's claims alone; handoff installs keep climbing
- Summary: Claude Code 2.1.299 (the only release since 2.1.296) changes nothing in auto-memory, MEMORY.md limits, what auto-memory skips, AGENTS.md loading or the Stop `decision: block` contract; `/reload-skills` now says it re-sends the full skill list after compaction (noted under the listing-budget bullet), and plugin hooks that can block an action now fail closed (plugin RESEARCH.md R-20261014-1, open question there). `claude plugin eval` gains `disallowed_tools`, a candidate for keeping a subagent from doing the capture outside the traced run in the next tuning round. Tooling: mattpocock `handoff` 977.8K installs, `claude-handoff` 384.1K (both still temporary); claude-mem v13.36 to v13.39 hardens hooks and privacy, still transcript memory; compound-engineering v3.30.5 and Agent Memory Repo unchanged for capture. Practice: small HN launches on retention and provenance, no discussion. Testing: nothing new beyond the eval field.
- Track: subject, tooling, practice, testing
- Sources: https://github.com/anthropics/claude-code/releases/tag/v2.1.299, https://skills.sh/api/search?q=handoff, https://github.com/thedotmack/claude-mem/releases, https://github.com/EveryInc/compound-engineering-plugin/releases
- Magnitude: 0.15
- Applied: C-20261014-1 (RESEARCH.md Current understanding: handoff counts, skill listing)

### R-20261011-1 · 2026-10-11 · Quiet: practitioners and papers back writing during the task, rewriting facts and keeping provenance
- Summary: the period's most discussed post (Liao, "agents don't need memory, they need documentation", 311 HN comments) and Harbor's reply describe what capture already does: write notes during the task, rewrite facts rather than append, review in git, gate entries. arXiv 2609.30813 (gating admission on a claim's declared source type cuts false-claim adoption from 97-99% to 6-9%) backs the `(verified ...)` stamp and the source line. Cognition's Agent Memory Repo keeps per-bullet `[source; added]`, the same idea. The built-in AGENTS.md plugin is now `cc-plugin-agents-md@builtin` (old ID still read). Tooling: nothing new for capture; testing: nothing new.
- Track: practice, subject
- Sources: https://liao.gg/blog/agents-dont-need-memory, https://gethrbr.com/blog/do-agents-need-memory, https://arxiv.org/abs/2609.30813, https://github.com/AgentMemoryRepo/agentmemoryrepo, https://code.claude.com/docs/en/memory
- Magnitude: 0.15
- Applied: none (RESEARCH.md only)

### R-20261003-1 · 2026-10-03 · Quiet on all four tracks: install baselines, Claude Code 2.1.285 to 2.1.288, over-trusted stale memory
- summary: Subject: Claude Code 2.1.288 loads path-scoped rules and nested CLAUDE.md on Write and Edit as well as Read, and runs synced plugins' SessionStart hooks in cloud sessions; 2.1.286 stops attaching a folder's CLAUDE.md twice after resume or compaction (plugin R-20261003-1). The Memory Trust Gap (arXiv 2609.01852) found stale stored values used 92 to 100% of the time when they looked current, and metadata such as dates restoring larger models: support for the `stale_after` and `Verified by:` rules, nothing new to write (plugin everlast-protocol:R-20261003-2). Tooling: mattpocock `handoff` 908.5K installs, `claude-handoff` 340.6K; claude-mem v13.29.0 (95.3k stars); compound-engineering 3.30.x changed nothing in `docs/solutions` (3.30.2 lists all knowledge-track problem types in the `ce-compound` template). Practice: lessons-learned and "capture the pattern as a skill" posts restate known patterns; Skillsync moves transcripts, not curated entries. Testing: nothing new (sjnims/cc-plugin-eval generates trigger scenarios; `claude plugin eval` stays). Nothing adopted.
- track: subject, tooling, practice, testing
- sources: https://code.claude.com/docs/en/changelog, https://arxiv.org/abs/2609.01852, https://skills.sh/api/search?q=handoff, https://github.com/thedotmack/claude-mem/releases, https://github.com/EveryInc/compound-engineering-plugin/releases, https://github.com/sjnims/cc-plugin-eval
- magnitude: 0.15
- applied: none (Current understanding numbers updated; C-20261003-1)

### R-20260927-5 · 2026-09-27 · Quiet on tooling and practice: install and star baselines, new memory servers with no adoption
- summary: Tooling: mattpocock `handoff` 875.6K installs (about 4.7K a day since 2026-09-22), `claude-handoff` 319.9K; claude-mem v13.28.0, 94.8k stars; new registry memory servers since 2026-09-22 (memory-boost with markdown and `review_by` drift reports, repo-memory-mcp, Provena, Cairn) have no adoption; agents-lint (15 stars) lints Claude memory files. Practice: no dated practitioner case study since 2026-09-22; one critique of VibeMemBench's arm comparability; Memory-Skill Isomorphism (arXiv 2609.16669, n=8, post-selected) stores lessons inside a skill. Nothing adopted.
- track: tooling, practice
- sources: https://skills.sh/api/search?q=handoff, https://github.com/thedotmack/claude-mem/releases, https://registry.modelcontextprotocol.io/v0/servers?search=memory&updated_since=2026-09-22T00:00:00Z, https://github.com/jjakimoto/research-issues/issues/1670, https://arxiv.org/abs/2609.16669
- magnitude: 0.1
- applied: none (Current understanding numbers updated)

### R-20260927-4 · 2026-09-27 · Testing: the plugin-evals docs name the grader for files a run only edited
- summary: code.claude.com/docs/en/plugin-evals now says `file_exists` misses files Claude only edited and advises grading the contents or `tool_used` on `Edit`. That closes the gap R-20260922-7 left for update and supersede cases. Hooks re-checked the same pass with no change (Stop `decision: block` with `stop_hook_active`, SessionStart `additionalContext`, SessionEnd 1.5 s); the Copilot CLI merge of sessionStart `additionalContext` was 1.0.87 (2026-09-21), not 1.0.88.
- track: testing, subject
- sources: https://code.claude.com/docs/en/plugin-evals, https://code.claude.com/docs/en/hooks, https://raw.githubusercontent.com/github/copilot-cli/main/changelog.md
- magnitude: 0.35
- applied: none yet (Open questions: the update and supersede cases are to be written); Current understanding version corrected

### R-20260927-3 · 2026-09-27 · Subject: Claude Code 2.1.283 `/doctor prompt-audit`; memory docs add limit warnings and the CLAUDE.md skip
- summary: 2.1.283 added `/doctor prompt-audit` (also `/checkup prompt-audit`), whose report leads with stale paths, stale commands and contradicting instruction files across CLAUDE.md, skills, agents and commands. It covers the always-on layer, not doc sets, so it complements `everlast.py lint`. The memory docs now add that auto-memory skips what CLAUDE.md already says, warn or error near the MEMORY.md limit, and stamp `modified`; the AGENTS.md default is unchanged, Bedrock and telemetry-off sessions were fixed in 2.1.281, and a `claude-md-and-agents-md` setting exists.
- track: subject, testing
- sources: https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md (2.1.283, 2.1.281), https://code.claude.com/docs/en/memory
- magnitude: 0.3
- applied: C-20260927-1 (SKILL.md Step 5, the lint paragraph)

### R-20260927-2 · 2026-09-27 · Tooling: compound-engineering v3.29.0 lets a learning name its retirement condition (`retire_when`)
- summary: PR #1772 (merged 2026-09-24, released in v3.29.0 on 2026-09-25) adds an optional `retire_when` to compound-engineering learnings: the outside change that would retire the lesson (an upstream bug fixed, a tool version) and a check for it that does not touch the repo; `ce-compound-refresh` treats a met condition as contradicting evidence, not age. Source idea: arXiv 2609.12039. For everlast, `stale_after` is a date and cannot tell the next session a bug was fixed. Response: adopt the idea in the writing rules now (a `Retire when:` line under `## Fix`, same name for portability); a frontmatter field the script writes and `recheck` runs is left to the plugin.
- track: tooling
- sources: https://github.com/EveryInc/compound-engineering-plugin/pull/1772, https://github.com/EveryInc/compound-engineering-plugin/releases/tag/compound-engineering-v3.29.0
- magnitude: 0.4
- applied: C-20260927-1 (SKILL.md Step 5, Check-before-use rules, the `stale_after` bullet)

### R-20260927-1 · 2026-09-27 · Subject: Codex memories are generated state; the consolidation pass rewrites MEMORY.md
- summary: OpenAI's memories doc (now at learn.chatgpt.com) says to treat the memory files as generated state, not to rely on editing them by hand, and to keep required guidance in AGENTS.md or checked-in docs. A source-level write-up (jczhu, 2026-08-25, commit 8444cf6) shows Phase 2 has a model rewrite `MEMORY.md` and `memory_summary.md` with no protection for hand-written lines. So SKILL.md's pointer into "Codex memories" can vanish; the pointer belongs in `~/.codex/AGENTS.md`. Resolves the open question.
- track: subject
- sources: https://learn.chatgpt.com/docs/customization/memories.md?surface=app, https://jczhu.com/blog/codex-memory-internals/
- magnitude: 0.4
- applied: C-20260927-1 (SKILL.md Step 5, the user-tier pointer paragraph)

### R-20260923-2 · 2026-09-23 · Subject: check before use changes what a capture must hold
- summary: The plugin's R-20260923-2 (Copilot Memory re-validates cited code before use, merge rate 90% against 83%; forcing a source check added 61 to 74 points in 2608.25553; read-only re-checking lifted a pass rate from 39% to 73% in 2609.11060) and everlast-protocol:R-20260923-3 (lexical search with aliases holds up at this scale) change the write side: a solution's Verified-by must be a command the next session can re-run, every entry carries `stale_after` (Open Knowledge Format v0.2's name), other names go in `aliases`, `Related:` links carry a label, and a fact in a multi-fact entry can carry its own `(verified YYYY-MM-DD)` stamp.
- track: subject, practice
- sources: https://docs.github.com/en/copilot/concepts/agents/copilot-memory, https://arxiv.org/abs/2608.25553, https://arxiv.org/abs/2609.11060, https://github.com/GoogleCloudPlatform/open-knowledge-format
- magnitude: 0.45
- applied: C-20260923-1 (SKILL.md Step 5: the search before writing, verify on update, note flags, Check-before-use rules; Outcome)

### R-20260923-1 · 2026-09-23 · Subject: correction, Claude Code "Auto Dream" never shipped; Dreams is the Managed Agents research preview
- summary: This file said consolidation vocabulary came from Dreams "and Claude Code's Auto Dream", and asked whether Auto Dream was GA. A `/memory` toggle appeared in Claude Code 2.1.81 (2026-03-20); `/dream` returned "Unknown skill: dream" (anthropics/claude-code#38461, 2026-03-24); "dream" is absent from the changelog through 2.1.280 and from the memory docs. Dreams is the Managed Agents research preview (beta header `dreaming-2026-04-21`, blog 2026-05-19): it reads a store plus 1 to 100 session transcripts and writes a new store, never the input one. The prune pass's vocabulary stands; its source was misattributed.
- track: subject
- sources: https://github.com/anthropics/claude-code/issues/38461, https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md, https://code.claude.com/docs/en/memory, https://platform.claude.com/docs/en/managed-agents/dreams, https://claude.com/blog/new-in-claude-managed-agents
- magnitude: 0.3 (a stated fact was wrong; only an open question depended on it)
- applied: C-20260923-1 (RESEARCH.md Current understanding and Open questions)

### R-20260922-7 · 2026-09-22 · Testing: the suite's trace matchers were stale; in-place updates are invisible to `file_exists`
- summary: evals.json action-1 and promote-1 still matched `aidocs.py`, which the absorption into everlast renamed, so only their alternative branch could pass. `claude plugin eval`'s `file_exists` counts only files created during the run, so an in-place update of an entry cannot be proven that way.
- track: testing
- sources: https://code.claude.com/docs/en/plugin-evals
- magnitude: 0.35
- applied: C-20260922-2 (evals action-1 and promote-1 matchers; update and supersede cases left as an open question)

### R-20260922-6 · 2026-09-22 · Practice: turn lessons into checks; keep the store selective
- summary: Cursor's official `principle-encode-lessons-in-structure` skill, TRACE (arXiv 2606.13174) and a study of instruction-file smells (arXiv 2606.15828) converge: a rule that a linter, test, type or hook can hold should become that check, with one line naming it. A single-project case study (arXiv 2609.05510) kept about a third of its extracted decisions and a quarter of its dead ends after triage.
- track: practice
- sources: https://www.skills.sh/cursor/plugins/principle-encode-lessons-in-structure, https://arxiv.org/abs/2606.13174, https://arxiv.org/abs/2606.15828, https://arxiv.org/html/2609.05510
- magnitude: 0.4
- applied: C-20260922-2 (SKILL.md Step 3 rule 1; evals selectivity-1)

### R-20260922-5 · 2026-09-22 · Subject: VibeMemBench, the first neutral benchmark of memory for coding agents
- summary: 111 targets from 90 repositories: four full-history memory systems beat memory-off in 1 of 12 pairings; injected verified experience helped every solver (+0 to +4.5 points, fewer steps); 69.3% of failures were a fix buried in raw transcript; helpful records were four or five lines with an explicit fix and an anchor (file, directory or identifier). Five open-weight solvers only.
- track: subject
- sources: https://arxiv.org/abs/2609.23570
- magnitude: 0.5
- applied: C-20260922-2 (SKILL.md Writing rules; Current understanding)

### R-20260922-4 · 2026-09-22 · Subject: handoff notes cut takeover cost; the popular handoff skills are temporary
- summary: Handoff Debt (arXiv 2606.02875 v2, 724 takeover runs) measured 42 to 63% fewer successor prompt tokens with notes than with the repository alone; raw traces solved more but were over-trusted; its schema carries the latest validation command and its evidence. skills.sh: mattpocock `handoff` ~852K installs (OS temp dir), `claude-handoff` ~305K (background session), compound-engineering `ce-handoff` (/tmp, repo, branch, HEAD). Response: point; a `Last verified` HANDOFF section is left to a protocol change.
- track: subject, tooling
- sources: https://arxiv.org/abs/2606.02875, https://skills.sh/api/search?q=handoff, https://github.com/EveryInc/compound-engineering-plugin/releases
- magnitude: 0.35
- applied: RESEARCH.md only (Current understanding; Open questions)

### R-20260922-3 · 2026-09-22 · Subject: Claude Code 2.1.277 reads AGENTS.md, but only when no CLAUDE.md or CLAUDE.local.md exists
- summary: The memory docs: with an AGENTS.md and a CLAUDE.md or CLAUDE.local.md in the working directory or above, only the CLAUDE.md files load (default `claude-md-or-agents-md`); a CLAUDE.md that imports `@AGENTS.md` includes it; a pointer in prose loads nothing; adding a CLAUDE.local.md switches AGENTS.md reading off. MEMORY.md loads the first 200 lines or 25KB. The most discussed item of the period on HN.
- track: subject
- sources: https://code.claude.com/docs/en/memory (read 2026-09-22), https://github.com/anthropics/claude-code/releases/tag/v2.1.277
- magnitude: 0.5
- applied: C-20260922-2 (SKILL.md Prod mechanism; Current understanding); contradiction flagged on everlast-setup (Step 5 and the excluded-mode CLAUDE.local.md)

### R-20260922-2 · 2026-09-22 · Subject: Copilot CLI hook bug fixed; Gemini CLI drafts skills for review
- summary: github/copilot-cli#991 closed 2026-04-08; 1.0.88 merges sessionStart `additionalContext`; since 1.0.86 custom agents read instruction files only with `include-custom-instructions: true`. Gemini CLI's experimental Auto Memory mines idle sessions (3 hours, 10+ user messages) into SKILL.md drafts in `/memory inbox`, never editing the repository's GEMINI.md.
- track: subject
- sources: https://api.github.com/repos/github/copilot-cli/issues/991, https://raw.githubusercontent.com/github/copilot-cli/main/changelog.md, https://geminicli.com/docs/cli/auto-memory/
- magnitude: 0.25
- applied: RESEARCH.md only (Current understanding; Open questions)

### R-20260922-1 · 2026-09-22 · Tooling: new memory servers and claude-mem; nothing adopted
- summary: claude-mem ~94.5k stars (v13.25.3, 2026-09-21). New file-first servers since the last check (bettermemory, memory-fabric, project-memory) have 0 to 1 stars; Funes indexes transcripts and claims recall beats a written handoff on two tasks of its authors'. None displaces this skill; note only.
- track: tooling
- sources: https://registry.modelcontextprotocol.io/v0/servers?search=memory&updated_since=2026-09-06T00:00:00Z, https://github.com/0Mattias/bettermemory, https://huggingface.co/blog/funes
- magnitude: 0.15
- applied: note only

### R-20260906-7 · 2026-09-06 · Testing: trigger-eval method, cross-skill decoys, linters for shape but none for overlap
- Summary: agentskills.io and skill-creator converge on about 20 queries (8 to 10 triggers, 8 to 10 near-miss decoys), three runs each, pass at trigger rate 0.5, 60/40 split, five iterations, 1024-char description limit; the missing piece everywhere is using sibling skills' trigger prompts as decoys to catch competition. skill-lint, skillscheck and cclint check frontmatter and bloat; none detects two skills competing for one prompt. Applied: promote-scan's keyword overlap gate and the "sibling triggers as decoys" rule in Step 4b.
- Track: testing
- Sources: https://agentskills.io/skill-creation/optimizing-descriptions, https://github.com/anthropics/skills/tree/main/skills/skill-creator, https://github.com/himself65/skill-lint, https://github.com/Swival/skillscheck
- Magnitude: 0.4
- Applied: C-20260906-4

### R-20260906-6 · 2026-09-06 · Tooling and practice: nothing auto-creates skills unasked; the listing budget and /skill-doctor bound the cost
- Summary: Claude Code 2.1.261 added `/skill-doctor` (unused skills and context cost). The skill listing budget (`skillListingBudgetFraction` 0.01, `skillListingMaxDescChars` 1536, env `SLASH_COMMAND_TOOL_CHAR_BUDGET`; about 75 to 150 tokens per description; least-invoked evicted silently) is community-documented from source. Anthropic's internal `/skillify` leaked 2026-03; ports (0xMH/claude-skillify, 7 installs) are interactive with no duplicate check. superpowers `writing-skills` gives the create/don't-create rules (non-obvious, reusable, not regex-enforceable, not a project convention) and budgets (description under 500 chars, hot skills under 200 words). Developers Digest's `/reflect --auto` Stop hook updates existing skills with confidence tiers and never creates. Vercel (2026-01): skills unused 56% of the time, an 8KB AGENTS.md index 100%; broad knowledge always-on, skills for explicit workflows. Measured here: 58 skills visible, about 7.6k description tokens, over the 200K-window budget. Applied: budget gate, destination rule, one-per-session, report-not-ask.
- Track: tooling
- Sources: https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md, https://claudefa.st/blog/guide/mechanics/skill-listing-budget, https://github.com/0xMH/claude-skillify, https://github.com/obra/superpowers/blob/main/skills/writing-skills/SKILL.md, https://www.developersdigest.tech/blog/self-improving-skills-claude-code, https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals
- Magnitude: 0.7
- Applied: C-20260906-4

### R-20260906-5 · 2026-09-06 · Subject: skill-library research sets the gates (size cliff, negative transfer, trial-then-promote, merge/retire)
- Summary: Dynamic Agent Skills survey (arXiv 2607.10113): accuracy declines sharply past about 64 to 128 skills; realistic distractors erase curated-skill gains; PSN reverts a tentative skill when success on three recent tasks drops over 20%; most systems admit candidates as trial skills. Model-generated skills show non-trivial negative transfer, extractor quality independent of scale (arXiv 2605.23899). Procedural-memory refinement gains 3.7 to 6.7 points in-context but loses 4.8 to 7.5 across contexts (arXiv 2606.23127): repo-scope by default. SkillOps (arXiv 2605.13716) holds about 80% at 2000 skills with merge, repair, retire and validator operators; microsoft/SkillOpt gates every edit on held-out selection. Applied: rule of three on distinct dates, trial flag, baseline requirement, repo scope, retire on non-use.
- Track: subject
- Sources: https://arxiv.org/html/2607.10113v1, https://arxiv.org/pdf/2605.23899, https://arxiv.org/abs/2606.23127, https://arxiv.org/html/2605.13716v1, https://github.com/microsoft/SkillOpt
- Magnitude: 0.6
- Applied: C-20260906-4

### R-20260906-4 · 2026-09-06 · Testing: no benchmark for doc-driven relearning; context-file linters exist
- Summary: LoCoMo, LongMemEval, BEAM and MemoryAgentBench measure conversational recall, not repo-doc reuse; mem0 and cognee pages are self-benchmarks. Promptfoo's coding-agent guide reads files after the run but has no file-exists assertion. cclint (CLAUDE.md, skills, hooks) and YawLabs/ctxlint (cross-references context files against the codebase to catch stale paths) are the closest checkers. Applied as the suite's own evals (file with headings, index line, repeat-task probe) and as the dead-path and budget checks in `everlast.py lint`.
- Track: testing
- Sources: https://www.promptfoo.dev/docs/guides/evaluate-coding-agents/, https://mem0.ai/blog/ai-memory-benchmarks-in-2026, https://github.com/felixgeelhaar/cclint, https://github.com/YawLabs/ctxlint
- Magnitude: n/a (initial)
- Applied: C-20260906-1

### R-20260906-3 · 2026-09-06 · Tooling: compound-engineering, handoff skills, Dreams, claude-mem, hooks; nothing in the MCP registry
- Summary: EveryInc/compound-engineering-plugin (24.9k stars) captures learnings to `docs/solutions/` and plans to `docs/plans/`, root configurable, and recalls them in its plan skill; the closest maintained implementation, so folder names were aligned and setup points at it when present. Handoff skills (mattpocock/skills, softaworks/agent-toolkit, several clones) share one shape (done, in progress, decisions and reasons, failed approaches, next single action, under 50 lines), adopted as HANDOFF.md. Anthropic Dreams (`dreaming-2026-04-21`) and Claude Code Auto Dream define consolidation (merge, supersede, absolute dates, rebuild index); adopted as the prune pass. claude-mem is hook-driven transcript memory (stars from secondary sources), complementary. Claude Code hooks: Stop with `stop_hook_active`, SessionStart stdout injected, PreCompact cannot inject; Copilot CLI hooks fired per prompt (github/copilot-cli#991, 2026-01). MCP registry `search=memory`: 30 servers, hosted vector stores and Letta, none a git-tracked doc set.
- Track: tooling
- Sources: https://github.com/EveryInc/compound-engineering-plugin, https://github.com/mattpocock/skills/blob/main/skills/productivity/handoff/SKILL.md, https://github.com/softaworks/agent-toolkit/blob/main/skills/session-handoff/SKILL.md, https://platform.claude.com/docs/en/managed-agents/dreams, https://github.com/jl-cmd/claude-dream, https://www.augmentcode.com/learn/claude-mem-65k-stars, https://code.claude.com/docs/en/hooks, https://github.com/github/copilot-cli/issues/991, https://registry.modelcontextprotocol.io/v0/servers?search=memory
- Magnitude: n/a (initial)
- Applied: C-20260906-1

### R-20260906-2 · 2026-09-06 · Practice: agent-kept indexes decay (391-session study); ADR-for-agents conventions
- Summary: Zhang et al. (arXiv 2606.19121) followed a month-long Copilot project across 391 sessions: agent-maintained indexes drifted from the files ("index sickness") and the model retreated to self-referential reasoning once the symbolic layer grew past a threshold; they catalogue the failed strategies. Applied as: the index is generated from frontmatter, never hand-edited, and `everlast-resume` lints and prunes. me2resh/agent-decision-record and Codex-CLI ADR write-ups (2026-04-28) give decisions a stable format (status, context, decision, consequences, supersedes) and have agents check `docs/adrs/` before architecture choices; applied as the decisions layer headings.
- Track: practice
- Sources: https://arxiv.org/abs/2606.19121, https://github.com/me2resh/agent-decision-record, https://codex.danielvaughan.com/2026/04/28/codex-cli-architecture-decision-records-adr-automated-governance/
- Magnitude: n/a (initial)
- Applied: C-20260906-1

### R-20260906-1 · 2026-09-06 · Subject: context files cost more than they help unless rule-shaped; auto-memory skips fixes and rationale; llm-wiki shape
- Summary: ETH Zurich (arXiv 2602.11988, rev. 2026-06-23) found developer-committed context files did not improve SWE-bench success and cost over 20% more, with instructions followed and overviews ignored; the Codex PR study (arXiv 2601.20404) found the opposite on cost when the file is short and rule-shaped. Claude Code memory docs define the four auto-memory types, the 200-line MEMORY.md load, `.claude/rules/` path scoping, and state that auto-memory skips derivable facts and debugging fixes. Karpathy's llm-wiki (2026-04) fixed the index + append-only log + lint shape, with llm-atomic-wiki and a v2 gist adding atom layers and contradiction detection. Applied as the derivable gate, the routing table, the layer budgets, the generated INDEX.md and log.md.
- Track: subject
- Sources: https://arxiv.org/abs/2602.11988, https://arxiv.org/html/2601.20404v2, https://code.claude.com/docs/en/memory, https://github.com/cablate/llm-atomic-wiki, https://gist.github.com/rohitg00/2067ab416f7bbe447c1977edaaa681e2
- Magnitude: n/a (initial; the largest single finding would score 0.8 against a naive "put it all in CLAUDE.md" design)
- Applied: C-20260906-1
