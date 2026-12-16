# Design Add and Search Words Data Structure, LeetCode 211

**Link:** https://leetcode.com/problems/design-add-and-search-words-data-structure/
**Pattern:** Trie plus DFS (a wildcard forces you to try many branches)
**Date solved:** 2026-12-16

## Problem
Build a `WordDictionary` with:
- `addWord(word)`: store a word.
- `search(word)`: true if some stored word matches. The `.` matches any single letter.

Example: add `bad`, `dad`, `mad`. Then `pad` is false, `bad` is true, `.ad` is true, `b..` is true.

## Core insight
`addWord` is exactly the Trie `insert`. Only `search` changes. A plain letter has one path to follow. A dot has up to 26 paths, and you must try every non-null child, because the first one you pick may fail while another succeeds. That is a DFS: a method that calls itself on each child.

Two details to remember:
- You look at the **current node's** children, not the root. A dot can appear at any depth.
- You do not restart from the top. You continue from the child, with the letters after the dot (index + 1).

## Plan in plain words
`dfs(node, word, index)` has three cases, in this order:
1. **End of the word** (`index == word.length()`): return `node.ending`. Reaching the end is not enough. Searching `ba` when only `bad` is stored reaches the `a` node, but its `ending` is false.
2. **Ordinary letter:** if that slot is `null`, return false. Otherwise return `dfs(child, word, index + 1)`.
3. **Dot:** loop over all 26 slots. For each non-null child, if `dfs(child, word, index + 1)` is true, return true straight away. After the loop, return false.

`search(word)` just calls `dfs(root, word, 0)`.

## Hand trace (bad, dad, mad)
- `pad`: root has no `p` slot, so false.
- `bad`: b, a, d, end of word, `ending` is true, so true.
- `.ad`: the dot tries b, d, m. The `b` branch matches `ad`, so true, and it stops there.
- `b..`: b, then the dot tries the `a` child, then the second dot tries the `d` child, end of word with `ending` true, so true.
- `.ax`: all three branches fail on `x`, so false.

## Complexity
- **addWord:** O(L), same as Trie insert.
- **search with no dots:** O(L), one path.
- **search with dots:** O(N * L) worst case. N is the number of stored words and L is the length of a word. N is NOT the number of dots. The dots only decide how many paths you follow. The loose bound is 26^L, but the search can never visit more nodes than the trie holds, and the trie holds at most N * L nodes.
- **Space:** O(N * L) nodes, same as the Trie. Recursion adds O(L) call stack depth. The 26 per node is a constant.

Mohit derived this by voice: 26^1 after the first dot, 26^2 after the second, 26^L after L dots, capped by the trie size N * L.

## Final code (verified)
Compiled and checked against a brute-force matcher: 3,000 random dictionaries with 25 queries each (including dots), 0 mismatches.

```java
class TrieNode {
    TrieNode[] children = new TrieNode[26];
    boolean ending;
}

class WordDictionary {
    TrieNode root;

    public WordDictionary() {
        this.root = new TrieNode();
    }

    public void addWord(String word) {
        TrieNode curr = root;
        for (char ch : word.toCharArray()) {
            int slot = ch - 'a';
            if (curr.children[slot] == null) {
                curr.children[slot] = new TrieNode();
            }
            curr = curr.children[slot];
        }
        curr.ending = true;
    }

    public boolean search(String word) {
        return dfs(root, word, 0);
    }

    private boolean dfs(TrieNode node, String word, int index) {
        if (index == word.length()) {
            return node.ending;
        }
        if (word.charAt(index) != '.') {
            int slot = word.charAt(index) - 'a';
            if (node.children[slot] == null) return false;
            return dfs(node.children[slot], word, index + 1);
        }
        for (int i = 0; i < 26; i++) {
            if (node.children[i] != null) {
                if (dfs(node.children[i], word, index + 1)) return true;
            }
        }
        return false;
    }
}
```

## Mistakes to avoid
| Mistake | Fix |
|---|---|
| `class TrieNode(){` | No parentheses: `class TrieNode {` |
| `new TrieNode[]` | Needs a size: `new TrieNode[26]` |
| `new TreiNode()`, `urr.children` | Typos: `TrieNode`, `curr` |
| `curr = root;` with no type | `TrieNode curr = root;` |
| Thought one non-null child is enough for a dot | Try every non-null child. Return true if any one works |
| Looked at the root's children for a dot | Look at the current node's children, at any depth |
| End of word returned plain true | Return `node.ending` |
| Dot loop passed `index` | Pass `index + 1`, since the dot is a matched letter |
| Thought N is the number of dots | N is the number of stored words |

## Related problems
- LC 212 Word Search II (trie plus backtracking on a grid)
- LC 648 Replace Words
- LC 1268 Search Suggestions System
