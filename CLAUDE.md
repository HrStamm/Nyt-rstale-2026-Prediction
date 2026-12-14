# Nytårstalerne: AI mod Oddset

The full brief is `BRIEF.md`. Read it at the start of every session, then read `PROGRESS.md` to see where we are. Keep PROGRESS.md current.

## Never forget

- Neutral and descriptive. Never evaluate what a monarch says, never write text in his voice, never invent quotes.
- Blind forecast: no odds go into any forecast or subagent input before `freeze` has run.
- Never scrape, log in to or automate any bookmaker site. Odds arrive only as CSVs Valdemar fills in.
- No betting language in slides or copy: no tips, links, stakes, winnings or the words arbitrage, sikker gevinst or system.
- LLM work only through the subagents in `.claude/agents/`. The Python code never calls an LLM. No API keys.
- The repo will be public. Speech texts, `llm/` outputs, `review/` and everything under `private/` stay out of git.
- Stay inside this folder. No cron jobs, system services, global installs or files outside the project.
- Commit after every finished step and at least every hour. Small commits, clear English messages. Never push.
- Every number and quote in slides comes from `outputs/claims.json`. Nothing typed by hand.
- Graphics in Danish, code and docs in English. No em dashes, double hyphens or emojis in any copy.
- If the data contradicts the brief, the data wins. Say so in PROGRESS.md.

## Commands

`uv run nytaar --help` lists the pipeline steps. `uv run nytaar check` must pass before each checkpoint.
