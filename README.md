# Context Wiki

A system for building a personal knowledge base maintained by an LLM. You curate the sources; the LLM writes, updates, and cross-references the wiki.

This repo is a working implementation you can clone and start using.

## How it works

1. **Export** your meeting transcripts (Granola) and coding sessions (Claude Code) to markdown
2. **Ingest** the raw files into a structured wiki — the LLM reads each source and updates project, topic, person, and weekly pages
3. **Query** the wiki by asking your LLM questions — it reads the index, finds relevant pages, and synthesizes answers

The wiki compounds over time. Each source gets integrated once, cross-referenced, and kept current. You never write the wiki yourself.

## Setup

### 1. Clone and configure

```bash
git clone https://github.com/ssundvor/context-wiki.git
cd context-wiki

# Add your Anthropic API key (used by export scripts for AI summaries)
cp scripts/.env.example scripts/.env
# Edit scripts/.env with your key
```

### 2. Install the Claude Code skill

One skill — `wiki-sync` — does everything: it pulls fresh sources and ingests them into the wiki. Install it at the user level so it's available in any project.

```bash
mkdir -p ~/.claude/skills/wiki-sync
cp skills/wiki-sync/SKILL.md ~/.claude/skills/wiki-sync/SKILL.md
```

Invoke it in plain language — "sync the wiki", "update the wiki", or "ingest the wiki". Saying **sync** fetches fresh exports and then ingests; saying **ingest** processes whatever's already in `raw/` without re-fetching (handy after dropping a file in `raw/drops/`).

The skill can optionally pull from Slack too. It ships with no channels configured — open `skills/wiki-sync/SKILL.md` and either list the channels you want (you'll need a Slack MCP server connected to Claude Code) or delete the Slack block.

### 3. Install dependencies and export your sources

```bash
# Python dependencies:
#   anthropic     — generates the AI summaries at the top of each export
#   cryptography  — decrypts the Granola token store (current Granola builds
#                   encrypt it; older plaintext stores don't need this)
pip install anthropic cryptography

# Granola meeting transcripts (requires the Granola desktop app installed + signed in)
python3 scripts/granola-api-export.py --days 14

# Claude Code sessions (reads from ~/.claude/projects/)
python3 scripts/claude-code-export.py --days 14

# Use --all for full history, --resummarize to regenerate summaries
```

### 4. First run (bootstrap)

The first time, you'll have a backlog of raw files and no wiki yet. The skill detects this (no `wiki/.last-compile` file) and processes everything.

```bash
# Export full history
python3 scripts/granola-api-export.py --all
python3 scripts/claude-code-export.py --all
```

Then open Claude Code in this directory and run:

```
ingest the wiki
```

(You just exported everything manually, so use "ingest" — it processes what's in `raw/` without re-fetching.)

The LLM will process files in chronological batches (one ISO week at a time, oldest first) so wiki pages build up naturally — a project page created in week 1 gets appended in week 2. For ~250 files this takes multiple rounds but produces a complete wiki.

**Tips for bootstrap:**
- Read files yourself using parallel Read calls — don't delegate to subagents (slow and unreliable)
- Batch 4-6 file reads per round for speed
- Claude Code sessions often start with navigation but continue into substantive work — always read them in full, not just the summary
- Write all wiki page updates at the end of each weekly batch, not one-at-a-time during reading
- People pages need entries from group meetings too (exec huddles, staff meetings, team weeklies), not just 1:1s

### 5. Weekly sync

After bootstrap, run weekly (or twice weekly). Just ask:

```
sync the wiki          # Export last 14 days (+ Slack if configured), then ingest
```

Or, to process files already in `raw/` without re-fetching:

```
ingest the wiki        # Just process whatever's in raw/ since last compile
```

This takes a few minutes for a typical 10-30 file incremental run.

### 6. Query

Ask questions in Claude Code while in this directory:

```
What decisions did we make about X last week?
Summarize the project status for Y.
What topics came up in meetings with Z?
```

The LLM reads `wiki/index.md` to find relevant pages, then reads those pages to answer.

## Directory structure

```
context-wiki/
├── CLAUDE.md                  # Schema pointer — loaded every conversation
├── wiki-schema.md             # Full page templates, operations, conventions
├── skills/
│   └── wiki-sync/
│       └── SKILL.md           # Fetch sources + ingest into the wiki
├── scripts/
│   ├── claude-code-export.py  # Export Claude Code sessions to markdown
│   ├── granola-api-export.py  # Export Granola transcripts to markdown
│   └── .env.example           # API key template
├── raw/                       # Raw source files (gitignored)
│   ├── granola/               # Exported meeting transcripts
│   ├── claude-code/           # Exported coding sessions
│   ├── slack/                 # Exported Slack messages (if configured)
│   └── drops/                 # Manually added files
└── wiki/                      # LLM-maintained wiki pages
    ├── now.md                 # Current-state snapshot (regenerated each ingest)
    ├── index.md               # Master catalog
    ├── log.md                 # Chronological activity record
    ├── projects/              # One page per project/initiative
    ├── topics/                # Concepts, frameworks, themes
    ├── people/                # Key individuals
    └── weekly/                # Weekly digests
```

## Three layers

1. **Raw sources** (`raw/`) — Immutable. The LLM reads but never modifies. Gitignored because they contain private data.
2. **The wiki** (`wiki/`) — LLM-maintained markdown. The LLM owns this layer entirely.
3. **The schema** (`CLAUDE.md` + `wiki-schema.md`) — How the wiki is structured. You and the LLM co-evolve this.

## Customization

This is a starting point. You'll want to adapt:

- **Page types** in `wiki-schema.md` — add or remove types that fit your domain
- **Export scripts** — the Granola script reads from the Granola desktop app's local auth; the Claude Code script reads from `~/.claude/projects/`. Both output markdown to `raw/`.
- **Slack channels** — the `wiki-sync` skill ships with no channels configured. Add the channels you care about (or remove the Slack block) in `skills/wiki-sync/SKILL.md`.
- **Ingest filters** — the skill skips files matching patterns you set (e.g. interviews, conference-room names). Edit the filter in `skills/wiki-sync/SKILL.md`.

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (CLI or desktop app)
- Python 3.8+
- `anthropic` and `cryptography` Python packages (`pip install anthropic cryptography`)
- An Anthropic API key (for AI-generated summaries in export scripts)
- [Granola](https://granola.ai) desktop app (for meeting transcript export only). Token decryption uses the macOS Keychain, so the Granola export is macOS-only as written.
- Optional: a Slack MCP server connected to Claude Code (only if you enable the Slack step in the `wiki-sync` skill)
- Optional: [Obsidian](https://obsidian.md) for browsing the wiki with graph view

## License

MIT
