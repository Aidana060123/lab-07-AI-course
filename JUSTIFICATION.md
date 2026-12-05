# JUSTIFICATION — which route, and why

## 1. What was held identical

Three functions were written in the notebook: `bellman_backup` (value iteration), `epsilon_greedy` and `q_update`
(Q-learning). I wrote them myself; Claude helped me find and understand errors (see section 6). The shop, the drivers, `score_policy` and
the checks were supplied. `check_bellman_backup` and `check_q_learning` both passed (printed: "all three tests
passed" and "all tests passed"). The first tests that the backup equals the expected reward at v = 0, reward + γ·c
at v = c, and the demand-weighted average for a lumpy v. The second tests that the choice never returns an order
that does not fit and that the update changes one entry as the equation says. They do not test that Q-learning
converges or that its policy is good; the comparison measures that.

Identical for all three routes: the shop (Lecture 11.1 shop: capacity 10, price 500, unit cost 300 tenge), γ = 0.95,
the scoring rule `score_policy` (exact expected discounted return from stock 5, endless shop), and seeds 0–9 for
the two routes that use randomness. These are set in the notebook's Part 1 cell (`GAMMA`, `SEEDS`, `SHOP`) and
passed to `compare_strategies` in Parts 3 and 4. Not identical: the days. The sweep used 33,000 days, Q-learning
100,000, value iteration 0. Part 4c equalises the budgets.

## 2. Why each route behaves as it does

**Order-up-to sweep.** Principle: it searches only inside one family of policies ("top up to S"), so it can be no
better than the best member of that family. On the lecture shop (fee 0) the optimum is itself "order up to 4 when
stock <= 3", so the sweep found it: regret 0.0, level 4 on all ten seeds. With a delivery fee K = 100 the optimum
becomes "order up to 5 when stock <= 2", which is not an order-up-to rule, and the sweep still picked level 4:
regret 352.1 tenge. Part 4a shows the gap growing with the fee (54.3 at K = 50, 983.3 at K = 200, 2,864.5 at
K = 400). More days cannot remove it: the sweep's regret was 352.1 at 30,000 and at 100,000 days. The route stops
applying when the best policy lies outside the family.

**Value iteration.** Principle: the Bellman optimality backup is a contraction for γ < 1, so repeating it converges
to the optimal values and the greedy policy is optimal. This matches the run: on the lecture shop it settled in
386 sweeps (25,476 backups) with score 8,460.2, the highest of all routes, as expected because the scoring rule is
the quantity it optimises. It needs P and R; if they are unknown, or the shop changes, it cannot be run.

**Q-learning.** Principle: it replaces the expectation over the next state with one sampled day, using the same
bootstrapped target; with a decaying step size and every state-and-order pair visited often enough, the table
approaches the optimal Q. The run agrees in direction but shows the cost of sampling: at K = 100 and 100,000 days
the mean regret was 81.8 tenge (sd 86.7, min 0.0, max 296.0). Some seeds reach the optimum, some do not. It stops
being practical when days are scarce: at 1,000 days the mean regret was 844.1 (sd 339.8).

## 3. What was measured

Conditions: scoring rule `score_policy` (exact, no simulation noise in the score); γ = 0.95; seeds 0–9;
Q-learning with the notebook defaults (alpha 0.5 decaying as alpha / (1 + n/50), ε = 0.2), which I did not change;
the lecture shop (fee 0) and the shop with fee K = 100; 100,000 Q-learning days in the main tables and 1,000 to
100,000 in Part 4c. The notebook and `results.json` reproduce these numbers.

Lecture shop (fee 0), optimum 8,460.2 tenge: sweep regret 0.0 (sd 0.0), value iteration 0.0, Q-learning mean
regret 39.2 (score sd 41.5, min score 8,341.5, max 8,460.2).

Fee K = 100, optimum 7,123.3 tenge:

| Route | Regret mean | Spread | Days | Seconds per run |
|---|---|---|---|---|
| Sweep | 352.1 | sd 0.0 | 33,000 | 0.59 |
| Value iteration | 0.0 | one run | 0 | 0.01 |
| Q-learning | 81.8 | sd 86.7 | 100,000 | 4.33 |

Budget table at K = 100 (Q-learning mean regret and sd; sweep mean regret at the same days): 1,000 days: 844.1,
339.8; sweep 370.9 (it needs at least 2,200 days). 3,000: 330.4, 286.2; 370.9. 10,000: 136.0, 152.5; 370.9.
30,000: 81.1, 64.5; 352.1. 100,000: 81.8, 86.7; 352.1.

Why K = 100: in Part 4a it is the first fee at which the best order-up-to rule is clearly worse than the optimum
(regret 352.1, against 54.3 at K = 50), while the optimal policy is still a modest change from the lecture shop
("order up to 5 when stock <= 2"). At K = 400 the gap (2,864.5) is so large that it would dominate any comparison.

I compared regret, not the score, because with a fee the scores can approach or fall below zero, and a percentage
of a negative number means nothing; regret is in tenge and 0.0 is the best possible. The same seeds for every
route mean that differences between routes are not caused by different random draws.

## 4. The choice, and what would reverse it

**Recommendation.** For a shop manager who knows the demand distribution and the rules of the shop, so that the
transition table can be built, I recommend value iteration. At K = 100 it had regret 0.0, used 0 days and took
0.01 seconds, against the sweep's 352.1 and Q-learning's 81.8 (sd 86.7) after 100,000 days. On both accuracy and
cost it beats the other two.

For a manager who has only the days that pass and no model, Q-learning is the only route of the three that learns
from real days. Its mean regret was below the sweep's from 3,000 days on, though the clear gaps start later (see
section 5). But 100,000 days is about 274 years of a real shop and even 3,000 days is about 8 years, so for such a
manager every route here is expensive in time. Q-learning would be the choice if thousands of days are affordable
and the stakes justify them; otherwise a simple order-up-to rule with its level chosen from a small trial.

**What would reverse it.** If the transition table is unknown or the demand drifts, value iteration cannot be
used and Q-learning becomes the candidate. If the fee is zero and the manager can only simulate, the sweep is as
good as value iteration (regret 0.0 on the lecture shop) and the simplest. If the fee is large, the sweep loses
more (Part 4a), so the case for a model-based or learning route strengthens. If the budget is below a few thousand
days, Q-learning's mean regret (844.1 at 1,000 days) is worse than the sweep's (370.9). Note that at the 1,000- and 3,000-day budgets the sweep actually used 2,200 days, so those rows are not exact equal-days comparisons.

## 5. What this comparison cannot settle

Ten seeds and two shops (fee 0 and fee 100) are a small sample. Some differences are smaller than the spread
between seeds: at 3,000 days Q-learning's mean regret was 330.4 (sd 286.2) against the sweep's 370.9, a difference
of about 40 tenge, far below that sd, so I do not claim a winner there. Q-learning at 30,000 days (81.1) and at
100,000 days (81.8) are within one sd of each other (64.5, 86.7): the notebook does not show that more days helped
between those two budgets. I did not vary the learner's alpha, half-life or ε, so I do not know how much of
Q-learning's regret is the algorithm and how much the settings. To make the ranking more reliable I would run more
seeds (for example 50), several fees, and a small grid over alpha and ε. This tempers section 4: the
recommendation of value iteration for a manager who has the table is robust (a regret of 0.0 cannot be beaten),
but the comparison between Q-learning and the sweep at a given budget is not.

## 6. AI-use declaration

I used Claude (Anthropic's chat assistant) as a support tool during this assignment.

**Claude helped me:** find and understand errors in my code, including an unexecuted cell that still contained the old code and a typo in a function name.

**I did myself:** forked the repository, wrote the code for the three functions (`bellman_backup`, `epsilon_greedy`, `q_update`), prepared the `DECOMPOSITION.md` and `JUSTIFICATION.md` files, ran every cell in Google Colab, chose the fee K = 100, downloaded `results.json` and the notebook, and committed and submitted all files.

All results and numbers presented in this assignment came from my own notebook run.

The work and final decisions are my own. Claude was used only to help identify and understand coding errors.
