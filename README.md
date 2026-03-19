# SC2001 — Algorithm Design and Analysis


---

## Projects

| Lab | Topic | Notebook | Documentation |
|---|---|---|---|
| [Lab 1](Lab1/) | Integration of Mergesort & Insertion Sort | [main.ipynb](Lab1/main.ipynb) | [README_Lab1.md](Lab1/README_Lab1.md) |
| [Lab 2](Lab2/) | Dijkstra's Algorithm | [main.ipynb](Lab2/main.ipynb) | [README_Lab2.md](Lab2/README_Lab2.md) |
| [Lab 3](Lab3/) | Dynamic Programming — Unbounded Knapsack | [main.ipynb](Lab3/main.ipynb) | [README_Lab3.md](Lab3/README_Lab3.md) |

---

## Lab 1 — Hybrid Mergesort + InsertionSort

**Problem:** MergeSort has high recursive overhead on small subarrays. A hybrid algorithm switches to InsertionSort when the subarray size falls at or below a threshold **S**.

**Key results:**

| Part | Finding |
|---|---|
| (a) Implementation | `hybridSort(arr, C, S)` — recurse with MergeSort until size ≤ S, then InsertionSort |
| (b) Data | Arrays of 1,000 – 10,000,000 random integers; 10M used for Part (d) |
| (c.i) Fixed S=32, vary n | Key comparisons grow as **Θ(n log n)** — empirical matches theory |
| (c.ii) Fixed n, vary S | Three regions: flat (same recursion depth), sudden increase (depth change), noise spikes |
| (c.iii) Optimal S | **S ≈ 10–16** minimises key comparisons across all tested input sizes |
| (d) vs MergeSort (10M) | HybridSort: **+2.87% more comparisons** but **−7.18% faster** CPU time |

**Time complexity:** Θ(nS + n log₂(n/S)) = Θ(n log n), since S is a small constant.

---

## Lab 2 — Dijkstra's Algorithm

**Problem:** Analyse how graph representation and priority queue choice affect Dijkstra's time complexity.

| | Implementation A | Implementation B |
|---|---|---|
| Graph | Adjacency Matrix | Adjacency List |
| Priority Queue | Array (linear scan) | Binary Min-Heap (`heapq`) |
| Time Complexity | **Θ(V²)** | **Θ((V + E) log V)** |

**Key results:**

| Part | Finding |
|---|---|
| (a) Matrix + Array | Runtime flat as E varies (O(V²) dominates); grows quadratically with V |
| (b) List + Heap | With fixed V: O(E) linear growth; with fixed E: O(V log V) |
| (c) Comparison | A wins for **dense** graphs (E ≈ V²); B wins for **sparse** graphs (E ≈ V or road/social networks) |

**Crossover:** Implementation B is better when E < V² / log V.

---

## Lab 3 — Dynamic Programming: Unbounded Knapsack

**Problem:** Knapsack of capacity C, n object types with unlimited supply. Maximise total profit.

**Recursive definition:**
```
P(0) = 0
P(C) = max{ p[i] + P(C − w[i])  |  0 ≤ i < n,  w[i] ≤ C }
```

**Bottom-up DP:** Fill table `P[0..C]` in order — O(n × C) time, O(C) space.

**Results:**

| Dataset | C | w | p | P(C) | Optimal packing |
|---|---|---|---|---|---|
| (4a) | 14 | [4, 6, 8] | [7, 6, 9] | **21** | Item 0 × 3 (weight 12, profit 21) |
| (4b) | 14 | [5, 6, 8] | [7, 6, 9] | **16** | Item 0 × 1 + Item 2 × 1 (weight 13, profit 16) |

---

## Repository Structure

```
SC2001/
├── README.md                   
├── docs/
│   ├── manuals/                ← Lab specifications
│   │   ├── Project1.pdf        
│   │   ├── Project2.pdf         
│   │   └── Project3.pdf        
│   └── slides/                 ← Lab presentations
│       ├── SC2001_lab1.pptx    
│       ├── SC2001_lab2.pptx    
│       └── SC2001_lab3.pptx    
├── Lab1/
│   ├── main.ipynb              ← implementation + experiments
│   ├── README_Lab1.md          ← documentation
│   └── data/                   ← generated CSV snapshots
├── Lab2/
│   ├── main.ipynb              
│   └── README_Lab2.md         
└── Lab3/
    ├── main.ipynb              
    └── README_Lab3.md          
```
