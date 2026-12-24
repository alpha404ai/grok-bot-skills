---
name: size-calc
description: Run before every entry. Caps planned stop loss including estimated fees at 1% of balance.
---

# size-calc

Keep planned loss within 1% of balance. A gap through the stop can cost more.

## When it runs
After all filters pass, before risk-gate.

## Rules
1. Budget = available account balance in dollars × 0.01. Require a positive balance and quantity step.
2. For a linear instrument quoted in dollars per unit, verify the stop is below entry for a long or above entry for a short. BLOCK on missing terms, an invalid stop or unsupported units.
3. Per-unit cost = |entry − stop| + entry × entry taker rate + stop × exit taker rate + adverse slippage allowance per unit. Use decimal rates.
4. Size = floor(budget / per-unit cost / step) × step. Recheck actual rounded fees and any minimum fees. Reduce by whole steps until the estimate fits. BLOCK below the exchange minimum.
5. BLOCK if required leverage exceeds your maximum (default 5x). Never raise leverage to reach a minimum.

## Check

With $1,000 available, $2 stop distance, $0.10 combined costs per unit and a 0.1 step, 4.7 units risk $9.87. The next step would risk $10.08.

## Output

`size <qty> · planned loss $<amount> · budget $<amount>` or `BLOCKED · size-calc · <reason>`.
