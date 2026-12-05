# DECOMPOSITION — the task in named parts, before any code

**The task:** given the shop, obtain an ordering policy by each of three routes (order-up-to sweep, value
iteration, Q-learning), score all three by one rule, see what changes when one condition of the shop changes,
and recommend one route in writing.

## 1. The subproblems

1. **Shop and scoring rule (supplied).** The shop: state = morning stock, action = units ordered, reward = the
   day's profit in tenge, optional delivery fee `order_fixed_cost`. The scoring rule `score_policy`: exact
   expected discounted return from stock 5 in an endless shop with γ = 0.95.
2. **Order-up-to sweep.** Simulate the shop for each level S, score each "top up to S" rule, keep the best.
3. **Value iteration.** Given the table P and rewards R, repeat the Bellman backup until V settles, then take the
   greedy policy.
4. **Q-learning.** From sampled days only, learn Q(s, a) with ε-greedy choice and a decaying step size, then take
   the greedy policy.
5. **Comparison harness.** Run all routes on the same shop, γ, scoring rule and ten seeds; report score, regret,
   env steps, backups, seconds per run and spread (sd, min, max).
6. **Condition change.** Choose a delivery fee K > 0, run all routes again, and compare Q-learning and the sweep at
   equal day budgets (1,000 to 100,000).
7. **Write-up.** Turn the measurements into a recommendation for a named shop manager.

Completeness check: every Part (1–5) of the notebook maps to one or two of these subproblems, and each of the
three routes in the task sentence has exactly one. No measurement appears in two subproblems: 1 only scores,
2–4 only produce policies, 5–6 only run and tabulate, 7 only argues.

Smaller set: 5 and 6 could be merged, because 6 is 5 with another fee. I keep them apart because 6 adds a new input
(the fee K) and a new axis (the day budget), and it fails in a different way (a fee that is too small shows no gap).

## 2. Inputs, outputs and data flow

| # | Input | Output |
|---|---|---|
| 1 | policy (table, one order per stock level), γ, fee | score (float, tenge) |
| 2 | simulator, list of levels S, seeds | best level, policy, score |
| 3 | P (array, actions × states × states), R (array, states × actions), γ | V (states,), Q (states × actions), policy |
| 4 | simulator, number of days, seed, alpha, half-life, ε | Q table (states × actions), policy |
| 5 | policies from 2–4, scoring rule, seeds | table of regret, cost and spread |
| 6 | fee K, day budgets | the same table at fee K, and regret per budget |
| 7 | tables, results.json | JUSTIFICATION.md |

Flow: 1 defines the shop and the score; 2, 3 and 4 each produce a policy; 1 scores each policy; 5 collects the
scores into one table; 6 repeats 5 with the fee and the budgets; the numbers go to results.json; 7 uses them.

Wrong or unusable input: value iteration that does not settle within its sweep limit is reported as not
converged, not scored as optimal. An order that does not fit on the shelf is illegal: the choice function only
draws from legal orders, and the backup returns finite values on legal actions only. Q-learning with too few days
is still scored and reported with its regret, however large.

## 3. Constraints, assumptions and the reason for the split

Constraints: the sweep and Q-learning may use only simulated days; value iteration may use P and R; all routes must
share the same shop, γ, scoring rule and seeds; every number in the write-up must be one my notebook printed.

Assumptions: the shop does not change (P and R are fixed), which matters for 3 and 4; the scoring rule is exact
and endless, so value iteration is exactly optimal under it, which matters for 3 and 5; ten seeds are enough to
show the spread, which matters for 4, 5 and 6.

Why this split: one subproblem per route, because each route needs different knowledge of the shop (a simulator,
a table, or only days), and that difference is the point of the lab.

Rejected alternative: splitting by stage (build all models, then all learners, then all evaluations). I rejected
it because a failure in one route could not then be located without rerunning everything, and the difference in
what each route needs would disappear from the structure.

The assumption that would hurt most if wrong: that the scoring rule (exact value, endless shop, γ = 0.95) is the
right measure. If it is not, all regrets are measured against the wrong target.
