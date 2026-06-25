Pull fresh sources (Granola transcripts, Claude Code sessions, and optionally Slack), then ingest them into the wiki.

## Steps

1. Run **both exports in parallel** (last 14 days):
```bash
python3 scripts/granola-api-export.py --days 14 &
python3 scripts/claude-code-export.py --days 14 &
wait
```

2. **(Optional) Pull Slack messages since last sync.** Only do this if you've configured Slack channels below and have the Slack MCP connected. Otherwise skip to step 3.

   Read `wiki/.last-compile` for the oldest timestamp to pull from. For each channel in your configured list, call your Slack MCP's read-channel tool with that timestamp as `oldest`. Issue every channel call in a single tool-use batch — do not loop sequentially.

   **Configure your channels here** (replace with the channels you care about; delete this step entirely if you don't use Slack):
   - `#your-channel-1`
   - `#your-channel-2`

   For each channel with new messages, write one file to `raw/slack/` named `{YYYY-MM-DD}_slack-{channel-without-hash}.md` (date = today). Skip channels with zero new messages (don't write empty files).

   File format:
   ```markdown
   # Slack: #{channel}
   **Window:** {oldest-timestamp} → now
   **Pulled:** {YYYY-MM-DD}

   ## Messages
   {chronological dump: each message as `**{user}** ({timestamp}):\n{text}\n\n`. Include thread replies indented under their parent. Resolve user IDs to display names if your Slack MCP supports it — batch those lookups too.}
   ```

3. Run `/wiki-ingest` to process new raw files into the wiki.

4. Report: how many new raw files exported (broken down by source: granola / claude-code / slack), and how many wiki pages were created/updated.

## Performance

Granola + Claude Code exports take ~30 seconds each (run in parallel). Slack channel reads run in parallel and finish in well under a minute. Wiki ingest targets under 5 minutes for a typical 10-30 file incremental run. Total: under 7 minutes.

## Bootstrap (first run)

If `wiki/.last-compile` doesn't exist, all raw files are new:

1. Run the Granola/Claude Code exports with `--all` instead of `--days 14`.
2. For Slack, default to a 14-day window (don't try to pull full channel history on bootstrap).
3. `/wiki-ingest` will detect bootstrap mode and process files one ISO week at a time.
