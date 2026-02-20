# Estimate AAPL Daily Trading Volume

**Category:** Fermi Estimation / Market
**Difficulty:** Medium-Hard
**Tags:** market cap, turnover ratio, trading volume, cross-verification

## Question

Estimate how many shares of Apple (AAPL) trade in a typical U.S. session and the dollar notional.

## Solution Approach

**Method 1 (top-down):**
- Apple market cap: ~$3.5T, share price ~$230, shares outstanding ~15B
- Daily turnover for mega-cap: ~0.3-0.5% of market cap
- Dollar volume: 0.5% * $3.5T = ~$17.5B/day
- Shares: $17.5B / $230 ~ **76 million shares/day**

**Method 2 (bottom-up):**
- AAPL trades every ~0.1 sec, ~24,000 trades in 6.5-hour session
- Average trade size ~3,000-5,000 shares
- 24,000 * 4,000 ~ 96M shares (roughly consistent)

**Actual:** ~50-80 million shares/day, ~$12-18B notional. Our estimate is solid.

## What Interviewers Test

- Using market cap as an anchor
- Knowing turnover ratios (0.3-0.5% for mega-caps)
- Two-path verification (top-down + bottom-up)
- Self-correction instinct ("1% seems high, let me revise to 0.5%")

## Common Mistakes

- No knowledge of AAPL market cap or price (should be background knowledge for a quant)
- Confusing shares outstanding (~15B) with daily volume
- Off by 10x (1B shares/day is wrong)
- No cross-check

## Scoring Guide (out of 10)

- Uses market cap as anchor: 3 pts
- Applies reasonable turnover ratio: 2 pts
- Gets within 2x of ~60M shares: 3 pts
- Cross-checks via second method: 1 pt
- Clear narration: 1 pt
- Deductions: -2 for no structure; -2 for > 5x error
