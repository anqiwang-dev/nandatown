# Prediction: seller-b's stock 10 -> 5

Written on 2026-12-27, before the experiment was run. This file is not edited
after the run; the results go in the README.

## The change

In the built-in `marketplace` scenario, seller-b's `stock` goes from 10 to 5.
Every other setting is unchanged.

## Expected behaviour

- **Round one:** the buyer gets quotes from both sellers and picks seller-b, the
  cheaper one. It buys 2 widgets at 17.95, and seller-b's stock drops from 5
  to 3.
- **Round two:** the buyer goes back to seller-b from memory and buys 2 more,
  leaving seller-b with 1.
- 5 widgets is enough, because the buyer needs 4 in total (2 per round).
- Every event should match the original run. The only difference is that
  seller-b ends with 1 widget instead of 6.

## Expected check results

| Check | Prediction | Reason |
|---|---|---|
| Discovery | Pass | The buyer finds both sellers in round one, the same as the original. |
| Negotiation | Pass | Both rounds agree on 17.95. |
| Settlement | Pass | Both orders are paid into escrow and released after delivery. |
| Duplicate recognition | Pass | The duplicated first delivery is recognized, and each order is paid out only once. |
| Reputation | Pass | Two good trades give seller-b a score of 2. |
| Memory reuse | Pass | Round two goes straight back to seller-b. |
| Money total | Pass | All 10,000 is accounted for: the buyer has 2,820 and seller-b has 7,180. |
| Privacy | Pass | The buyer's budget is still hidden. |

**Will fail:** none
**Not tested:** none
**Overall:** PASSED
