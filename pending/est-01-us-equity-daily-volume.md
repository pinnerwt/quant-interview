# Estimate U.S. Equity Daily Trading Volume

**Category:** Fermi Estimation / Market
**Difficulty:** Medium
**Tags:** Fermi, market structure, volume, segmentation

## Question

Estimate the total daily trading volume (in dollars) of U.S. equity markets.

## Solution Approach

**Segmentation:**
- ~4,000 listed U.S. stocks (NYSE + Nasdaq)
- Volume is heavily concentrated in mega-caps

**Top-down:**
- S&P 500 accounts for ~80% of dollar volume
- Average S&P 500 stock: ~15M shares/day at ~$60 VWAP
- S&P 500 dollar volume: 500 * 15M * $60 ~ $450B/day
- Non-S&P adds ~20-30%: total ~ $550-600B/day

**Sanity check:** Published figures: $400-700B/day. Our estimate is right in range.

## What Interviewers Test

- Segmentation (mega-caps vs small-caps, not treating all stocks equally)
- Anchoring to known quantities (e.g., "Apple alone trades ~$10B/day")
- Order-of-magnitude reasoning
- Clear narration of assumptions

## Common Mistakes

- Treating all 4,000 stocks equally (ignores concentration)
- Confusing shares traded with dollar volume
- Getting $5T (confusing with derivatives notional) or $5B (100x too low)

## Scoring Guide (out of 10)

- Reasonable segmentation approach: 3 pts
- Within 2x of actual ($300B-$1T range): 3 pts
- Sanity checks answer: 2 pts
- Clear communication of assumptions: 2 pts
- Deductions: -2 for no structure; -2 for > 5x error; -1 for no sanity check
