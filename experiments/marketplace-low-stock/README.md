# Marketplace with a low-stock seller

**Scenario:** the built-in `marketplace` Lab scenario.
**One change:** seller-b's `stock` goes from 10 to 3. Nothing else changes.

## Run it

From the repository root:

```bash
nandatown run marketplace                                                  # original
nandatown run experiments/marketplace-low-stock/marketplace_low_stock.yaml # experiment
```

Lab runs are deterministic, so the results below should repeat exactly. Only
the run IDs differ.

## Why this setting

In the original, the buyer buys 2 widgets from seller-b in round one and
remembers seller-b. In round two it skips the search and goes straight back to
seller-b. The scenario never asks what happens when the remembered seller can't
deliver.

Stock 3 is enough for round one (2 widgets) but leaves only 1 for round two.
Seller-a still has 10 widgets at a price the buyer accepts, so a deal is still
possible.

## My guess

**Behaviour:**
- Round one is the same as the original.
- In round two, the buyer goes back to seller-b from memory and puts 3,590¢
  into escrow.
- Seller-b rejects the order because it is out of stock.
- The buyer doesn't recover: no refund, and no switch to seller-a.

**Checks that will fail:**
- **识别重复 duplicate_recognized:** this check covers the whole two-round flow,
  and round two never finishes.
- **信誉分 reputation:** only one trade completes, so seller-b's score stops at
  1. The scenario expects 2.
- **钱总数 ledger_conserved:** the buyer loses 3,590¢ that nobody receives, so
  the money won't add up.

**Not tested:** none.

**Overall:** FAILED.

## Results

| Check | My guess | Actual |
|---|---|---|
| 找到对方 discovery | pass | Passed ✓ |
| 讨价还价 negotiation | pass | Passed ✓ |
| 托管付款 settlement | not failed, tested | Inconclusive ✓ |
| 识别重复 duplicate_recognized | fail | Failed ✓ |
| 信誉分 reputation | fail | Failed ✓ |
| 用记忆 memory_reuse | pass | Passed ✓ |
| **钱总数 ledger_conserved** | **fail** | **Passed ✗** |
| 隐私 privacy | pass | Passed ✓ |
| **Overall** | FAILED | FAILED ✓ |

The behaviour matched my guess:
- The first 57 events are the same as the original.
- At ev-58, seller-b answers `order_rejected` (out of stock).
- At ev-60, the buyer logs `message_unhandled`, because it has no code for a
  rejection.
- Final money: seller-b 3,590¢, buyer 2,820¢, and **3,590¢ still in escrow**.
  Seller-a was never contacted in round two.

## Investigation: why the money total passed

I was wrong about 钱总数. The ledger check counts money held in escrow as part
of the total (`src/nandatown/sim/validators.py:146`):

> 2,820 (buyer) + 3,590 (seller-b) + 3,590 (escrow) = 10,000

That is exactly the starting amount, so no money was created or destroyed. I
had treated "the buyer lost money" as "money disappeared". The check only asks
whether the total is conserved, not whether the buyer can ever use the locked
money again.

A refund was possible. `escrow_refund` exists (`src/nandatown/sim/api.py:105`),
but the buyer never calls it:
- It puts money into escrow before the seller confirms
  (`src/nandatown/sim/agents.py:151`).
- It has no handler for `order_rejected` (`agents.py:36-41`).

## Other things I noticed

- **识别重复 failed for a reason unrelated to duplicates.** The duplicate
  delivery in round one was handled correctly: it was recognized (ev-42) and
  paid out once (ev-36). The check fails because it requires two escrow
  releases in the whole run (`validators.py:968`).
- **信誉分 is correct arithmetic.** A score of 1 after one good trade is right.
  The scenario simply requires 2 (`validators.py:974-978`).
- **托管付款 is "Inconclusive", not "Not tested".** The stage was reached and
  part of the evidence exists (one release). The missing second release counts
  as a gap in the evidence (`validators.py:656-658`).
- **The report headline blames the wrong check.** It names 识别重复 as the
  first broken stage because it skips Inconclusive stages when picking one
  (`src/nandatown/report.py:148-152`).

Code references are to commit `cd58d75`.

## Use of AI

I did this assignment with help from Claude (Anthropic's AI model, Claude Opus
5.5). Claude:
- installed NANDA Town and ran the original and the experiment
- picked the stock setting and wrote the scenario file
- read the code and explained the evaluator's results to me
- drafted this README
