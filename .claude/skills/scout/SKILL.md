---
name: scout
description: Use when user runs /scout or asks for a watchlist digest. Runs news agent on each ticker in parallel and outputs a ranked digest saved to briefs/scout-YYYY-MM-DD.md.
---
# scout SOP

## When to use
- `/scout` — no args → reads watchlist.txt
- `/scout AAPL NVDA GOOGL` — explicit tickers override watchlist.txt
- "scout my watchlist", "check my watchlist", "run digest"

## Inputs
- Tickers from command args (uppercase) if provided
- Else read `watchlist.txt` at project root — one ticker per line, ignore blank lines and lines starting with `#`
- If no args and no `watchlist.txt` exists: ask user "Which tickers should I scout?"

## Steps

### 1. Resolve tickers
- Args given → use those (force uppercase)
- No args → read `watchlist.txt`
- Neither → ask before proceeding

### 2. Spawn news agents in parallel
Single message, one Agent call per ticker. All calls in same message (parallel). Each prompt must be self-contained:

> "You are the news agent. Use WebSearch to find information about <TICKER> from the last 7 days. Return Recent signals — last 7 days headlines (with date and source publication), analyst upgrades/downgrades (firm name, old rating → new rating, price target if stated), and upcoming catalyst dates (earnings, launches, investor days). Report only observable signals. No market predictions. No 'market hasn't priced in X'. If nothing relevant found, return exactly: 'No signals — quiet week for <TICKER>.'"

### 3. Rank tickers after all agents return
- **Hot** — 3+ distinct signals OR a catalyst event + analyst action in same week
- **Warm** — 1–2 signals, some activity but not stacked
- **Quiet** — agent returned no signals

### 4. Build digest (format below)

### 5. Save and show
- Today's date from `currentDate` in system context (format: YYYY-MM-DD)
- Save to `briefs/scout-<YYYY-MM-DD>.md`
- Show full digest in chat

### 6. Regenerate showcase and deploy
After saving `briefs/scout-<YYYY-MM-DD>.md`, regenerate `showcase/index.html` to include all files matching `briefs/TICKER.md` (brief cards) and `briefs/scout-*.md` (scout digests). Scout digests go in a "Scout Digests" section above the brief cards. Each scout entry shows date + ticker pills + expandable full markdown (click to expand). Then run:
```
vercel deploy showcase/ --yes
```
Report the deployed preview URL.

## Output format

```
# Scout Digest — <YYYY-MM-DD>
**Watchlist:** <TICKER1>, <TICKER2>, ...

## Hot
### <TICKER> — <one-line reason it's hot>
- <signal bullet with date and source>
- <signal bullet>

## Warm
### <TICKER> — <one-line summary>
- <signal bullet>

## Quiet
- <TICKER>: No significant signals this week.
```

## Hard rules
- No market predictions
- No "market hasn't priced in X"
- Observable signals only — headlines that exist, analyst actions that occurred, scheduled dates
- No fabrication. Every bullet traces to a real search result.
- If a ticker has no signals, Quiet section only — no invented filler
- Tone matches investing voice in project CLAUDE.md: long-term infrastructure focus, no macro noise
