---
name: everlast-vault
description: "Run the everlast vault, the git repository of what agents learned for and about the user across machines and tools: create it, back it up to a private remote, sync it, run the privacy check before notes reach a shared repo, bring everlast to a new machine or agent product, list registered projects. Use on 'install everlast on a new machine', 'back up the vault', 'sync the vault', 'is the vault behind', 'scan for private info', 'export the skills to Copilot', 'where is the vault', or when the session-start line says it is missing or behind. One codebase is everlast-setup."
---

# everlast vault (one private repository, every machine, every tool)

Outcome: the vault exists, is a git repository with a private remote, is current on this machine, and the plugin is installed in every agent product the user runs here. Evidence: `everlast.py vault status` output, `git log` in the vault, `claude plugin list`, the exported skill folders.

## Step 0: freshness (every use, one read)

Read `evergreen.json` next to this file. If `verify_at_use` is true, re-check the listed `volatile_claims` first. If `contradiction` is set or today is on or after `next_due`, say so in one line, do the task, then run `evergreen-refresh` in the same session. If `tests.failing` is non-empty, say so and run `evergreen-tune` after the task.

`EVERLAST` means `python "<plugin>/scripts/everlast.py"` with an absolute path (`python` on Windows, `python3` on macOS and Linux; stdlib, 3.9+). Portability details per tool: [references/protocol/PORTABILITY.md](references/protocol/PORTABILITY.md).

## Create or find the vault

```
EVERLAST vault where                       # plugin root, vault path, registry, config
EVERLAST vault init [--path P] [--owner N] # scaffold user/ (INDEX, HANDOFF, log, layers, PROFILE.md, ENVIRONMENTS.md), registry.json, config/redact.txt, git init
```

The path comes from `EVERLAST_VAULT`, then `everlast.config.json` at the plugin root (a string or a per-OS map), then `~/everlast-vault`. Keep it off the OS drive when the user has said so. An existing vault on another machine: `git clone <private remote> <path>` instead of `init`, then set the config.

## Back it up (ask once)

```
EVERLAST vault remote                      # the remote, or none plus the question to ask
EVERLAST vault remote <url>                # a private repository the user already has: set origin, push
EVERLAST vault remote --create [name]      # gh repo create --private in the user's account, push, re-check that it is private
```

A vault on one disk is a single point of loss, and the remote's commit history is where the user sees what agents have been writing. So when `vault init` or the SessionStart line says the vault is local only, ask once, in one sentence: the URL of a private repository they already have, or permission to create one (default name `everlast-vault`, always private, `gh auth login` first if `gh` is not signed in). Push nothing until the user answers. Never accept a public remote: the vault names people and machines by design. If the host cannot make a private repository, leave the vault local and say so. Evidence: the `push: ok` line, then `vault status` showing the remote and `ahead 0`.

## Keep it current

```
EVERLAST vault status                      # projects, user-tier entries, remote, dirty, ahead/behind, redact patterns
EVERLAST vault sync [--if-changed] [--message M]   # add, commit, pull --rebase, push; fails soft, never force-pushes; sets a dead index.lock aside
```

The SessionEnd hook runs `sync --if-changed --detach` in Claude Code, and `project sync` for a mode `repo` project (commits its `ai-docs/` alone, pushes the branch when it is sure, opens a pull request when it is not; the rule is in [PROTOCOL.md](references/protocol/PROTOCOL.md) section 2 and the choice is made in `everlast-setup`). Other tools: run `sync` at the end of a session that wrote to the vault, or rely on the next Claude Code session. A rebase conflict is left for a human (`git status` in the vault); the append-only logs merge by union so conflicts are rare. Commit subjects list the files changed (`+new ~changed -gone`), so `git log --oneline` in the vault or the project reads as a record of what was written.

## Privacy scan

```
EVERLAST scan <repo>            # scans <repo>/ai-docs (or a file or folder) for emails, tokens, credentials, @handles, phone numbers, people by role, opinions about people, and every pattern in <vault>/config/redact.txt
```

Run it before a commit that includes a repo-safe doc set, before the vault's first push to a new remote, and when the user asks. It also reports hidden text (invisible characters and tags imitating agent markup, the injection shape in [PRIVACY.md](references/protocol/PRIVACY.md), Hidden text). A credential is reported by kind, line and length, never repeated, so the report is safe in a transcript or a CI log. After a `sync` that pulled another machine's commits, `EVERLAST lint <repo> --user` checks the user tier, and `EVERLAST clean <folder>` removes what it finds. A hit is moved to the private sidecar (`everlast-capture`, `--private`) or redacted; the lint runs the same scan. Add names of coworkers, customers, internal hostnames and codenames to `config/redact.txt` (one regex per line) the first time they come up; that file lives only in the vault. Rules: [PRIVACY.md](references/protocol/PRIVACY.md). The scan is the gate because no credential scanner looks for people, opinions or internal names; for credentials alone, Betterleaks (the Gitleaks author's successor; Gitleaks now takes security fixes only) is an optional second pass where it is installed: `betterleaks fs <path> --redact` on 2.x, `betterleaks dir <path> --redact` on 1.x (2.x has no `dir`: it stops with an error about targets and exit code 1, the same code as "found something"). On 2.x never add `-v`: it no longer means verbose but validate, which sends the credentials it found to their providers to try them. Pattern scanners share blind spots at token boundaries, such as a key ending in a hyphen or wrapped in backticks (arXiv 2609.02983).

## A new machine or a new agent product

1. Clone both repositories: the plugin (`git clone https://github.com/m4bwav/everlast`, or the user's fork of it, under the local marketplace root, `~/claude-plugins` or the user's projects folder) and the vault to the path the config names. The vault is private: `gh auth login` once.
2. Claude Code: `claude plugin marketplace add <plugin clone dir>` (the repo carries its own `.claude-plugin/marketplace.json`; a marketplace that already lists it just needs `claude plugin marketplace update`), then `claude plugin install everlast-protocol@everlast --scope user`, `claude plugin list`. Hooks come with it. A plugin installed from a local clone like this loads in place in the CLI, the VS Code extension and, since Claude Desktop 2.37337.1 (2026-11-13), the Desktop app's Code tab: skill edits load live or with `/reload-skills`; plugin changes after the user types `/reload-plugins` at the desktop (unavailable over Remote Control: start a fresh session there); a new session only for hooks, MCP or settings the reload missed, see quirkwright rule 5. `installPath` in `claude plugin list --json` names a `cache/` copy either way (L-001), so check what the session loaded: the `Read from:` line in `claude plugin list`, the "Base directory" line a skill prints when it loads, or `CLAUDE_PLUGIN_ROOT` inside a hook. If that is the clone, nothing to do; if it is under `cache/`, update an old Desktop app first, else run `claude plugin marketplace update <marketplace>`, `claude plugin uninstall everlast-protocol@<marketplace> --keep-data`, `claude plugin install everlast-protocol@<marketplace> --scope user`. An install from a git URL is always a cached copy; update it with `claude plugin update` after a version bump. Since 2.1.339 Claude Code asks before it edits a plugin that it loaded from a local folder.
3. Cowork: `EVERLAST pack` writes `everlast-protocol.plugin` (a zip of the plugin folder); Customize > Plugins > Add > Upload plugin. Cowork loads plugin hooks (claude.com/docs/plugins/platform-support, read 2026-09-27), but not in every chat: users report that many interactive cloud chats start as a tool server only, where hooks run for some and not for others, while scheduled tasks run them (anthropics/claude-code#107077, open, no staff answer; one user counted 7 of 11 chats without hooks on 2026-12-08). Whether the SessionEnd `sync` reaches the vault from there is untested too, so Step 0 in each skill and a `sync` at the end of a session that wrote to the vault stay the mechanism there. A plugin installed on the claude.ai account also loads in Claude Code as `everlast-protocol@synced` when signed in to claude.ai (not in a session on `CLAUDE_CODE_OAUTH_TOKEN`, and in the Desktop app's WSL sessions account skills do not arrive, #102813); where a local install exists, the local one wins.
4. Copilot CLI and VS Code, Codex, OpenCode, Windsurf, Cursor and Gemini CLI: `EVERLAST export ~` puts the four skills under `~/.agents/skills/` (junctions on Windows, symlinks elsewhere; `--copy` for a real copy), which all six read (each tool's skills docs, 2026-09-27). Do not also link them into `~/.cursor/skills` or `~/.gemini/skills`, which can list each skill twice; the one exception is Cursor's Cloud Agents, which sync only `~/.cursor/skills`. Cursor also reads `~/.claude/skills` and `~/.codex/skills`, so a machine with those can still list twice; the IDE has a third-party toggle, the CLI does not. `npx skills@1.11.0 add m4bwav/everlast -g -a <agent> -y` is the community alternative (run 2026-12-22 for Codex: it copies the four skills to `~/.agents/skills`); keep the version pinned, and to one at least a week old. Then paste `templates/AGENTS.md.snippet` into the repo's `AGENTS.md` (`templates/copilot-instructions.md.snippet` for Copilot) so the always-on pointer exists there too.
5. Verify: `EVERLAST vault status` (remote set, clean; none: the back-up question above), `EVERLAST project list`, one `everlast-resume` in a project.
6. Record the machine: a section in `<vault>/user/ENVIRONMENTS.md` (what is installed, paths, what works), logged `--user`.

The one-paste prompt for all of this is `templates/INSTALL-PROMPT.txt`.

## Projects

`EVERLAST project list` shows every registered project with its mode and path; `EVERLAST project status <repo>` shows one. Registering is `everlast-setup`. A project that moved: re-run register from the new path (the slug is kept when the old path is gone).

## Later: encryption and other backups

Not built yet, by decision (see the plugin's `ai-docs/decisions/`). When needed: `git-crypt` (slow-moving, 0.8.0 in 2025-09) encrypts chosen paths transparently in git; `sops` with `age` recipients is active but treats markdown as binary, so encrypted notes no longer diff (make the keys with `age` 1.4 or newer: its default is post-quantum keys, it warns about the older kind, and sops 3.13.3 reads the new ones); `gocryptfs` mounts a whole folder agents read transparently but has had no release since 2024-08 and needs `cppcryptfs` on Windows. The vault's layout does not change either way.

## Output

The command outputs named above; for a new machine, a five-line report: plugin installed where, vault path and remote, projects registered, skills exported to which tools, ENVIRONMENTS.md updated.

## While working: capture learnings

If the user corrects you, the same error happens twice, a workaround is found, or an environment fact is discovered, write it to `LEARNINGS.md` now (check existing entries first). If a learning proves a claim above wrong, fix it here, log it in `CHANGELOG.md`, and set `contradiction` in `evergreen.json`.

## Maintenance

This skill is evergreen (topic: cross-tool installation of agent skills and plugins, private git-backed knowledge stores, redaction and encryption at rest for agent notes; tier `moderate`). Files: `evergreen.json`, [RESEARCH.md](RESEARCH.md), [CHANGELOG.md](CHANGELOG.md), [LEARNINGS.md](LEARNINGS.md), [TESTS.md](TESTS.md) with `evals/evals.json`. Protocol: the installed evergreen plugin ([MAINTENANCE.md](MAINTENANCE.md)).
