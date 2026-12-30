# Cheapest Flights Within K Stops (LC 787)

Link: https://leetcode.com/problems/cheapest-flights-within-k-stops/description/
Pattern: Dijkstra with an extra number (flights used) in each heap entry, plus a skip rule for speed.
Date solved: 2026-12-30 (new problem, asked in an Airbnb interview)

## Problem
`n` cities, one-way flights `[from, to, price]`. Find the cheapest price from `src` to `dst` using **at most `k` stops** (cities in the middle). Return -1 if impossible.

Example: n=4, flights = [[0,1,100],[1,2,100],[2,0,100],[1,3,600],[2,3,200]], src=0, dst=3, k=1 → **700** (0→1→3). The cheapest route overall is 0→1→2→3 = 400, but it has 2 stops, which is too many.

## Core insight
- Plain Dijkstra keeps only the cheapest price per city. Here that is wrong: a cheap way that already used all its flights cannot fly onward, while a pricier way with flights to spare can. So **keep both**.
- Each heap entry carries three numbers: `{city, total price so far, flights taken so far}`.
- **k stops = k + 1 flights.** This is the classic off-by-one. Name the variable `flightsTaken`, not `stops`, and compare with `k + 1`.
- Two parts, two jobs:
  - The flights count in each entry makes the answer **correct**.
  - The `bestFlightsTaken` skip check makes it **fast**.

## Plan in plain words
1. Build an adjacency map: city → list of `{destination, price of that one flight}`.
2. `bestFlightsTaken[city]` starts at a huge number for every city (including the source).
3. Heap sorted by price. Push `{src, 0, 0}`.
4. Pop the cheapest entry:
   1. If the city is the destination, return its price. The first destination popped is the cheapest valid one.
   2. If `bestFlightsTaken[city] <= flights`, skip it. An earlier pop was cheaper and used no more flights.
   3. Otherwise set `bestFlightsTaken[city] = flights`.
   4. For each flight leaving the city: `flightsTaken = flights + 1`. If `flightsTaken <= k + 1`, push `{destination, price + flight price, flightsTaken}`.
5. If the heap empties, return -1.

## Hand trace (example above, k = 1, so at most 2 flights)
| Pop | Action | Pushes |
|---|---|---|
| {0, 0, 0} | best[0] = 0 | {1, 100, 1} |
| {1, 100, 1} | best[1] = 1 | {2, 200, 2}, {3, 700, 2} |
| {2, 200, 2} | best[2] = 2. Flights from 2 would be the 3rd flight, which is over the limit of 2 | none |
| {3, 700, 2} | city is the destination | **return 700** |

## Complexity (derived with reasons)
- **Time: O(k · E · log(k · E))**, where E = number of flights.
  - A city is expanded only when it comes out with strictly fewer flights than any earlier pop, and flights range from 1 to k + 1. So one city is expanded at most k + 1 times.
  - Each expansion walks that city's outgoing flights, so over all cities one "round" touches E flights. With k + 1 rounds there are at most about k · E pushes.
  - Each push or poll costs log of the heap size, and the heap can hold up to about k · E entries. Stale entries are skipped, as in Network Delay Time.
- **Space: O(k · E + n)**. The heap holds up to about k · E entries, the map holds E, and `bestFlightsTaken` holds n.
- Without the skip check, an unreachable destination on a dense graph pushed the same cities over and over until it ran out of memory (tested: 100 cities, all pairs). With the check it finished in about 20 ms.

## Final code (verified: 20,000 random graphs vs a Bellman-Ford reference, 0 mismatches)
```java
class Solution {
    public int findCheapestPrice(int n, int[][] flights, int src, int dst, int k) {

        Map<Integer,List<int[]>> map = new HashMap<>();

        int bestFlightsTaken[] = new int[n];
        for(int i=0;i<n;i++){
            bestFlightsTaken[i] = Integer.MAX_VALUE;
        }

        for(int i=0;i<flights.length;i++){
            int flight[] = flights[i];
            int source = flight[0];
            if(map.containsKey(source)){
                List<int[]> destinations = map.get(source);
                destinations.add(new int[]{flight[1],flight[2]});
            }else{
                List<int[]> destinations = new ArrayList<>();
                destinations.add(new int[]{flight[1],flight[2]});
                map.put(source,destinations);
            }
        }

        PriorityQueue<int[]> minHeap = new PriorityQueue<>((a,b) -> a[1]-b[1]);
        minHeap.offer(new int[]{src, 0, 0});

        while(minHeap.size()>0){
            int[] flight = minHeap.poll();
            if(flight[0]==dst){
                return flight[1];
            }
            if(bestFlightsTaken[flight[0]]<= flight[2]) continue;
            bestFlightsTaken[flight[0]] = flight[2];
            List<int[]> destinations = map.get(flight[0]);
            if(destinations == null) continue;
            for(int[] destination: destinations){
                int flightsTaken = flight[2]+1;
                if(flightsTaken<=k+1){
                    int cost = flight[1]+destination[1];
                    minHeap.offer(new int[]{destination[0],cost,flightsTaken});
                }
            }
        }

        return -1;
    }
}
```

## Cue
"Cheapest route with a limit on stops" → Dijkstra, with the flights count riding in each heap entry. Then add the best-flights skip check so it does not repeat work.

## Mistakes made (read these before pasting)
| Mistake | Fix |
|---|---|
| `destination[2]` for the price, but each small array has only 2 slots `{city, price}` | Slot 0 = city, slot 1 = price. It crashed with ArrayIndexOutOfBounds. |
| `stops <= k` where `stops` counted flights taken | k stops = k + 1 flights, so the check is `flightsTaken <= k + 1`. Name it `flightsTaken`. |
| Tried `stops < k` as a fix | Wrong direction. Check against the example (k = 1 needs 2 flights) and against k = 0. |
| No skip check, so the same city was pushed again and again | Add `bestFlightsTaken`. It ran out of memory on a dense unreachable case without it. |
| Setting the source's best to 0 up front would skip the whole search | Start every slot huge. The first pop of the source sets its own slot. |
| Order on pop matters | Destination check first, then the skip check, then update `best`, then expand. |
| Complexity slip: said "1 + 2 + 3 + k" for expansions of a city | Those are labels, not a sum. Count them: at most k + 1 expansions per city. |
| Complexity slip: wrote `E log k` | The k belongs on E, not inside the log. Total pushes ≈ k · E, so time is k · E · log(k · E). |
