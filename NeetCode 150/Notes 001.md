# NeetCode 150 — Notes 001

**Section:** Sliding Window (4 / 6)
**Problem:** LC 567 — Permutation in String · Medium
**Status:** Solved (after fixing 2 bugs)

---

## Problem

Given `s1` and `s2`, return `true` if `s2` contains a permutation of `s1` as a **contiguous substring**.

```
s1 = "ab", s2 = "eidbaooo"  → true   ("ba")
s1 = "ab", s2 = "eidboaoo"  → false
```
Constraints: lengths ≤ 10^4, lowercase letters only.

---

## Intuition (plain English)

- Two strings are permutations of each other **iff they have the same character frequencies**.
- A permutation of `s1` inside `s2` must have length exactly `n = s1.length()` → **fixed-size window**.
- So: keep a frequency array of the current window in `s2`, slide it one step at a time, and check if it equals `s1`'s frequency array.
- Sliding = remove the char leaving on the left, add the char entering on the right. No need to recount the whole window.

**Pattern:** Fixed-size sliding window + frequency array (26 slots for lowercase letters).

---

## Final Code (Java)

```java
class Solution {
    public boolean checkInclusion(String s1, String s2) {
        int n = s1.length();
        int m = s2.length();

        if (n > m) return false;

        int[] target = new int[26];
        int[] count = new int[26];

        // Build first window
        for (int i = 0; i < n; i++) {
            int a = s1.charAt(i) - 'a';
            int b = s2.charAt(i) - 'a';
            target[a]++;
            count[b]++;
        }

        if (Arrays.equals(count, target)) return true;

        // Slide the window
        for (int i = n; i < m; i++) {
            int a = s2.charAt(i - n) - 'a';  // char leaving
            int b = s2.charAt(i) - 'a';      // char entering
            count[a]--;
            count[b]++;
            if (Arrays.equals(count, target)) return true;
        }

        return false;
    }
}
```

---

## Complexity

- **Time:** O(n + 26·(m − n)) → **O(m)**. Each slide does O(1) updates and one `Arrays.equals` over 26 slots (a constant).
- **Space:** **O(1)**. Two arrays of fixed size 26, independent of input size.

**Optional optimization:** keep a `matches` counter (how many of the 26 slots are equal) and update it only for the 2 changed slots per slide. This avoids the 26-wide compare, though it's still O(m) overall.

---

## Mistake Log

| # | Mistake | Why it's wrong | Fix |
|---|---------|----------------|-----|
| 1 | `count == target` | `==` on arrays compares **references** (same object?), not contents → always `false` here | `Arrays.equals(count, target)` |
| 2 | `count[i-n]--; count[i]++;` | Used the **position in s2** as the index instead of the **character** → wrong slots + `ArrayIndexOutOfBoundsException` once `i ≥ 26` | `count[s2.charAt(i) - 'a']++` |

**Rules to remember:**
- `==` on arrays/objects compares references. Use `Arrays.equals()` / `.equals()`.
- Char-indexed array → always map with `charAt(i) - 'a'`, never the raw index `i`.
- If the first loop does it right and the second loop doesn't, compare them line by line.

---

## Recall Card

> **LC 567:** Fixed window of size `len(s1)` over `s2`. Compare 26-slot frequency arrays; slide by −left char, +right char. O(m) time, O(1) space.
