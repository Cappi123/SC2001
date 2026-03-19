# Lab 3 — Dynamic Programming: Unbounded Knapsack

**Course:** SC2001 / CE2101 / CZ2001 — Algorithm Design and Analysis

---

## Problem Statement

Given:
- A knapsack of capacity **C** (positive integer)
- **n** object types, each with weight `w[i]` and profit `p[i]` (all positive integers)
- **Unlimited** supply of each type

Find the **maximum total profit** of objects that fit in the knapsack.

---

## Part 1 — Recursive Definition of P(C)

Let `P(C)` = maximum profit achievable with knapsack of capacity `C`.

**Base case:**
```
P(0) = 0
```

**Recursive case:**
```
P(C) = max { p[i] + P(C - w[i])  |  0 ≤ i < n,  w[i] ≤ C }
```
If no item fits, `P(C) = 0`.

**Key insight:** Since supplies are unlimited, each object type `i` can appear in multiple subproblems. Subproblem `P(C)` depends on `P(C - w[i])` for all items `i` that fit — there is no need to track how many times each item is used.

---

## Part 2 — Subproblem Graph for P(14)

**Input:** n=3, w=[4, 6, 8], p=[7, 6, 9]

The slides use a **2D subproblem parameterisation** `P(W, n)` where `W` is remaining capacity and `n` is the number of item types still under consideration. Each node in the graph is labelled `W / n / accumulated_profit`.

```
P(14, n=3)
├── [take item 2, w=8] ──► P( 6, n=2)
│                             ├── [take item 1, w=6] ──► P( 0, n=1)  ← base
│                             └── [take item 0, w=4] ──► P( 2, n=1)  ← base
├── [take item 1, w=6] ──► P( 8, n=2)
│                             ├── [take item 1, w=6] ──► P( 2, n=1)  ← base
│                             └── [take item 0, w=4] ──► P( 4, n=1)
│                                                           └── [take item 0, w=4] ──► P( 0, n=0) ← base
└── [take item 0, w=4] ──► P(10, n=2)
                              ├── [take item 1, w=6] ──► P( 4, n=1) (shared)
                              └── [take item 0, w=4] ──► P( 6, n=1)
                                                          └── [take item 0, w=4] ──► P( 2, n=0) ← base
```

**Shared subproblems** (computed multiple times in naive recursion, solved once with memoisation): `P(2, n=1)`, `P(4, n=1)`, `P(0, n=0)`.

The graph is a **DAG** — no cycles because either `W` strictly decreases (when an item is taken) or `n` strictly decreases (when an item type is skipped), so the recursion always terminates.

> **Note on 1D vs 2D formulation:** Since supplies are unlimited, the maximum profit depends only on remaining capacity `W`. The 1D formulation `P(C)` (used in the bottom-up algorithm) is equivalent and simpler. The 2D form above is useful for visualising the top-down recursion tree.

---

## Part 3 — Bottom-Up DP Algorithm

```python
def knapsack_unbounded(C, weights, profits):
    P = [0] * (C + 1)
    for c in range(1, C + 1):
        for i in range(n):
            if weights[i] <= c:
                P[c] = max(P[c], profits[i] + P[c - weights[i]])
    return P[C]
```

**Time complexity:** O(n × C) — outer loop over capacities, inner loop over object types.

**Space complexity:** O(C) — only a 1D table is needed. Unlike the 0/1 knapsack which requires a 2D table to avoid reuse, unlimited supply means `P[c - w[i]]` in the current pass already accounts for reuse.

---

## Part 4 — Results

### 4a — w=[4,6,8], p=[7,6,9], C=14

| c | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| P[c] | 0 | 0 | 0 | 0 | 7 | 7 | 7 | 7 | 14 | 14 | 14 | 14 | 21 | 21 | **21** |

**P(14) = 21** — achieved by using item 0 (w=4, p=7) three times: 3×4=12 weight, 3×7=21 profit, with 2 units of capacity unused.

### 4b — w=[5,6,8], p=[7,6,9], C=14

| c | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| P[c] | 0 | 0 | 0 | 0 | 0 | 7 | 7 | 7 | 9 | 9 | 14 | 14 | 14 | 16 | **16** |

**P(14) = 16** — achieved by item 0 (w=5, p=7) once + item 2 (w=8, p=9): total weight=13, profit=16; or item 2 (w=8, p=9) + item 0 (w=5, p=7): same. Another optimal: item 0 ×2 (w=10, p=14) does not beat 16. Best is weight=13 with profit=16.

---

## Key Differences: 4a vs 4b

With w=[4,...] (Part a), item 0 has a higher **profit density** (7/4 = 1.75) and aligns well with capacity 14 (14 = 4×3 + 2, but 3×4=12 and the remaining 2 can't be filled). With w=[5,...] (Part b), no item divides 14 cleanly, so optimal packing leaves 1 unit unused and achieves lower profit.

---

## Files

| File | Description |
|---|---|
| `main.ipynb` | All four parts: recursive definition, subproblem graph, DP algorithm, and results |
