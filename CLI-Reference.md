# CLI Reference

Every MCP tool has a CLI equivalent, so an agent that only has a shell can use
Logos too. `logos help <command>` shows one command and `logos help all` shows
every form. Where `[project]` is optional, it defaults to the project of the
directory you are in.

## The handoff

| Command | What it does |
| --- | --- |
| `logos note [project] <what you did>` | Record a line of progress. It stays uncommitted until you checkpoint |
| `logos checkpoint [project] [flags]` | Record where you stopped, as a note in the vault |
| `logos resume [project]` | Pick up where the last agent left off. At a terminal it first asks which conversation you mean |
| `logos resume <project> <id\|name>` | Just one conversation: its folder id, a checkpoint, or part of its intent. If several match, they are listed |
| `logos context <task> [--project p] [--budget n]` | Everything bearing on a task, within a token budget |
| `logos tried <approach> [--project p]` | Has this already been ruled out? |
| `logos tried <approach> --ruled-out <what happened> [--layer L] [--scope S]` | Record a dead end now, without waiting for a checkpoint |
| `logos why <file> [--limit N]` | What was being decided when this file was touched |
| `logos ledger [project]` | Write the project's long-term history (decisions, superseded decisions, dead ends, open questions) to `sessions/<project>/ledger.md` |

`checkpoint` flags: `--task`, `--intent`, `--state`, `--next`, `--decided`,
`--verified`, `--failed`, `--blocker`, `--ran`, `--question`, `--file`,
`--agent <name>`, `--handoff <agent>`. Repeat `--decided`, `--verified`,
`--failed`, `--blocker`, `--ran`, `--question` and `--file` to add more than one.

## Looking

| Command | What it does |
| --- | --- |
| `logos search <query…>` | Retrieve only; no model generates anything |
| `logos search --answer <question…>` | Retrieve, then have the local model answer from the vault |
| `logos show [project] [--all]` | One project on one screen, for you rather than an agent: checkpoint, dead ends, memories, review queue |
| `logos show --history [project]` | Checkpoint history, including abandoned sessions |
| `logos show --plans [project]` | Plan-mode plans saved when Claude Code's ExitPlanMode was approved |
| `logos show --continuity` | Across the vault: which projects checkpoint, which have gone quiet |
| `logos show --projects [sync]` | Detected projects; `sync` scopes memory to them |
| `logos show --graph [focus] [--hops N] [--similar] [--list]` | Draw a project or note with its checkpoints and memories; `--list` prints it as text |
| `logos show --since-last [--peek]` | Catch up on what changed since you were last here |
| `logos stats [project]` | Patterns already in the vault, such as a recurring blocker or a dormant memory |
| `logos stats --usage [project] [--week] [--usd RATE]` | What the budget left out of context packs, dead ends shown to agents, handoffs |
| `logos stats --usage off \| on` | Stop or resume counting usage (`LOGOS_USAGE=off` for one process) |
| `logos stats --memory` | Composition and growth of memory, and what it relies on |
| `logos watch` | Captures, dead ends shown to agents, and memory changes, live |
| `logos watch --log [--project P] [--kind K] [--tool T] [--days N] [--json]` | Every prompt, tool call and turn the host reported |
| `logos watch --log --projects` | Which projects are being recorded |
| `logos watch --log --compliance [--project P]` | How often a request to checkpoint was followed by a checkpoint |

## Memory

| Command | What it does |
| --- | --- |
| `logos memory` | List memories |
| `logos memory add <fact>` | Add one |
| `logos memory correct <id> "<what is true now>"` | Replace a wrong memory. The old version stays in its history |
| `logos memory forget <id>` | Delete one |
| `logos memory pin <id>` / `unpin <id>` | Always / no longer always include it in context packs |
| `logos memory exclude <id>` | Keep it on record but never show it |
| `logos memory log [--project P] [--n N]` | What changed, newest first |
| `logos memory history <id>` | One memory's history |
| `logos memory diff [subject] [--since D] [--until D] [--days N]` | What changed in a window; instant and offline |
| `logos memory recall <query…> [--project P] [--all-projects] [--limit N]` | Exactly what an agent's `recall` would get |
| `logos memory health` / `consolidate` / `graph` | What memory knows about itself, merge near-duplicates, draw it |
| `logos memory dream [--date YYYY-MM-DD] [--phase nrem\|rem] [--dry-run]` | Nightly consolidation: replay, fade, recombine |
| `logos memory loop [list\|add\|done\|drop]` | Open loops, meaning commitments still to do |
| `logos review [--all]` | Accept or reject memories waiting in the review queue |
| `logos review --candidates [--promote <id> \| --reject <id>]` | Checkpoint candidates distilled from transcripts |
| `logos review --connections [accept\|reject <id>]` | Links between notes that a dream proposed overnight |

## Bringing it in

| Command | What it does |
| --- | --- |
| `logos import --from claude-mem [--db PATH] [--project P] [--dry-run] [--yes]` | claude-mem observations become memories directly |
| `logos import --from claude-md\|cursor-rules\|claude-auto-memory [--dir DIR]` | Queue CLAUDE.md / AGENTS.md, Cursor rules or Claude Code auto memory for review |
| `logos import --from transcripts [project] [--harness N] [--path FILE\|ID] [--dry-run] [--all-projects]` | Turn other agents' transcripts into checkpoint candidates |
| `logos import --from transcripts --keep-transcripts` / `--no-keep-transcripts` | Start or stop keeping a raw copy of each transcript in the vault (off by default) |
| `logos import --from transcripts status \| archive <dir>` | Candidates by tier; copy the cited transcripts somewhere you keep them |
| `logos transcript <session-id>` | Print a raw copy that `--keep-transcripts` kept |
| `logos import --from git [project] [--dir DIR] [--months N] [--dry-run]` | Fill an empty vault from the repository's git history |
| `logos project <name>` | A project's dossier |
| `logos project rename <old> <new> [--dry-run] [--merge]` | Rename a project and move its history with it |

## Settings

| Command | What it does |
| --- | --- |
| `logos config` | List the settings |
| `logos config announce [on\|quiet\|off]` | How loudly Logos reports its own work |
| `logos config auto [on\|off\|status]` | Everything Logos does on its own, as one switch |
| `logos config auto config [<switch> on\|off]` | Choose which of it; `auto.md` in the vault holds the answer |
| `logos config think [off\|low\|medium\|high]` | How much the local model reasons before answering |
| `logos config deny [--undo]` | Keep Logos out of this repository, or let it back in |
| `logos config prompt` | The instructions agents are given (`LOGOSPROMPT.md`) |
| `logos config key set\|rm <ref>` | API keys in the macOS keychain |
| `logos config activity [off\|on]` | Stop or resume the activity log for this vault |

See [Settings and Privacy](Settings-and-Privacy).

## Setup and diagnostics

| Command | What it does |
| --- | --- |
| `logos setup [--vault DIR] [--host NAME] [--no-hosts] [--dry-run] [--yes] [--downgrade]` | Connect logos to the agents on this machine |
| `logos setup --uninstall [--host NAME]` | Remove logos from the hosts. The vault is left alone |
| `logos setup --print-config [--vault DIR] [--format json\|toml]` | Print the server block, for any MCP client |
| `logos setup --config <path> [--vault DIR]` | Merge logos into a config file in an unusual location |
| `logos index [--watch]` | Sync the vault into the cache and embed it |
| `logos doctor [--verbose] [--probe] [--integration] [--report] [--egress]` | Health checks. See [Troubleshooting](Troubleshooting) |
| `logos update [--check]` | Check GitHub for a newer release, verify it, replace this binary. Use `brew upgrade logos-mcp` if you installed with brew |
| `logos version` | Which build this is |
| `logos demo [--fast]` | Ninety seconds showing what it's for, in a scratch vault |

## Plumbing

Hooks, hosts and scripts run these; you rarely type them.

| Command | What it does |
| --- | --- |
| `logos mcp serve [--tools continuity]` | The MCP server over stdio |
| `logos mcp serve --http [--port N]` | Over a local WebSocket, for the browser extension (needs `LOGOS_BRIDGE_ORIGIN`) |
| `logos mcp install` / `uninstall` | Just the host wiring |
| `logos hook <cursor\|codex> session-start` | What those hosts' session-start hooks run |
| `logos project-name [dir]` | The project name for a directory, as hooks compute it |
| `logos plugin autoupdate [--notice]` | Update the Claude Code plugin when it is older than the binary, at most once a day |
| `logos migrate [--dry-run] [--yes]` | Move a 0.4 vault from `~/brain` to `~/logos` |
| `logos migrate sessions [--dry-run]` | Move flat checkpoints into conversation folders |

## Renamed commands

Old spellings still work for now and print what replaced them on stderr:
`ask` → `search --answer`, `sessions` → `show --history`, `dream` → `memory
dream`, `ingest` → `import --from transcripts`, `bootstrap` → `import --from
git`, `recall` → `memory recall`, `insights` → `stats`, `usage` → `stats --usage`,
`replay` → `show --since-last`, `projects` → `show --projects`, `graph` → `show
--graph`, `plans` → `show --plans`, `continuity` → `show --continuity`,
`activity` → `watch --log`, `reflect` → `stats --memory`, `loop` → `memory
loop`, and `announce`, `auto`, `deny`, `key`, `prompt` and `think` moved under
`config`.

## Environment

| Variable | Meaning |
| --- | --- |
| `LOGOS_VAULT` | Path to the vault (default `~/logos`). Use an absolute path in host configs |
| `LOGOS_AGENT` | Name recorded in the session trail (default `cli`) |
| `LOGOS_MODEL` | Chat model (default `qwen3.6`) |
| `LOGOS_EMBED` | Embedding model (default `nomic-embed-text`). `off` disables embeddings, and search becomes keyword-only |
| `LOGOS_RUNTIME` | OpenAI-compatible base URL to use instead of auto-discovery, or `off` for none |
| `LOGOS_RUNTIME_KEY` | Bearer token for that runtime |
| `LOGOS_TOOLS` | `continuity` to serve the smaller tool set |
| `LOGOS_ANNOUNCE` | `off` removes the `✓ Logos ·` marker from receipts |
| `LOGOS_USAGE` | `off` stops usage counting for one process |
