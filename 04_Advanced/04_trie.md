# 🌳 ট্রাই (Trie / Prefix Tree)

## 🤔 এটা কি?
Trie হলো একটি tree-based data structure যা strings efficiently store এবং search করতে ব্যবহৃত হয়। প্রতিটি node একটি character represent করে।

## 🎯 Use Cases
- Autocomplete
- Spell checker
- IP routing
- Word games (Wordle, Scrabble)

---

## ✅ Operations

| Operation | Time |
|-----------|------|
| Insert | O(m) |
| Search | O(m) |
| StartsWith | O(m) |

*m = word length*

---

## 💻 Trie Implementation

```cpp
// #include <unordered_map>
// #include <string>

struct TrieNode {
    std::unordered_map<char, TrieNode*> children;
    bool is_end;
    
    TrieNode() : is_end(false) {}
};

class Trie {
private:
    TrieNode* root;
    
    TrieNode* _find_node(const std::string& prefix) {
        TrieNode* node = root;
        for (char c : prefix) {
            if (node->children.find(c) == node->children.end()) {
                return nullptr;
            }
            node = node->children[c];
        }
        return node;
    }
    
public:
    Trie() {
        root = new TrieNode();
    }
    
    // Insert a word - O(m)
    void insert(const std::string& word) {
        TrieNode* node = root;
        for (char c : word) {
            if (node->children.find(c) == node->children.end()) {
                node->children[c] = new TrieNode();
            }
            node = node->children[c];
        }
        node->is_end = true;
    }
    
    // Search exact word - O(m)
    bool search(const std::string& word) {
        TrieNode* node = _find_node(word);
        return node != nullptr && node->is_end;
    }
    
    // Check if prefix exists - O(m)
    bool starts_with(const std::string& prefix) {
        return _find_node(prefix) != nullptr;
    }
};

// ব্যবহার
Trie trie;
trie.insert("apple");
trie.insert("app");
trie.insert("application");

// trie.search("apple")      // true
// trie.search("app")        // true
// trie.search("appl")       // false
// trie.starts_with("app")   // true
```

<details>
<summary>🐍 Python</summary>

```python
# ট্রাই নোড ক্লাস - প্রতিটি নোডে children ডিকশনারি এবং শব্দ শেষ হওয়ার ফ্ল্যাগ থাকে
class TrieNode:
    def __init__(self):
        self.children = {}  # চাইল্ড নোডগুলো স্টোর করার জন্য ডিকশনারি
        self.is_end = False  # শব্দ শেষ হলে True

# ট্রাই ডাটা স্ট্রাকচার - স্ট্রিং স্টোর এবং সার্চ করার জন্য
class Trie:
    def __init__(self):
        self.root = TrieNode()  # রুট নোড তৈরি
    
    def _find_node(self, prefix: str) -> TrieNode:
        # প্রিফিক্স অনুযায়ী নোড খুঁজে বের করা
        node = self.root
        for c in prefix:
            if c not in node.children:
                return None
            node = node.children[c]
        return node
    
    def insert(self, word: str) -> None:
        # শব্দ ইনসার্ট করা - O(m) সময়
        node = self.root
        for c in word:
            if c not in node.children:
                node.children[c] = TrieNode()
            node = node.children[c]
        node.is_end = True
    
    def search(self, word: str) -> bool:
        # সম্পূর্ণ শব্দ সার্চ - O(m) সময়
        node = self._find_node(word)
        return node is not None and node.is_end
    
    def starts_with(self, prefix: str) -> bool:
        # প্রিফিক্স আছে কিনা চেক - O(m) সময়
        return self._find_node(prefix) is not None

# ব্যবহার
trie = Trie()
trie.insert("apple")
trie.insert("app")
trie.insert("application")

# trie.search("apple")      # True
# trie.search("app")        # True
# trie.search("appl")       # False
# trie.starts_with("app")   # True
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::HashMap;

// ট্রাই নোড স্ট্রাকচার - প্রতিটি ক্যারেক্টারের জন্য একটি নোড
struct TrieNode {
    children: HashMap<char, Box<TrieNode>>,  // চাইল্ড নোডগুলো
    is_end: bool,  // শব্দ শেষ হওয়ার মার্কার
}

impl TrieNode {
    fn new() -> Self {
        TrieNode {
            children: HashMap::new(),
            is_end: false,
        }
    }
}

// ট্রাই ডাটা স্ট্রাকচার ইমপ্লিমেন্টেশন
struct Trie {
    root: TrieNode,
}

impl Trie {
    fn new() -> Self {
        Trie { root: TrieNode::new() }
    }
    
    // প্রিফিক্স অনুযায়ী নোড খোঁজা
    fn find_node(&self, prefix: &str) -> Option<&TrieNode> {
        let mut node = &self.root;
        for c in prefix.chars() {
            match node.children.get(&c) {
                Some(child) => node = child,
                None => return None,
            }
        }
        Some(node)
    }
    
    // শব্দ ইনসার্ট করা - O(m) সময় জটিলতা
    fn insert(&mut self, word: &str) {
        let mut node = &mut self.root;
        for c in word.chars() {
            node = node.children.entry(c).or_insert_with(|| Box::new(TrieNode::new()));
        }
        node.is_end = true;
    }
    
    // সম্পূর্ণ শব্দ আছে কিনা সার্চ - O(m) সময়
    fn search(&self, word: &str) -> bool {
        self.find_node(word).map_or(false, |node| node.is_end)
    }
    
    // প্রিফিক্স দিয়ে শুরু হওয়া শব্দ আছে কিনা - O(m) সময়
    fn starts_with(&self, prefix: &str) -> bool {
        self.find_node(prefix).is_some()
    }
}

// ব্যবহারের উদাহরণ
fn main() {
    let mut trie = Trie::new();
    trie.insert("apple");
    trie.insert("app");
    trie.insert("application");
    
    // trie.search("apple")      // true
    // trie.search("app")        // true
    // trie.search("appl")       // false
    // trie.starts_with("app")   // true
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
package main

// ট্রাই নোড স্ট্রাকচার - প্রতিটি ক্যারেক্টারের জন্য একটি নোড
type TrieNode struct {
    children map[rune]*TrieNode  // চাইল্ড নোডগুলোর ম্যাপ
    isEnd    bool                 // শব্দ শেষ হওয়ার ইন্ডিকেটর
}

// নতুন ট্রাই নোড তৈরি
func NewTrieNode() *TrieNode {
    return &TrieNode{
        children: make(map[rune]*TrieNode),
        isEnd:    false,
    }
}

// ট্রাই ডাটা স্ট্রাকচার
type Trie struct {
    root *TrieNode
}

// নতুন ট্রাই তৈরি
func NewTrie() *Trie {
    return &Trie{root: NewTrieNode()}
}

// প্রিফিক্স অনুযায়ী নোড খোঁজা - হেল্পার ফাংশন
func (t *Trie) findNode(prefix string) *TrieNode {
    node := t.root
    for _, c := range prefix {
        if child, exists := node.children[c]; exists {
            node = child
        } else {
            return nil
        }
    }
    return node
}

// শব্দ ইনসার্ট করা - O(m) সময় জটিলতা
func (t *Trie) Insert(word string) {
    node := t.root
    for _, c := range word {
        if _, exists := node.children[c]; !exists {
            node.children[c] = NewTrieNode()
        }
        node = node.children[c]
    }
    node.isEnd = true
}

// সম্পূর্ণ শব্দ সার্চ করা - O(m) সময়
func (t *Trie) Search(word string) bool {
    node := t.findNode(word)
    return node != nil && node.isEnd
}

// প্রিফিক্স আছে কিনা চেক করা - O(m) সময়
func (t *Trie) StartsWith(prefix string) bool {
    return t.findNode(prefix) != nil
}

// ব্যবহারের উদাহরণ
func main() {
    trie := NewTrie()
    trie.Insert("apple")
    trie.Insert("app")
    trie.Insert("application")
    
    // trie.Search("apple")      // true
    // trie.Search("app")        // true
    // trie.Search("appl")       // false
    // trie.StartsWith("app")    // true
}
```

</details>

---

## 🔥 Trie Applications

### Word Search II
```cpp
// #include <vector>
// #include <string>
// #include <unordered_set>

void dfs_search(std::vector<std::vector<char>>& board,
                int r, int c,
                TrieNode* node,
                std::string path,
                std::unordered_set<std::string>& result) {
    int rows = board.size(), cols = board[0].size();
    
    if (node->is_end) {
        result.insert(path);
    }
    
    if (r < 0 || r >= rows || c < 0 || c >= cols) return;
    
    char ch = board[r][c];
    if (node->children.find(ch) == node->children.end()) return;
    
    board[r][c] = '#';  // Mark visited
    
    int dirs[][2] = {{0, 1}, {0, -1}, {1, 0}, {-1, 0}};
    for (auto& dir : dirs) {
        dfs_search(board, r + dir[0], c + dir[1], 
                  node->children[ch], path + ch, result);
    }
    
    board[r][c] = ch;  // Restore
}

std::vector<std::string> find_words(std::vector<std::vector<char>>& board,
                                     std::vector<std::string>& words) {
    // Find all words from list in board
    Trie trie;
    for (const std::string& word : words) {
        trie.insert(word);
    }
    
    int rows = board.size(), cols = board[0].size();
    std::unordered_set<std::string> result;
    
    for (int r = 0; r < rows; r++) {
        for (int c = 0; c < cols; c++) {
            dfs_search(board, r, c, trie.root, "", result);
        }
    }
    
    return std::vector<std::string>(result.begin(), result.end());
}
```

<details>
<summary>🐍 Python</summary>

```python
from typing import List, Set

# বোর্ডে DFS সার্চ - ট্রাই ব্যবহার করে শব্দ খোঁজা
def dfs_search(board: List[List[str]], r: int, c: int, 
               node: 'TrieNode', path: str, result: Set[str]) -> None:
    rows, cols = len(board), len(board[0])
    
    # শব্দ শেষ হলে রেজাল্টে যোগ করি
    if node.is_end:
        result.add(path)
    
    # বাউন্ডারি চেক
    if r < 0 or r >= rows or c < 0 or c >= cols:
        return
    
    ch = board[r][c]
    # ক্যারেক্টার ট্রাই-তে না থাকলে রিটার্ন
    if ch not in node.children:
        return
    
    board[r][c] = '#'  # ভিজিটেড মার্ক করি
    
    # চার দিকে DFS চালাই
    directions = [(0, 1), (0, -1), (1, 0), (-1, 0)]
    for dr, dc in directions:
        dfs_search(board, r + dr, c + dc, 
                   node.children[ch], path + ch, result)
    
    board[r][c] = ch  # আসল মান ফিরিয়ে দিই

# বোর্ডে সকল শব্দ খুঁজে বের করা
def find_words(board: List[List[str]], words: List[str]) -> List[str]:
    # সব শব্দ ট্রাই-তে ইনসার্ট করি
    trie = Trie()
    for word in words:
        trie.insert(word)
    
    rows, cols = len(board), len(board[0])
    result = set()
    
    # প্রতিটি সেল থেকে সার্চ শুরু করি
    for r in range(rows):
        for c in range(cols):
            dfs_search(board, r, c, trie.root, "", result)
    
    return list(result)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::HashSet;

// DFS দিয়ে বোর্ডে শব্দ খোঁজা - ট্রাই ব্যবহার করে
fn dfs_search(
    board: &mut Vec<Vec<char>>,
    r: i32, c: i32,
    node: &TrieNode,
    path: String,
    result: &mut HashSet<String>
) {
    let rows = board.len() as i32;
    let cols = board[0].len() as i32;
    
    // শব্দ সম্পূর্ণ হলে রেজাল্টে যোগ করি
    if node.is_end {
        result.insert(path.clone());
    }
    
    // সীমানার বাইরে গেলে ফিরে যাই
    if r < 0 || r >= rows || c < 0 || c >= cols {
        return;
    }
    
    let ch = board[r as usize][c as usize];
    // ক্যারেক্টার ট্রাই-তে না থাকলে ফিরে যাই
    if !node.children.contains_key(&ch) {
        return;
    }
    
    board[r as usize][c as usize] = '#';  // ভিজিটেড চিহ্নিত
    
    // চার দিকে DFS চালাই
    let directions = [(0, 1), (0, -1), (1, 0), (-1, 0)];
    for (dr, dc) in directions {
        if let Some(child) = node.children.get(&ch) {
            dfs_search(board, r + dr, c + dc, child, 
                      format!("{}{}", path, ch), result);
        }
    }
    
    board[r as usize][c as usize] = ch;  // মান পুনরুদ্ধার
}

// বোর্ডে দেওয়া শব্দ তালিকা থেকে সব শব্দ খুঁজে বের করা
fn find_words(board: &mut Vec<Vec<char>>, words: Vec<String>) -> Vec<String> {
    // সব শব্দ ট্রাই-তে ইনসার্ট করি
    let mut trie = Trie::new();
    for word in &words {
        trie.insert(word);
    }
    
    let rows = board.len();
    let cols = board[0].len();
    let mut result = HashSet::new();
    
    // প্রতিটি ঘর থেকে সার্চ শুরু
    for r in 0..rows {
        for c in 0..cols {
            dfs_search(board, r as i32, c as i32, &trie.root, String::new(), &mut result);
        }
    }
    
    result.into_iter().collect()
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
package main

// DFS দিয়ে বোর্ডে শব্দ খোঁজা - ট্রাই ব্যবহার করে
func dfsSearch(board [][]byte, r, c int, node *TrieNode, path string, result map[string]bool) {
    rows, cols := len(board), len(board[0])
    
    // শব্দ সম্পূর্ণ হলে রেজাল্টে যোগ করি
    if node.isEnd {
        result[path] = true
    }
    
    // সীমানার বাইরে গেলে ফিরে যাই
    if r < 0 || r >= rows || c < 0 || c >= cols {
        return
    }
    
    ch := rune(board[r][c])
    // ক্যারেক্টার ট্রাই-তে না থাকলে ফিরে যাই
    child, exists := node.children[ch]
    if !exists {
        return
    }
    
    board[r][c] = '#'  // ভিজিটেড চিহ্নিত
    
    // চার দিকে DFS চালাই
    directions := [][2]int{{0, 1}, {0, -1}, {1, 0}, {-1, 0}}
    for _, dir := range directions {
        dfsSearch(board, r+dir[0], c+dir[1], child, path+string(ch), result)
    }
    
    board[r][c] = byte(ch)  // মান পুনরুদ্ধার
}

// বোর্ডে দেওয়া শব্দ তালিকা থেকে সব শব্দ খুঁজে বের করা
func findWords(board [][]byte, words []string) []string {
    // সব শব্দ ট্রাই-তে ইনসার্ট করি
    trie := NewTrie()
    for _, word := range words {
        trie.Insert(word)
    }
    
    rows, cols := len(board), len(board[0])
    result := make(map[string]bool)
    
    // প্রতিটি ঘর থেকে সার্চ শুরু
    for r := 0; r < rows; r++ {
        for c := 0; c < cols; c++ {
            dfsSearch(board, r, c, trie.root, "", result)
        }
    }
    
    // ম্যাপ থেকে স্লাইসে কনভার্ট
    var words_result []string
    for word := range result {
        words_result = append(words_result, word)
    }
    return words_result
}
```

</details>

### Autocomplete
```cpp
void dfs_autocomplete(TrieNode* node, std::string current,
                      std::vector<std::string>& results) {
    if (node->is_end) {
        results.push_back(current);
    }
    
    for (const auto& [ch, child] : node->children) {
        dfs_autocomplete(child, current + ch, results);
    }
}

std::vector<std::string> autocomplete(Trie& trie, const std::string& prefix) {
    // Get all words with given prefix
    TrieNode* node = trie._find_node(prefix);  // Need to make _find_node public
    if (!node) return {};
    
    std::vector<std::string> results;
    dfs_autocomplete(node, prefix, results);
    return results;
}
```

<details>
<summary>🐍 Python</summary>

```python
from typing import List

# DFS দিয়ে সব সম্পূর্ণ শব্দ সংগ্রহ করা
def dfs_autocomplete(node: 'TrieNode', current: str, results: List[str]) -> None:
    # শব্দ শেষ হলে রেজাল্টে যোগ করি
    if node.is_end:
        results.append(current)
    
    # সব চাইল্ড নোডে রিকার্সিভলি যাই
    for ch, child in node.children.items():
        dfs_autocomplete(child, current + ch, results)

# অটোকমপ্লিট - প্রিফিক্স দিয়ে সব শব্দ খুঁজে বের করা
def autocomplete(trie: 'Trie', prefix: str) -> List[str]:
    # প্রিফিক্স নোড খুঁজি
    node = trie._find_node(prefix)
    if node is None:
        return []
    
    results = []
    # প্রিফিক্স থেকে শুরু করে সব শব্দ খুঁজি
    dfs_autocomplete(node, prefix, results)
    return results

# ব্যবহার উদাহরণ
# trie = Trie()
# trie.insert("apple")
# trie.insert("app")
# trie.insert("application")
# autocomplete(trie, "app")  # ["app", "apple", "application"]
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// DFS দিয়ে অটোকমপ্লিট - সব সম্ভাব্য শব্দ সংগ্রহ
fn dfs_autocomplete(node: &TrieNode, current: String, results: &mut Vec<String>) {
    // শব্দ সম্পূর্ণ হলে রেজাল্টে যোগ
    if node.is_end {
        results.push(current.clone());
    }
    
    // সব চাইল্ড নোডে রিকার্সিভলি যাওয়া
    for (ch, child) in &node.children {
        dfs_autocomplete(child, format!("{}{}", current, ch), results);
    }
}

// অটোকমপ্লিট ফাংশন - প্রিফিক্স দিয়ে শুরু হওয়া সব শব্দ
fn autocomplete(trie: &Trie, prefix: &str) -> Vec<String> {
    // প্রিফিক্স নোড খোঁজা
    match trie.find_node(prefix) {
        Some(node) => {
            let mut results = Vec::new();
            // প্রিফিক্স থেকে শুরু করে সব শব্দ খুঁজে বের করা
            dfs_autocomplete(node, prefix.to_string(), &mut results);
            results
        }
        None => Vec::new(),
    }
}

// ব্যবহার উদাহরণ
// let mut trie = Trie::new();
// trie.insert("apple");
// trie.insert("app");
// trie.insert("application");
// autocomplete(&trie, "app")  // ["app", "apple", "application"]
```

</details>

<details>
<summary>🐹 Go</summary>

```go
package main

// DFS দিয়ে অটোকমপ্লিট - সব সম্ভাব্য শব্দ সংগ্রহ করা
func dfsAutocomplete(node *TrieNode, current string, results *[]string) {
    // শব্দ সম্পূর্ণ হলে রেজাল্টে যোগ
    if node.isEnd {
        *results = append(*results, current)
    }
    
    // সব চাইল্ড নোডে রিকার্সিভলি যাওয়া
    for ch, child := range node.children {
        dfsAutocomplete(child, current+string(ch), results)
    }
}

// অটোকমপ্লিট - প্রিফিক্স দিয়ে শুরু হওয়া সব শব্দ খুঁজে বের করা
func autocomplete(trie *Trie, prefix string) []string {
    // প্রিফিক্স নোড খোঁজা
    node := trie.findNode(prefix)
    if node == nil {
        return []string{}
    }
    
    var results []string
    // প্রিফিক্স থেকে শুরু করে সব শব্দ সংগ্রহ
    dfsAutocomplete(node, prefix, &results)
    return results
}

// ব্যবহার উদাহরণ
// trie := NewTrie()
// trie.Insert("apple")
// trie.Insert("app")
// trie.Insert("application")
// autocomplete(trie, "app")  // ["app", "apple", "application"]
```

</details>

---

## 📝 প্র্যাকটিস প্রবলেম

| # | প্রবলেম | ডিফিকাল্টি |
|---|---------|-----------|
| 1 | [Implement Trie](https://leetcode.com/problems/implement-trie-prefix-tree/) | Medium |
| 2 | [Design Add and Search Words](https://leetcode.com/problems/design-add-and-search-words-data-structure/) | Medium |
| 3 | [Word Search II](https://leetcode.com/problems/word-search-ii/) | Hard |
