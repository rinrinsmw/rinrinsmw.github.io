---
title: Why DataCo orders arrive late
description: Most late deliveries in the DataCo Supply Chain dataset come from unrealistic shipping promises, not slow regions.
---
Dataset source: [DataCo Smart Supply Chain on Kaggle](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis).

I looked at the DataCo Supply Chain dataset from Kaggle to understand why so many orders arrive late. The raw file has 180,519 rows (one per item), which comes down to 65,752 unique orders. After excluding 2,855 canceled orders, I analyzed the 62,897 delivered orders.

Overall, **57.3% of delivered orders arrived late**. The main driver isn't where the order is going. It's the shipping mode and the delivery promise attached to it.

## Late rate by shipping mode

![Late rate by shipping mode](/images/dataco-late-rate-by-mode.svg)

| Shipping Mode | Orders | Late rate | Promised days | Avg real days |
|---|---:|---:|---:|---:|
| First Class | 9,602 | 100.0% | 1 | 2.0 |
| Second Class | 12,256 | 80.0% | 2 | 4.0 |
| Same Day | 3,407 | 48.4% | 0 | 0.48 |
| Standard Class | 37,632 | 39.8% | 4 | 3.99 |

## Key findings

1. **The promises are set wrong.** First Class promises 1 day but takes 2 on average, so 100% of First Class orders are late. Second Class promises 2 days but takes 4 on average, making 80% late.
2. **Averages hide the problem in Standard Class.** Standard Class takes 3.99 days on average, right on its 4-day promise, yet 39.8% of orders are still late. Looking at the spread shows why: real delivery days are split almost evenly across 2, 3, 4, 5, and 6 days (about 20% each). The orders that take 5 or 6 days (19.8% + 20.0%) are all late.
3. **Region barely matters.** Late rates across regions only range from 52.6% (Canada) to 60.0% (Central Africa), a 7-point spread. Shipping modes range from 39.8% to 100%, a 60-point spread.
4. **The highest-paying customers get the worst experience.** Every customer who paid for First Class received their order late.

## Recommendations

1. **Reset First and Second Class promises** to match actual delivery times, or pause those options until operations can meet the promise.
2. **Use the full spread of delivery days, not averages,** when setting promises for any shipping mode.