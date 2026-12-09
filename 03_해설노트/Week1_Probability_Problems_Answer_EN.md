---
title: Week 1 Opening Problems — Model Answers (the 55% coin and three horses)
updated: 2026-12-10
tags: [quant-8-week, week-1, kelly, arbitrage, model-answer]
---

# Week 1 Opening Problems — Model Answers

Model answers to the two problems on slide 2 of the Week 1 deck, "Markets look different through the lens of probability". In class, students answer by intuition; the full treatment comes in Week 6 (Betting and Quant).

## Model answers

### Problem 1. The 55% coin

> You keep betting on a coin that lands heads 55% of the time. Win and you gain your stake; lose and you lose it. What percentage of your money should you bet each time?

**Answer: bet 10% of your wealth every time.**

This is the Kelly criterion. For an even-money bet (net odds $b = 1$), the optimal fraction is

$$f^{*} = \frac{bp - q}{b} = p - q = 0.55 - 0.45 = 0.10$$

- Betting this fraction maximizes expected log wealth, i.e. the long-run growth rate.
- Betting twice Kelly (20%) drives long-run growth to zero.
- In practice, bettors often stake half Kelly (5%) or a quarter. Half Kelly keeps 75% of the growth with half the volatility.

### Problem 2. Three horses

> Horses A, B and C race; exactly one wins. A $1 winning bet pays $3 on A, $4 on B and $8 on C (stake included). If you split your bets so that any winner pays the same, what is the net profit?

**Answer: bet $8 on A, $6 on B and $3 on C ($17 in total). Whichever horse wins, you receive $24. The net profit is $7, or 7/17 ≈ 41% of the amount staked.**

Payout = stake × odds, so equal payouts require stakes inversely proportional to the odds. Target $24, which all three odds divide evenly.

| Horse | Odds | Stake to receive $24 | Payout if it wins |
|---|---|---|---|
| A | 3 | 24 ÷ 3 = $8 | 8 × 3 = $24 |
| B | 4 | 24 ÷ 4 = $6 | 6 × 4 = $24 |
| C | 8 | 24 ÷ 8 = $3 | 3 × 8 = $24 |
| Total | | $17 | always $24 |

Per $1, stake 8/17 (≈ $0.47) on A, 6/17 (≈ $0.35) on B and 3/17 (≈ $0.18) on C. You receive 24/17 ≈ $1.41 whatever happens, a locked-in profit. This is arbitrage.

The profit exists because the reciprocals of the odds sum to less than 1:

$$\frac{1}{3} + \frac{1}{4} + \frac{1}{8} = \frac{17}{24} \approx 0.71 < 1$$

---

## Appendix

### A. The reciprocal of the odds = the cost of receiving $1

The reciprocal of the odds is the price of "the right to receive $1 if that horse wins".

| Horse | Odds | Cost of receiving $1 |
|---|---|---|
| A | 3 | 1/3 ≈ $0.333 |
| B | 4 | 1/4 = $0.25 |
| C | 8 | 1/8 = $0.125 |

Buy all three rights and you receive exactly $1 whichever horse wins. So the sum of the reciprocals is the total cost of buying a guaranteed $1.

- Here you pay about $0.71 for a guaranteed $1, leaving about $0.29 per dollar.
- This matches the whole-number calculation above: buying $24 costs 24 × 17/24 = $17.
- If the costs sum to more than $1 (say $1.20), you pay $1.20 to receive $1. The difference is the operator's cut.

| Sum of reciprocals | Meaning |
|---|---|
| Below 1 | You can split bets to profit on every outcome (arbitrage) |
| Equal to 1 | Fair odds; each reciprocal is a probability |
| Above 1 | The excess is the operator's cut; no locked-in profit |

### B. Implied probabilities and state prices

The reciprocals of the odds are usually called implied probabilities. Strictly, this reads prices as if they were probabilities. Prices equal probabilities only when the market is fair, i.e. when a guaranteed $1 costs exactly $1.

In finance, the price of a claim that pays $1 only in a particular state is a state price (Arrow–Debreu price). The reciprocals of the odds are the state prices of the race. Their sum is the price of a guaranteed $1, i.e. the risk-free discount factor.

### C. English terms for the operator's cut

| Term | Where it is used | Meaning |
|---|---|---|
| house edge | Casinos (roulette, blackjack, …) | The share of money staked that the casino keeps over the long run |
| overround (= book margin) | Sports betting, bookmakers | How far the reciprocals of the odds sum above 100% |
| vig / vigorish / juice | US sports betting | Informal names for the bookmaker's fee |
| takeout (= track take) | Horse racing (pari-mutuel) | The share of the total pool the organizer deducts first |

The precise name for "how far the reciprocals sum above 100%" is overround; the Week 6 deck uses this definition.

### D. Overround vs house edge

The two are close but not equal. With $S$ the sum of the reciprocals of the odds:

$$\text{overround} = S - 1, \qquad \text{house edge} = 1 - \frac{1}{S}$$

| Sum of reciprocals $S$ | Overround | House edge (share lost when betting proportionally) |
|---|---|---|
| 1.05 | 5% | 4.8% |
| 1.20 | 20% | 16.7% |
| 0.71 (this problem) | −29% | −41% (a 41% gain, not a loss) |

Overround measures how inflated the cost of betting is; house edge measures how much of the stake you lose. When $S < 1$, as here, the house edge is negative and its size is the arbitrage return, 7/17 ≈ 41%.
