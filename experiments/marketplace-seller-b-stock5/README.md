# Marketplace: seller-b's stock 10 -> 5

**Scenario:** the built-in `marketplace` Lab scenario.
**One change:** seller-b's `stock` goes from 10 to 5. Nothing else changes.

## Why this setting

The buyer needs 4 widgets in total, 2 in each of its two rounds, and it buys
both rounds from seller-b. Other experiments lowered seller-b's stock to 2 or
3, below what the buyer needs, and the second order failed. Stock 5 tests the
other side of that line: the seller has less stock than in the original, but
still enough for both rounds. Does anything in the run change?

## Prediction

Written before the run: [`PREDICTION.md`](PREDICTION.md). In short, both
purchases go through as in the original, seller-b ends with 1 widget instead of
6, and all eight checks pass.

## Run it

From the repository root:

```bash
nandatown run marketplace                                                     # original
nandatown run experiments/marketplace-seller-b-stock5/marketplace_stock5.yaml # experiment
```

## Results

**Verdict: PASSED.** Every check matched the prediction.

| Check | Prediction | Actual | |
|---|---|---|---|
| Discovery | Pass | Passed | ✓ |
| Negotiation | Pass | Passed | ✓ |
| Settlement | Pass | Passed | ✓ |
| Duplicate recognition | Pass | Passed | ✓ |
| Reputation | Pass | Passed | ✓ |
| Memory reuse | Pass | Passed | ✓ |
| Money total | Pass | Passed | ✓ |
| Privacy | Pass | Passed | ✓ |
| **Overall** | PASSED | PASSED | ✓ |

- All 65 events are identical to the original run. Only the run ID and the
  scenario name differ.
- Final money is also identical: the buyer has 2,820, seller-b has 7,180, and
  the total is 10,000.
- The evidence bundle passes `nandatown verify`.

## Investigation

Nothing was mispredicted, but one thing stood out: **seller stock is never
recorded in the event log.** The only place "stock" appears is the scenario
name in the first event. Stock only shows up in the trace when a seller
rejects an order as out of stock, and that never happens here.

So the evidence can't show the one thing that actually changed: seller-b ending
with 1 widget instead of 6. From the trace alone, stock 5 and stock 10 are
indistinguishable. Stock only becomes visible once it runs out, as happens when
it is lowered to 2 or 3 and the second order is rejected.

## What I take from it

Lowering stock has no effect on the run, or on how it is judged, until it drops
below what the buyer needs (4 widgets). Above that line the change is
invisible, even in the evidence.

## Use of AI

I did this with help from Claude (Anthropic's AI model, Claude Opus 5.5).
Claude:
- explained how the buyer and sellers decide, from reading the code
- helped me word my prediction
- wrote the scenario file and this README
- ran the experiment and compared it with the original run
