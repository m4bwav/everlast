# AGENTS.md

Rules for any agent working in this repository (the Everlast Protocol plugin). Claude Code reads this through `CLAUDE.md`; Copilot, Codex and Cursor read it directly.

## What this is

An agent plugin (Claude Code, Copilot, Codex, Cursor, Gemini CLI) whose skills keep what AI sessions learn in two tiers of markdown with a privacy split. Spec: `protocol/PROTOCOL.md`. Script: `scripts/everlast.py` (stdlib only, fails soft). Tests: `python scripts/test_everlast.py`.

## Rules

- Delta edits only. Append `C-` entries to `CHANGELOG.md`, `R-` to `RESEARCH.md`, `L-` to `LEARNINGS.md`; never regenerate a log. The logs merge by union across machines.
- Skills stay under 200 lines and carry a Step 0 freshness check and a Maintenance section (evergreen pointer mode). Descriptions start with what the skill does and name the sibling that owns nearby requests.
- No personal data in this repository: no vault content, no machine paths beyond `everlast.config.json`, no names. The vault is a separate private repository.
- Bump `version` in `.claude-plugin/plugin.json` and the root `plugin.json` together (`everlast.py` reads the first; the self-test fails when they differ). After a change to skills, hooks or scripts, Claude Code needs a marketplace update, uninstall and install to see it.
- Run `python scripts/test_everlast.py` (`python3` on macOS and Linux) before committing a script change; CI repeats it on Linux, macOS and Windows.
- Skills link `references/protocol/X.md`, never `../../protocol/`: edit `protocol/`, then run `python scripts/sync-skill-refs.py`. The copies under `skills/*/references/protocol/` are generated (Agent Skills linters reject links that leave the skill folder); CI fails when one drifts.
- Commit messages name the entries added (`everlast: C-20260913-2, L-003`).

## everlast (session knowledge, load on demand)

- `ai-docs/INDEX.md` lists what past sessions learned here (solutions with verified commands, decisions with reasons, plans). At the start of a task, scan it and open only the entries whose title or tags match (no line matches: `python scripts/everlast.py search "<key terms>"`); read `ai-docs/HANDOFF.md` when continuing unfinished work (everlast-resume skill).
- Before acting on an entry marked `(recheck due)`, run `everlast.py recheck <entry>`, re-run its Verified-by command when that is read-only or safe, and record `verify` or `verify --failed`; a fix that changed is superseded, never reused blindly. When an entry, or this file, disagrees with the code, follow the code, name each mismatch in your reply, and record `verify --failed` on the entry.
- Before finishing a task that hit a dead end, verified a non-obvious command, made a design choice, or taught you something about the user, record it (everlast-capture skill, or `everlast.py note` / `handoff`); rewrite `HANDOFF.md` when work is left unfinished. Say "nothing to record" when that is true.
- Anything naming a person, an internal host or name, a credential, or an opinion about people goes to the private sidecar (`--private`), never here. Lessons about the user or this machine go to the user tier (`--user`).
- Rules go in this file, system layout in CODEMAP.md; the doc set holds only what could not be re-derived from the code in a minute.
