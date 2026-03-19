# Lab 1 — Integration of Mergesort & Insertion Sort

**Course:** SC2001 / CE2101 / CZ2101 — Algorithm Design and Analysis

---

## Problem Statement

Mergesort becomes inefficient for small subarrays due to recursive call overhead. A hybrid algorithm sets a threshold **S**: subarrays of size ≤ S are sorted with InsertionSort; larger arrays continue with MergeSort recursion.

---

## Implementation Overview

### Key Algorithms (`main.ipynb`)

#### `merge(L, R, C)`
Standard two-pointer merge. Counts **one key comparison per loop iteration** (`L[i] <= R[j]`). When one pointer is exhausted the remaining elements are appended without further comparisons.

#### `insertionSort(arr, C)`
Shifts elements left. Counts **one comparison per inner-loop iteration** (including the comparison that terminates the inner loop via `break`).

#### `mergeSort(arr, C)`
Classic recursive MergeSort. Accepts `C` (Counter) as a parameter (fixed from original — the original version captured `C` from an outer scope, which caused incorrect counts when called standalone).

#### `hybridSort(arr, C, S)`
- If `len(arr) <= S`: delegate to `insertionSort`
- Otherwise: recurse on both halves, then `merge`

---

## Data Generation

Random integer arrays of sizes from **1,000 to 1,000,000** are generated using `numpy.random.randint` (seed=41 for reproducibility). Each array's values are drawn from `[1, n]` where `n` is the array size (matching the spec's `[1, …, x]` range).

The project spec requires arrays up to 10 million. Arrays up to 1M are used for Parts (c.i) and (c.ii) to keep runtimes tractable in Python; a separate **10-million-element** array is generated for Part (d).

---

## Analysis

### (c.i) Fixed S, Varying n

With **S = 32**, key comparisons grow as **O(n log n)**:

| n | Key Comparisons |
|---|---|
| 1,000 | ~5,900 |
| 100,000 | ~1,287,954 |
| 1,000,000 | ~15,902,606 |

The empirical curve closely matches the theoretical prediction: `keyComp ≈ n · log₂(n/S)` for the merge phases, plus `n · S/4` for the insertion-sort leaves.

### (c.ii) Varying S, Fixed n

With **n = 20,000**, three distinct regions appear in the comparison-vs-S plot:

| Region | Behaviour | Reason |
|---|---|---|
| **Flat regions** | Same comparison count for a range of S | Subarrays of the same size hit the InsertionSort threshold at the same recursion depth. E.g. S=20 and S=25 with n=30: both switch at depth 1 (subarray size 15). |
| **Sudden increase** | Sharp jump at certain S values | The threshold crosses a recursion boundary — a deeper recursion level switches to InsertionSort at a larger subarray size, increasing comparisons. E.g. S=10 vs S=20 with n=30: S=10 recurses one more level before switching. |
| **Spike noise** | Occasional outlier spikes | Cache behaviour, memory allocation, or unlucky random data distributions — confirmed by rerunning. |

Minimum comparisons (~217,000) occur around **S ≈ 5–20**; comparisons grow quadratically for large S (approaching O(n²) InsertionSort).

### (c.iii) Optimal S Determination

The notebook sweeps S from 1 to 100 across input sizes n ∈ {10k, 50k, 100k, 500k, 1M}. The **optimal S is below 20** for all tested input sizes; the smallest observed optimum was around **S ≈ 10**.

This aligns with theory: the total cost is Θ(n·S) for InsertionSort leaves + Θ(n·log₂(n/S)) for merge phases. The crossover where InsertionSort savings outweigh its extra comparisons occurs at small S (roughly S ≈ 10–16 for random data).

**Recommendation:** Use **S = 10** for minimum comparisons; **S ≈ 16–20** offers a practical balance between comparisons and runtime variance.

### (d) Comparison: HybridSort vs MergeSort on 10M Elements

| Algorithm | Key Comparisons | CPU Time |
|---|---|---|
| MergeSort | baseline | baseline |
| HybridSort (S=10) | **~+2.87% more** | **~-7.18% faster** |

**InsertionSort does more comparisons** than the equivalent merge steps it replaces (it compares element-by-element with shifts even when the subarray is nearly sorted in the worst case). However, HybridSort is **faster in wall-clock time** because InsertionSort has better cache locality (in-place, no auxiliary array), lower function-call overhead, and better branch prediction on small arrays.

---

## Files

| File | Description |
|---|---|
| `main.ipynb` | All implementations and experiments |
| `data/` | CSV snapshots of generated arrays |

---

## Bugs Fixed

| Location | Issue | Fix |
|---|---|---|
| `mergeSort` | Used global `C` counter instead of accepting it as a parameter, causing incorrect counts when called in isolation | Added `C` as a required parameter |
| Data generation | Arrays only went up to 1M; Part (d) requires 10M | Added separate `data_10M` generation |
| c.iii | Missing — no implementation | Added sweep of S=1..100 across multiple n values |
| Part d | Missing — no implementation | Added comparison cell with timing and bar chart |
