---
name: wiki-sync
description: "Pull fresh sources (Granola, Claude Code, optionally Slack) and ingest them into the wiki — creates and updates project, topic, person, weekly, and now pages. TRIGGERS: 'sync the wiki', 'ingest the wiki', 'update the wiki', 'wiki sync', 'process new files'."
---

# Wiki Sync

You maintain a personal wiki. The wiki root is the current project directory.

Before starting, read:
- `CLAUDE.md` — overview, structure, script locations
- `wiki-schema.md` — page templates, operations, conventions
- `confidentiality-rubric.md` if it exists — what can/can't go in the wiki

Your job: pull fresh raw sources, then integrate their knowledge into the wiki.

## Step 1: Fetch Fresh Sources

**Skip this step** if the user just wants to process files already in `raw/` (e.g. after manually dropping a file in `raw/drops/`, or to re-run without re-fetching). Go straight to Step 2.

Otherwise, run both exports in parallel (last 14 days):

```bash
python3 scripts/granola-api-export.py --days 14 &
python3 scripts/claude-code-export.py --days 14 &
wait
```

**(Optional) Pull Slack messages.** Only if Slack channels are configured below and a Slack MCP server is connected; otherwise skip.

Read `wiki/.last-compile` for the oldest timestamp to pull from. For each configured channel, call your Slack MCP's read-channel tool with that timestamp as `oldest`. Issue every channel call in a single tool-use batch — do not loop sequentially.

**Configure your channels here** (replace with the channels you care about; delete this block if you don't use Slack):
- `#your-channel-1`
- `#your-channel-2`

For each channel with new messages, write one file to `raw/slack/` named `{YYYY-MM-DD}_slack-{channel-without-hash}.md` (date = today). Skip channels with zero new messages.

```markdown
# Slack: #{channel}
**Window:** {oldest-timestamp} → now
**Pulled:** {YYYY-MM-DD}

## Messages
{chronological dump: each message as `**{user}** ({timestamp}):\n{text}\n\n`. Include thread replies indented under their parent. Resolve user IDs to display names if your Slack MCP supports it — batch those lookups too.}
```

**Bootstrap:** if `wiki/.last-compile` doesn't exist, run the Granola/Claude Code exports with `--all` instead of `--days 14`, and default Slack to a 14-day window.

## Step 2: Identify New Files

Find files added since last compile:

```bash
find raw -name "*.md" -newer wiki/.last-compile | \
  grep -iv "interview" | sort
```

Add any additional filter patterns relevant to your setup (e.g., conference room names).

If no new files, report that and stop.

## Step 3: Read Files

**Read files in parallel batches of 4-6 using the Read tool.** This is the single biggest speed lever — do NOT read files one at a time.

**Claude Code sessions:** Always read in full (at least 200 lines). Summaries are generated from the first few user messages and often say "setup/navigation session" when the real substance comes later. Sessions frequently start with navigation or git-sync but then continue into substantive work — product strategy, content creation, document reviews, hiring decisions. Do not skip or skim Claude Code files based on their summary alone.

**Granola transcripts under 10K tokens:** Read in full.

**Large Granola transcripts (300+ lines, over 10K tokens):** The embedded `**Summary:**` section near the top is comprehensive (often 500+ words with specific decisions, names, and data). Read the summary section plus the first ~200 lines of transcript for context.

**Read the existing wiki pages first** (index.md, then relevant project/topic/people pages) so you know what to update vs create.

## Step 4: Extract and Accumulate

As you read each file, accumulate:
- Which **projects** were discussed (match to existing pages or flag new)
- Which **people** were meaningfully involved (not just silent attendees)
- Which **topics/concepts** came up
- What **decisions** were made (with context and rationale)
- **Week assignment** (ISO week from date in filename)

Don't write wiki pages one-at-a-time while reading. Accumulate across all files first, then write in bulk.

## Step 5: Write Wiki Pages (in parallel)

After processing all files, write/update wiki pages in parallel batches.

**CRITICAL: Always update `last_updated` in frontmatter** when editing any wiki page — not just when creating it. Every append, every timeline entry, every interaction added. The date should reflect the most recent source material added, not the page creation date.

**Projects** — Append to Timeline, update Status, add Key Decisions. Create new pages for new projects. Use template from wiki-schema.md.

**Topics** — Update Key Points and Current Thinking. Create new pages when there's enough substance. Topics should be descriptive and general.

**People** — Add Recent Interactions entries for every meeting where the person meaningfully participated. This includes:
- **1:1s** (always)
- **Recurring leadership meetings** (exec huddles, staff meetings, team weeklies)
- **Any other meeting** where the person spoke substantively or a decision was made about them

The filter is "meaningfully participated," not "was in the room." People pages should accumulate interactions over time so you can review "what did I talk to X about recently" before a meeting. Keep entries concise: 2-4 sentences each. Create new pages for recurring contacts.

**Weekly digest** — Create or update with narrative summary, decisions, active projects, source list.

**Write multiple pages in a single tool-call batch** to maximize parallelism.

## Step 6: Update Now, Index, Log, and Timestamp

In a final batch:
1. **Regenerate `wiki/now.md`** — snapshot of the current state (Top Fires, Next 30 Days, Open Loops, Named Risks, Recently Shipped). Rewrite it, don't append. Pull Next-30-Days milestones from `next_milestone` frontmatter on active project pages. See the Now page type in `wiki-schema.md`.
2. **Regenerate `wiki/index.md`** — full catalog of all pages with links and last_updated. Sort the Projects table by priority (P0 → P1 → P2 → paused).
3. **Append to `wiki/log.md`**:
   ```
   ## [YYYY-MM-DD] sync | {count} files
   Sources: {list}
   Pages created: {list}
   Pages updated: {list}
   ```
4. **Write current ISO timestamp** to `wiki/.last-compile`

## Step 7: Report

How many new raw files (broken down by source: granola / claude-code / slack), and how many wiki pages created/updated.

## Performance

Granola + Claude Code exports take ~30 seconds each (run in parallel). A typical incremental ingest is 10-30 new files from 1-2 weeks:

1. Fetch sources: ~30 seconds
2. Find new files: ~5 seconds
3. Read all new files in parallel batches of 4-6: ~2-3 rounds
4. Read existing wiki pages that need updating: 1 round
5. Write all updated pages in parallel: 1-2 rounds
6. Update now/index/log/timestamp: 1 round

**Target: under 7 minutes total.**

## Bootstrap (first run)

When `wiki/.last-compile` doesn't exist, all files are new. Process one ISO week at a time, oldest first. For each week: read all files in parallel batches, then write all wiki pages. After all weeks: final now/index regeneration and set `.last-compile`.

## Important Notes

- **Parallel reads are critical.** Always batch 4-6 Read calls per round.
- **One source, many pages.** A single meeting might update 3 projects, 2 people, and 1 topic.
- **Narrative over bullets.** Timeline and What Happened sections should read as prose.
- **Propose, don't proliferate.** When uncertain, note in the log. Create the page once there's material from multiple sources.
- **Confidentiality matters.** If a confidentiality rubric exists, follow it strictly.
- **Cross-reference liberally.** Use relative markdown links between pages.
- **Keep people pages lightweight.** For jogging memory, not documenting relationships.
- **Report at the end.** Files processed, pages created/updated, any proposed new topics.
