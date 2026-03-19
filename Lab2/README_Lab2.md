# Lab 2 — Dijkstra's Algorithm

**Course:** SC2001 — Algorithm Design and Analysis

---

## Problem Statement

The choice of graph representation and priority queue affects Dijkstra's time complexity. This lab implements and compares two configurations:

| | Implementation A | Implementation B |
|---|---|---|
| Graph | Adjacency Matrix | Adjacency List |
| Priority Queue | Unsorted Array (dict) | Binary Min-Heap (`heapq`) |
| Time Complexity | **O(V²)** | **O((V + E) log V)** |

---

## Implementation Overview (`main.ipynb`)

### Implementation A — Adjacency Matrix + Array PQ

```
dijkstra(matrix, source):
    dist[source] = 0, dist[others] = ∞
    Q = all vertices in a dict {vertex: dist}
    while Q not empty:
        u = extractCheapest(Q)       ← O(V) linear scan
        for each neighbour v of u:
            relax(u, v)              ← update dist[v] in Q
```

`extractCheapest` is a linear scan (`min(Q, key=Q.get)`) — O(V) per extraction, giving **O(V²)** overall.

**Bug fixed:** The original code had `.any()` appended to a scalar numpy boolean comparison (`dist_from_source[v-1] > ...`). While `.any()` on a numpy scalar technically works, it is semantically incorrect (it is a method for arrays). The fix removes `.any()` so the comparison is a direct boolean.

### Implementation B — Adjacency List + Min-Heap

```
dijkstra(graph, start):
    dist[start] = 0
    pq = [(0, start)]               ← min-heap
    while pq:
        (d, u) = heappop(pq)        ← O(log V)
        if u already explored: skip
        for each (v, w) in adj[u]:
            if d + w < dist[v]:
                dist[v] = d + w
                heappush(pq, (dist[v], v))  ← O(log V)
```

Uses **lazy deletion**: stale heap entries are skipped via the `explored` set. This gives **O((V + E) log V)** time.

### Implementation C — Clean Final Comparison (`_dijkstra_matrix_array` / `_dijkstra_list_heap`)

The last cell provides clean, self-contained versions of both algorithms timed with `time.perf_counter` (median of multiple repeats). Results are shown as a grouped bar chart across edge densities.

---

## Empirical Analysis

### Part (a) — Matrix + Array PQ

- **Vary E (fixed V=100):** Time is nearly **flat** as E increases — the O(V²) cost is dominated by vertex extraction, not edge relaxation.
- **Vary V (fixed E=45):** Time grows **quadratically** with V, confirming O(V²).

### Part (b) — List + Min-Heap

- **Vary V (fixed E=3000 or E=20000):** Time grows roughly as **O(V log V)** for sparse graphs. Heap push/pop operations scale with log V.
- **Vary E (fixed V=50):** Time increases slightly with E since more edges mean more potential heap pushes — O(E log V).

### Part (c) — Comparison

| Scenario | Better Implementation | Reason |
|---|---|---|
| Dense graphs (E ≈ V²) | **A** (Matrix + Array) | O(V²) beats O(E log V) = O(V² log V) for large E |
| Sparse graphs (E ≈ V) | **B** (List + Heap) | O(V log V) beats O(V²) |
| Space | **B** (List + Heap) | O(V + E) vs O(V²) for the matrix |

**Crossover:** Implementation B becomes preferable when `E < V² / log V`. For most real-world graphs (roads, social networks) which are sparse, Implementation B is the practical choice.

---

## Files

| File | Description |
|---|---|
| `main.ipynb` | Both implementations, experiments, and comparison |

---

## Bugs Fixed

| Location | Issue | Fix |
|---|---|---|
| Cell 0 (`dijkstra` matrix version) | `.any()` called on scalar numpy boolean expression | Removed `.any()` — the comparison already returns a plain boolean |
| Cell 7 (density-based experiment) | `dist[v] = dist[u] + weight` used `dist[u]` while the condition checked `current_dist + weight` — inconsistency in relaxation | Changed to `dist[v] = current_dist + weight` for consistency |
