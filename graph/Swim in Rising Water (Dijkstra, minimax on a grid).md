# Swim in Rising Water (Dijkstra, minimax on a grid)

**Problem:** LeetCode 778. You're given an `n x n` grid of elevations. At time `t`, you can swim from a cell to a neighbouring cell (up, down, left, right) if **both** cells have elevation at most `t`. Starting at the top-left at time 0, return the least time until you can reach the bottom-right.

**Link:** https://leetcode.com/problems/swim-in-rising-water/

**Pattern:** Dijkstra with a **minimax** cost: the cost of a path is the **maximum** elevation along it, and we want the path whose maximum is smallest. Same family as Path With Minimum Effort.

---

## Core insight

Example grid:

```
0  2
1  3
```

```
Route 1: right, then down   cells 0, 2, 3   highest = 3
Route 2: down, then right   cells 0, 1, 3   highest = 3
```

What decides the finishing time is not the number of steps or a total. It is the **highest elevation on the route**, because you have to wait until the time reaches it. So the answer here is 3.

Two layers (this is the part that confused me at first):
- **One path:** its score is the **maximum** elevation along it.
- **Many paths to a cell:** the cell's stored score is the **minimum** over all those maxima.

So "max, then min": max scores a path, min picks among paths. That's why unreached cells start at `Integer.MAX_VALUE`. Any real path will beat it.

New score for a neighbour:

```
newScore = max( popped score,  neighbour's elevation )
```

Use the **popped score**, not the popped cell's own elevation. The popped score already holds the highest elevation so far, which can be bigger than the cell's own elevation. Example: popped score 5, neighbour's elevation 2, so new score = max(5, 2) = 5. You arrive at time 5, and 2 is already low enough to step into immediately.

Dijkstra works because a path's score never goes down when you extend it, so a cell's best score is final when it is popped.

## What differs from Path With Minimum Effort

| | Path With Minimum Effort | Swim in Rising Water |
|---|---|---|
| Maximum of | height **difference** between neighbours | **elevation** of the cell you step into |
| Start cell's score | 0 | `grid[0][0]` (you can't start before the time reaches it) |
| New score | `max(effort so far, |difference|)` | `max(score so far, neighbour's elevation)` |

Everything else is the same: score grid, heap of `{row, col, score}`, stale check, strictly-smaller check, update and push together.

## Plain-words plan

1. `score` grid: `grid[0][0]` at the start, `MAX_VALUE` elsewhere. Min-heap of `{row, col, score}` with the start pushed first.
2. While the heap isn't empty: pop. **Stale check:** if the popped score is bigger than `score[r][c]`, skip.
3. For each of the four neighbours: bounds check, then `t = max(popped score, grid[nR][nC])`. If `t` is **strictly smaller** than the neighbour's stored score, store it **and** push `{nR, nC, t}`.
4. Return `score[m-1][n-1]`. (Optional: return as soon as the target cell is popped. Its score is final.)

## Hand trace on the example

```
0  2
1  3
```

| Pop `{r, c, score}` | Neighbours | Result |
|---|---|---|
| (0,0,0) | down (1,0): max(0,1) = 1, right (0,1): max(0,2) = 2 | both updated and pushed |
| (1,0,1) | up (0,0): max(1,0) = 1, not smaller than 0, skip. Right (1,1): max(1,3) = 3 | (1,1) = 3, pushed |
| (0,1,2) | down (1,1): max(2,3) = 3, not smaller than 3, skip | nothing |
| (1,1,3) | the target | score 3 |

Final `score` grid: `0 2 / 1 3`. Answer: 3 ✓.

## Complexity

C = n * n cells. Each cell has at most 4 neighbours, so the number of edges E is at most 4C.

- **Time: O(C log C), which is O(n² log n).** At most E pushes. Each push or pop costs log of the heap size, at most log E, the same order as log C. The constant 4 drops out. In terms of n, `C = n²` and `log(n²) = 2 log n`.
- **Space: O(C), which is O(n²).** The `score` grid holds C numbers, and the heap holds at most 4C entries.

## Other ways to solve it (good for later)

- **Binary search on the answer + BFS:** for a time `t`, BFS the grid using only cells with elevation at most `t`. Binary search the smallest `t` that reaches the target. Same idea as Koko Eating Bananas.
- **Union-Find:** add cells in increasing order of elevation, merging each with its already-added neighbours. The answer is the elevation of the cell you add when the start and the target first become connected.

## Final code (tested)

Checked on the LeetCode examples, a 1x1 grid, and 3,000 random grids (half of them permutations of `0..n²-1`) against a reference (binary search + BFS), with no mismatches.

```java
class Solution {
    public int swimInWater(int[][] grid) {
        int m = grid.length;
        int n = grid[0].length;
        int[] row = new int[]{1, 0, -1, 0};
        int[] col = new int[]{0, 1, 0, -1};

        int score[][] = new int[m][n];
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (i == 0 && j == 0) {
                    score[i][j] = grid[i][j];           // start cell: its own elevation
                } else
                    score[i][j] = Integer.MAX_VALUE;    // unreached
            }
        }

        PriorityQueue<int[]> minHeap = new PriorityQueue<>((a, b) -> a[2] - b[2]);   // {row, col, score}
        minHeap.offer(new int[]{0, 0, score[0][0]});

        while (minHeap.size() > 0) {
            int[] arr = minHeap.poll();
            int s = arr[2];
            int r = arr[0];
            int c = arr[1];
            if (s > score[r][c]) continue;                          // stale entry

            for (int i = 0; i < 4; i++) {
                int nR = r + row[i];
                int nC = c + col[i];

                if (nR < m && nR >= 0 && nC < n && nC >= 0) {
                    int t = Math.max(s, grid[nR][nC]);              // max along the path
                    if (score[nR][nC] <= t) continue;               // not strictly better
                    score[nR][nC] = t;
                    minHeap.offer(new int[]{nR, nC, t});            // push a NEW array
                }
            }
        }
        return score[m - 1][n - 1];
    }
}
```

## Mistakes and notes

| Item | What happened | Fix / rule |
|---|---|---|
| New score | First described it as a subtraction/sum | A path's score is the highest elevation, so use `max(popped score, neighbour's elevation)` |
| Starting value | Said the other cells should start at the minimum, "because we need the maximum" | They start at `MAX_VALUE`. The "max" is how a path is scored, the "min" is how paths are compared, and unreached cells need a value that any real path beats |
| Which score goes into the max | Said "the current cell's value" | Use the **popped score**. It already holds the highest elevation so far |
| Heap entry | Said "the value of the cell and its score" | Three numbers: `{row, col, score}` |
| Early return | Couldn't see why you could stop when the target is popped | The first time a cell is popped with its best score, that score is final. Optional, and the answer doesn't change |
| Complexity | Said "C log E", with E loosely defined | E is at most 4C, so `E log E` is `C log C`. In terms of n: O(n² log n) time, O(n²) space |
| Code | Clean on the first paste, no compile errors | Keep the habit: plan in plain words, trace on a tiny grid, then code |

## One-line summary

Same Dijkstra as Path With Minimum Effort. Change two things: the start cell's score is `grid[0][0]`, and the new score is `max(popped score, neighbour's elevation)`.
