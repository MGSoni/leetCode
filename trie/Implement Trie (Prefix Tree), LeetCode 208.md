# Implement Trie (Prefix Tree), LeetCode 208

**Link:** https://leetcode.com/problems/implement-trie-prefix-tree/
**Pattern:** Trie (prefix tree). Use it when you need many word lookups and prefix checks.
**Date solved:** 2026-12-16

## Problem
Build a `Trie` with:
- `insert(word)`: add a word.
- `search(word)`: true only if this exact word was inserted.
- `startsWith(prefix)`: true if any inserted word begins with the prefix.

Only lowercase letters a to z.

## Core insight
Words that share a prefix share the same path of nodes. Each node represents one letter at one position. The path from the root to a node spells a prefix.

The difference between `search` and `startsWith` is one flag. A node can exist only because a longer word passes through it, so the node alone does not mean "a word ends here". That is what `ending` is for.

## Node design
- `TrieNode[] children = new TrieNode[26]`. Slot = `ch - 'a'`. A slot holds the child node, or `null` if no word continues with that letter. It does not hold 1 or 0.
- `boolean ending`. Only the last node of an inserted word is set to true.
- `Trie` only holds `root`. The constructor creates `root = new TrieNode();`.

## Plan in plain words
- **insert:** start at root. For each letter, if the slot is `null`, create a node there. Move down. After the last letter, mark that node `ending = true`.
- **walk helper:** start at root. For each letter, if the slot is `null`, return `null`. Otherwise move down. Return the node you stop on.
- **search:** `walk(word)` is non-null AND its `ending` is true.
- **startsWith:** `walk(prefix)` is non-null.

## Hand trace
1. `insert("apple")` creates a, p, p, l, e. Only the `e` node gets `ending = true`.
2. `search("app")`: walk reaches the second `p`, which is non-null, but `ending` is false, so **false**.
3. `startsWith("app")`: walk is non-null, so **true**.
4. `insert("app")`: all three nodes already exist, so nothing is created. The second `p` gets `ending = true`.
5. `search("app")`: **true**.

## Complexity
- **Time:** `insert`, `search` and `startsWith` are all **O(L)**, where L is the length of the word or prefix. The loop runs once per letter and each step is a constant array lookup. The number of words already stored does not matter.
- **Space:** inserting N words of average length L creates at most **N * L** nodes, when no words share a prefix. Each node holds 26 references. Treating 26 as a constant, that is **O(N * L)**, or O(26 * N * L) if you keep the alphabet size.

Not derived by me yet. Next time, write the reasoning above from memory before reading it.

## Final code (verified)
Compiled and checked against a HashSet reference: 2,000 random tries, 20 queries each, 0 mismatches.

```java
class TrieNode {
    TrieNode[] children = new TrieNode[26];
    boolean ending = false;
}

class Trie {
    TrieNode root;

    public Trie() {
        this.root = new TrieNode();
    }

    public void insert(String word) {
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
        TrieNode curr = walk(word);
        return curr != null && curr.ending;
    }

    public boolean startsWith(String prefix) {
        return walk(prefix) != null;
    }

    private TrieNode walk(String word) {
        TrieNode curr = root;
        for (char ch : word.toCharArray()) {
            int slot = ch - 'a';
            if (curr.children[slot] == null) return null;
            curr = curr.children[slot];
        }
        return curr;
    }
}
```

## Mistakes to avoid
| Mistake | Fix |
|---|---|
| Said the slot holds 1 or 0 | The slot holds a child node or `null` |
| `Class TrieNode`, `new TrieNode[]` | Lowercase `class`, and a size: `new TrieNode[26]` |
| Put node fields and a second constructor inside `Trie()` | Fields belong to `TrieNode`. `Trie` holds only `root` |
| `Trie root = new Trie();` inside `insert` | Do not create a new trie per call. Use the field `root` |
| `Trie curr` | `curr` walks nodes, so it is `TrieNode` |
| `for (char ch : word)` | Use `word.toCharArray()` |
| `children[slot] = slot` | `children[slot] = new TrieNode()` |
| `curr.boolean = true`, `childer` typo | `curr.ending = true`, `children` |
| Called `helper(...)` but the method was `walk` | Use the same method name everywhere |
| `startsWith` used `word` | The parameter is `prefix` |
| Must not call `.ending` on a `null` node | Check `curr != null` first |

## Related problems to try next
- LC 211 Design Add and Search Words Data Structure (trie with `.` wildcard, uses DFS)
- LC 212 Word Search II (trie plus backtracking on a grid)
- LC 648 Replace Words
- LC 1268 Search Suggestions System
