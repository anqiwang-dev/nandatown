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

To be added after the run.

## Use of AI

I did this with help from Claude (Anthropic's AI model, Claude Opus 5.5).
Claude:
- explained how the buyer and sellers decide, from reading the code
- helped me word my prediction
- wrote the scenario file and this README
- ran the experiment
