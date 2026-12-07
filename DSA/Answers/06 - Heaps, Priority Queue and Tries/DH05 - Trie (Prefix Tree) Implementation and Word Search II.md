# DH05. Trie (Prefix Tree) Implementation and Word Search II

**Interview Answer (Simple):**
A **Trie (Prefix Tree)** stores strings character-by-character in a tree where each node has `children` (a `Map` or 26-slot object) and `isEnd = boolean`. It supports `insert(word)`, `search(word)`, and `startsWith(prefix)` in **$O(L)$** time ($L$ = word length), independent of how many millions of words are stored!
In **Word Search II**, instead of running DFS on the grid once per word, insert all dictionary words into a **Trie** first, then run **one** grid DFS—pruning immediately whenever the current path is not a valid Trie prefix.

**Key Points:**
- **Why Trie over HashSet?** HashSet can't do fast `startsWith(prefix)` or autocomplete; Trie shares common prefixes.
- **Word Search II Optimization:** Remove matched words/empty leaf branches from the Trie during DFS to avoid duplicate work.

**Example:**
```js
class Trie {
  constructor() { this.root = {}; }
  insert(word) {
    let node = this.root;
    for (const c of word) node = (node[c] ??= {});
    node.isEnd = true;
  }
  startsWith(prefix) {
    let node = this.root;
    for (const c of prefix) {
      if (!node[c]) return false;
      node = node[c];
    }
    return true;
  }
}
```

**Hindi Summary:**
Trie character-by-character tree hota hai jo `insert`, `search` aur `startsWith` $O(L)$ mein karta hai (Autocomplete aur Word Search II mein use hota hai).
