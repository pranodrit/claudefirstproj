# Project: My First Project

**What this is:** My first experimental project for learning Claude Code. Used to practice building slash commands, skills, and sub-agents while studying LTD AI 101.

## How to work

- Before doing anything that edits many files or deletes things, ask for permission first
- Edit existing files, don't create new ones unless necessary
- Answers should be direct, not roundabout
- Always respond in English only

## What lives where

- `briefs/` for stock briefs created by /brief
- `.claude/commands/` for slash command files

## Forbidden

- Don't run rm -rf or any folder-deletion commands without asking first
- Don't edit files outside this folder

## How I invest

Time horizon: 1-2 quarters per position. Not buy-and-forget. Each position has an active thesis with an expiry — if the thesis doesn't play out in 2 quarters, exit regardless of loss.

Core belief: Technology disruption moves faster than ever. A company that looks strong today can be obsolete in 18 months. Individual stocks require active monitoring. S&P500 can be held passively; individual names cannot.

Entry signals I care about:
- Stock pulling back to support or multi-month low = potential entry if thesis intact
- Momentum building toward all-time high = continuation play if fundamentals support it
- Catalyst upcoming (earnings, product launch, analyst day) = time-boxed opportunity
- RSI context: avoid entries above 70 (overbought), prefer entries near 30-50 range on strong names

Exit triggers (faster than traditional):
- Thesis breaks — the reason I bought no longer holds
- Two consecutive quarters of deteriorating margin or revenue miss
- Sector rotation signal — capital visibly moving out of the sector
- Price breaks below key support with volume confirmation
- RSI divergence at highs (price new high, RSI lower high)

What I don't do:
- Average down without fresh catalyst
- Hold through a broken thesis waiting to "get back to even"
- Ignore technical structure on entry

Valuation lens: I still care about fundamentals (FCF, margins, debt) but I use them to filter quality, not to justify holding forever. A good business at the wrong time in the cycle is still a bad trade.

Skill `company-brief` must reflect this voice in every output, especially in Bull/Bear, Kill conditions, and "What to ask" sections.

## Pre-entry checklist

Before entering any position, run through all 4 steps. If Step 3 fails (survival risk), do not enter regardless of other signals.

### Step 1: Valuation (Is it cheap?)
- [ ] P/E vs industry average — is it at premium or discount?
- [ ] PEG ratio — aim near 1.0, above 2.0 = expensive growth
- [ ] P/S ratio — essential for unprofitable names (IONQ, RGTI, QBTS, BBAI)

### Step 2: The Machine (Is it healthy?)
- [ ] FCF positive? If not, is burn rate sustainable?
- [ ] Operating margin — stable or expanding?
- [ ] ROE — are they using equity efficiently?

### Step 3: Survival (Hard filter — must pass)
- [ ] D/E ratio — flag if debt trap risk
- [ ] Current ratio > 1.5
- [ ] Cash runway — critical for quantum names (IONQ, RGTI, QBTS) and early-stage AI (BBAI, CRWV)

### Step 4: Entry timing
- [ ] Where is price vs support/resistance?
- [ ] RSI — avoid entry above 70 (overbought)
- [ ] Catalyst within 2 quarters that could move the thesis?
- [ ] Is momentum building or breaking down?
