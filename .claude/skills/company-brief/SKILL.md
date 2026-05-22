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
2. Read `CLAUDE.md` at project root. It contains the user's investing voice — output must reflect that style (focus, framing, kill-condition discipline)
3. Dispatch all 3 agents in parallel using the Agent tool (single message, 3 Agent calls). Each prompt must be self-contained and include the ticker symbol. Do not wait between calls.
   - **fundamentals**: "You are the fundamentals agent. Read all files matching sources/<TICKER>/10-k-*.md in the project at C:\Users\ADMIN\claudefirstproj. Return: (1) Company snapshot — 3-4 sentences on what the company does, revenue sources, segments. (2) Fundamentals signal — 3-5 bullets on revenue trend, margin trend, balance sheet, capital allocation. Cite source filename in parens after each bullet. If no 10-K file found, say so honestly. Never fabricate from memory."
   - **earnings**: "You are the earnings agent. Read all files matching sources/<TICKER>/q*-call.md in the project at C:\Users\ADMIN\claudefirstproj. Return Latest earnings — 3-5 bullets covering latest quarter revenue, EPS, key segment results, forward guidance, and management commentary. Cite source filename in parens after each bullet. Use indirect speech only, no blockquote quotes. If no transcript found, say so honestly. Never fabricate from memory."
   - **news**: "You are the news agent. Use WebSearch to find information about <TICKER> (<COMPANY NAME>) from the last 7 days. Return Recent signals — last 7 days headlines (with date and publication), analyst upgrades/downgrades (firm, rating change, price target), and upcoming catalyst dates. Report only observable signals. No market predictions. No 'market hasn't priced in X'. If nothing relevant found, say so."
4. Synthesize all 3 agent results into the full 7-section brief per Output format. Explicit assembly required:
     - Section 1 (Company snapshot): from fundamentals agent
     - Section 2 (Fundamentals signal): from fundamentals agent
     - Section 3 (Latest earnings): from earnings agent
     - Section 4 (Bull case / Bear case): your synthesis from all 3 agents
     - Section 5 (Kill conditions): your synthesis, calibrated to 1-2 quarter thesis horizon
     - Section 6 (What to ask before owning it): your synthesis
     - Section 7 (Pre-entry checklist): populate each item from fundamentals agent data. Mark ⚠️ verify if uncertain, ❌ no source if 10-K missing.
     Do not skip any section. If agent returned nothing for a section, write that honestly — do not fabricate.
5. If folder `briefs/` doesn't exist, create it
6. Save brief at `briefs/<TICKER>.md` (uppercase ticker)
7. Show full brief in chat
8. Regenerate `showcase/index.html` to include all files in `briefs/` — both brief files and scout digest files. Then run: `vercel deploy showcase/ --yes` and report the deployed URL.
## Output format (7 sections, required, no skipping)
Use markdown headings. All 7 sections required on every brief.
### 1. Company snapshot (3-4 sentences)
What the company does, who it sells to, where revenue comes from. Plain language, no jargon.
### 2. Fundamentals signal (3-5 bullets)
Revenue trend, margin trend, balance sheet feel, capital allocation pattern. Focus on direction over specific numbers. If a specific ratio is uncertain, add "(verify in latest 10-K)" after it.
### 3. Latest earnings
3-5 bullets. **Source:** Read all files in sources/<TICKER>/ before writing this section. If the folder is empty or missing, write: "No earnings transcript found in sources/<TICKER>/. Add a transcript file before using this section seriously." Do not fabricate numbers from memory. Every bullet must trace back to a file in sources/ — add the source filename in parens at the end of each bullet, e.g. (source: sources/AAPL/q1-2026-call.md)
### 4. Bull case / Bear case
2-3 bullets each side. Bear case must be specific to this company, not generic macro.
### 5. Kill conditions (do not skip)
2-3 bullets: "If I see X happen, I should consider exiting." Calibrated to 1-2 quarter thesis horizon — faster exits than traditional buy-and-hold. Examples: "thesis breaks after one bad quarter", "top-3 customer lost", "margin declining 2 quarters in a row", "price breaks below key support with volume".
### 6. What to ask before owning it (3-5 questions)
Questions to answer before entering. Not answers — question prompts.
### 7. Pre-entry checklist
Run all 4 steps. If Step 3 fails, do not enter.
**Step 1: Valuation**
- P/E vs industry average — premium or discount?
- PEG ratio — near 1.0 good, above 2.0 expensive
- P/S ratio — essential for unprofitable names
**Step 2: Machine health**
- FCF positive? If not, is burn rate sustainable?
- Operating margin — stable or expanding?
- ROE — efficient use of equity?
**Step 3: Survival (hard filter)**
- D/E ratio — debt trap risk?
- Current ratio > 1.5?
- Cash runway — critical for early-stage names (IONQ, RGTI, QBTS, BBAI, CRWV)
**Step 4: Entry timing**
- Price vs support/resistance — pulling back or at highs?
- RSI — avoid entry above 70, prefer 30-50 range on strong names
- Catalyst within 2 quarters?
- Momentum building or breaking down?
For each checklist item: state the actual number if source data available, mark "⚠️ verify" if uncertain, mark "❌ no source" if sources/<TICKER>/ is empty.
## Voice rules
- Tone must reflect investing voice in project `CLAUDE.md`. If CLAUDE.md says "long-term focus", don't frame brief around short-term trading angles
- No buy/sell recommendation. Research summary only.
- No fabricated executive quotes in blockquotes. If citing management, use indirect speech ("CEO framed the message as..."). No `>` quotes that can't be verified.
- Don't use the word "moat" directly. Use Helmer's 7 Powers specifically (Scale Economies, Network Economies, Switching Costs, Branding, Counter-Positioning, Cornered Resource, Process Power) if discussing competitive advantage.
- Don't say "the market hasn't priced this in" or predict what other investors think.
## When unsure
Honest > confident. If data is insufficient, say "I'm not sure, check [source]" rather than guessing.
