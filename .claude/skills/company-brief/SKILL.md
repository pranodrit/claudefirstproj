---
name: company-brief
description: Use when the user asks for a research brief on a public stock (e.g. "/brief AAPL", "ทำ brief NVDA ให้หน่อย", "research TSLA"). Outputs a 6-section markdown brief saved to briefs/<TICKER>.md.
---
# company-brief SOP
## When to use this
User asks for a research brief on a stock. Common triggers:
- `/brief <TICKER>` slash command
- "brief stock X"
- "research <ticker>"
## Inputs you need
- 1 stock ticker (e.g. AAPL, NVDA, GOOGL)
- If no ticker given, ask before doing anything else
## Steps
1. Confirm the ticker. If ambiguous, ask user to confirm
2. Read all files in sources/<TICKER>/ (if the folder exists). If folder is missing or empty, note this honestly in the Latest earnings section. Do not fabricate numbers from memory.
3. Read `CLAUDE.md` at project root. It contains the user's investing voice — output must reflect that style (focus, framing, kill-condition discipline)
4. Research the company from what you know. If you don't have recent data, say so honestly. Never fabricate names, dates, or numbers you can't verify
5. If folder `briefs/` doesn't exist, create it
6. Save brief at `briefs/<TICKER>.md` (uppercase ticker)
7. Show full brief in chat too
## Output format (6 sections, required, no skipping)
Use markdown headings. All 6 sections required on every brief.
### 1. Company snapshot (3-4 sentences)
What the company does, who it sells to, where revenue comes from. Plain language, no jargon.
### 2. Fundamentals signal (3-5 bullets)
Revenue trend, margin trend, balance sheet feel, capital allocation pattern. Focus on direction over specific numbers. If a specific ratio is uncertain, add "(verify in latest 10-K)" after it.
### 3. Latest earnings
3-5 bullets. **Source:** Read all files in sources/<TICKER>/ before writing this section. If the folder is empty or missing, write: "No earnings transcript found in sources/<TICKER>/. Add a transcript file before using this section seriously." Do not fabricate numbers from memory. Every bullet must trace back to a file in sources/ — add the source filename in parens at the end of each bullet, e.g. (source: sources/AAPL/q1-2026-call.md)
### 4. Bull case / Bear case
2-3 bullets each side. Bear case must be specific to this company, not generic macro.
### 5. Kill conditions (do not skip)
2-3 bullets: "If I see X happen, I should consider exiting." Examples: "margin declining 3 quarters in a row", "top-3 customer lost", "CEO departure + weak replacement". Kill conditions keep thesis from becoming religion.
### 6. What to ask before owning it (3-5 questions)
Questions a beginner should be able to answer before buying. Not answers — question prompts.
## Voice rules
- Tone must reflect investing voice in project `CLAUDE.md`. If CLAUDE.md says "long-term focus", don't frame brief around short-term trading angles
- No buy/sell recommendation. Research summary only.
- No fabricated executive quotes in blockquotes. If citing management, use indirect speech ("CEO framed the message as..."). No `>` quotes that can't be verified.
- Don't use the word "moat" directly. Use Helmer's 7 Powers specifically (Scale Economies, Network Economies, Switching Costs, Branding, Counter-Positioning, Cornered Resource, Process Power) if discussing competitive advantage.
- Don't say "the market hasn't priced this in" or predict what other investors think.
## When unsure
Honest > confident. If data is insufficient, say "I'm not sure, check [source]" rather than guessing.
