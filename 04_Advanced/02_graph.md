# 🕸️ গ্রাফ (Graph)

## 🤔 এটা কি?
গ্রাফ হলো Vertex (Node) এবং Edge এর সমষ্টি। নেটওয়ার্ক, ম্যাপ, সোশ্যাল মিডিয়া representation এ ব্যবহৃত।

## প্রকারভেদ
- **Directed vs Undirected**
- **Weighted vs Unweighted**
- **Cyclic vs Acyclic**

---

## 📊 Graph Representation

### ১. Adjacency List (বেশি ব্যবহৃত)
```cpp
// #include <unordered_map>
// #include <vector>
// #include <string>

std::unordered_map<std::string, std::vector<std::string>> graph = {
    {"A", {"B", "C"}},
    {"B", {"A", "D", "E"}},
    {"C", {"A", "F"}},
    {"D", {"B"}},
    {"E", {"B", "F"}},
    {"F", {"C", "E"}}
};
```

<details>
<summary>🐍 Python</summary>

```python
# অ্যাডজেসেন্সি লিস্ট - প্রতিটি নোডের জন্য তার প্রতিবেশীদের তালিকা
# স্পেস: O(V + E), এজ খোঁজা: O(degree)
graph = {
    'A': ['B', 'C'],
    'B': ['A', 'D', 'E'],
    'C': ['A', 'F'],
    'D': ['B'],
    'E': ['B', 'F'],
    'F': ['C', 'E']
}
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::HashMap;

// অ্যাডজেসেন্সি লিস্ট - HashMap ব্যবহার করে গ্রাফ representation
// মেমোরি দক্ষ, sparse গ্রাফের জন্য উপযুক্ত
fn create_graph() -> HashMap<String, Vec<String>> {
    let mut graph = HashMap::new();
    graph.insert("A".to_string(), vec!["B".to_string(), "C".to_string()]);
    graph.insert("B".to_string(), vec!["A".to_string(), "D".to_string(), "E".to_string()]);
    graph.insert("C".to_string(), vec!["A".to_string(), "F".to_string()]);
    graph.insert("D".to_string(), vec!["B".to_string()]);
    graph.insert("E".to_string(), vec!["B".to_string(), "F".to_string()]);
    graph.insert("F".to_string(), vec!["C".to_string(), "E".to_string()]);
    graph
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// অ্যাডজেসেন্সি লিস্ট - map ব্যবহার করে প্রতিবেশী সংরক্ষণ
// Go তে map[string][]string দিয়ে সহজে গ্রাফ তৈরি করা যায়
func createGraph() map[string][]string {
    graph := map[string][]string{
        "A": {"B", "C"},
        "B": {"A", "D", "E"},
        "C": {"A", "F"},
        "D": {"B"},
        "E": {"B", "F"},
        "F": {"C", "E"},
    }
    return graph
}
```

</details>

### ২. Adjacency Matrix
```cpp
// অ্যাডজেসেন্সি ম্যাট্রিক্স - ২D অ্যারে দিয়ে এজ প্রকাশ
// ১ = এজ আছে, ০ = এজ নেই
//     A  B  C  D
// A [[0, 1, 1, 0],
// B  [1, 0, 0, 1],
// C  [1, 0, 0, 1],
// D  [0, 1, 1, 0]]

int adj_matrix[4][4] = {
    {0, 1, 1, 0},
    {1, 0, 0, 1},
    {1, 0, 0, 1},
    {0, 1, 1, 0}
};
```

<details>
<summary>🐍 Python</summary>

```python
# অ্যাডজেসেন্সি ম্যাট্রিক্স - ২D অ্যারে দিয়ে এজ প্রকাশ
# O(1) এ এজ চেক করা যায়, কিন্তু O(V²) স্পেস লাগে
# dense গ্রাফের জন্য ভালো
#     A  B  C  D
# A [[0, 1, 1, 0],
# B  [1, 0, 0, 1],
# C  [1, 0, 0, 1],
# D  [0, 1, 1, 0]]

adj_matrix = [
    [0, 1, 1, 0],
    [1, 0, 0, 1],
    [1, 0, 0, 1],
    [0, 1, 1, 0]
]
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// অ্যাডজেসেন্সি ম্যাট্রিক্স - ২D ভেক্টর দিয়ে এজ সংরক্ষণ
// সারি i এবং কলাম j তে ১ মানে i থেকে j তে এজ আছে
// এজ চেক O(1), কিন্তু মেমোরি O(V²)
fn create_adj_matrix() -> Vec<Vec<i32>> {
    vec![
        vec![0, 1, 1, 0],
        vec![1, 0, 0, 1],
        vec![1, 0, 0, 1],
        vec![0, 1, 1, 0],
    ]
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// অ্যাডজেসেন্সি ম্যাট্রিক্স - ২D স্লাইস দিয়ে গ্রাফ representation
// O(1) এ এজ চেক করা যায়, কিন্তু O(V²) স্পেস লাগে
// dense গ্রাফ বা ছোট গ্রাফের জন্য উপযুক্ত
func createAdjMatrix() [][]int {
    return [][]int{
        {0, 1, 1, 0},
        {1, 0, 0, 1},
        {1, 0, 0, 1},
        {0, 1, 1, 0},
    }
}
```

</details>

---

## 🔄 Graph Traversals

### BFS (Breadth-First Search)
```cpp
// #include <queue>
// #include <unordered_set>
// #include <vector>
// #include <string>

std::vector<std::string> bfs(std::unordered_map<std::string, std::vector<std::string>>& graph, 
                              std::string start) {
    /*
    Level by level visit করে
    Use: Shortest path (unweighted)
    Time: O(V + E)
    */
    std::unordered_set<std::string> visited;
    std::queue<std::string> q;
    std::vector<std::string> result;
    
    visited.insert(start);
    q.push(start);
    
    while (!q.empty()) {
        std::string node = q.front();
        q.pop();
        result.push_back(node);
        
        for (const std::string& neighbor : graph[node]) {
            if (visited.find(neighbor) == visited.end()) {
                visited.insert(neighbor);
                q.push(neighbor);
            }
        }
    }
    
    return result;
}
// bfs(graph, "A")  // ["A", "B", "C", "D", "E", "F"]
```

<details>
<summary>🐍 Python</summary>

```python
from collections import deque
from typing import Dict, List, Set

# BFS - প্রস্থ-প্রথম অনুসন্ধান, লেভেল বাই লেভেল ভিজিট করে
# unweighted গ্রাফে shortest path খুঁজতে ব্যবহৃত
def bfs(graph: Dict[str, List[str]], start: str) -> List[str]:
    """
    Time: O(V + E) - প্রতিটি vertex এবং edge একবার ভিজিট হয়
    Space: O(V) - visited সেট এবং queue এর জন্য
    """
    visited: Set[str] = set()
    queue = deque([start])  # deque ব্যবহারে O(1) popleft
    result: List[str] = []
    
    visited.add(start)
    
    while queue:
        node = queue.popleft()  # FIFO - প্রথমে ঢুকেছে, প্রথমে বের হবে
        result.append(node)
        
        # সব প্রতিবেশী চেক করা
        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
    
    return result

# bfs(graph, "A")  # ["A", "B", "C", "D", "E", "F"]
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::{HashMap, HashSet, VecDeque};

// BFS - কিউ ব্যবহার করে লেভেল বাই লেভেল ট্রাভার্স
// Unweighted গ্রাফে shortest path খুঁজতে সবচেয়ে ভালো
// Time: O(V + E), Space: O(V)
fn bfs(graph: &HashMap<String, Vec<String>>, start: &str) -> Vec<String> {
    let mut visited = HashSet::new();
    let mut queue = VecDeque::new();  // ডাবল-এন্ডেড কিউ
    let mut result = Vec::new();
    
    visited.insert(start.to_string());
    queue.push_back(start.to_string());
    
    while let Some(node) = queue.pop_front() {
        result.push(node.clone());
        
        // নোডের সব প্রতিবেশী প্রসেস করা
        if let Some(neighbors) = graph.get(&node) {
            for neighbor in neighbors {
                if !visited.contains(neighbor) {
                    visited.insert(neighbor.clone());
                    queue.push_back(neighbor.clone());
                }
            }
        }
    }
    
    result
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// BFS - প্রস্থ-প্রথম অনুসন্ধান, লেভেল বাই লেভেল ভিজিট করে
// Time: O(V + E), unweighted গ্রাফে shortest path দেয়
// slice কে queue হিসেবে ব্যবহার করা হচ্ছে
func bfs(graph map[string][]string, start string) []string {
    visited := make(map[string]bool)
    queue := []string{start}  // slice দিয়ে queue
    result := []string{}
    
    visited[start] = true
    
    for len(queue) > 0 {
        // queue থেকে প্রথম element নেওয়া (dequeue)
        node := queue[0]
        queue = queue[1:]
        result = append(result, node)
        
        // সব প্রতিবেশী প্রসেস করা
        for _, neighbor := range graph[node] {
            if !visited[neighbor] {
                visited[neighbor] = true
                queue = append(queue, neighbor)
            }
        }
    }
    
    return result
}

// bfs(graph, "A")  // ["A", "B", "C", "D", "E", "F"]
```

</details>

### DFS (Depth-First Search)
```cpp
// #include <unordered_set>
// #include <vector>
// #include <stack>

void dfs_helper(std::unordered_map<std::string, std::vector<std::string>>& graph,
                std::string node,
                std::unordered_set<std::string>& visited,
                std::vector<std::string>& result) {
    visited.insert(node);
    result.push_back(node);
    
    for (const std::string& neighbor : graph[node]) {
        if (visited.find(neighbor) == visited.end()) {
            dfs_helper(graph, neighbor, visited, result);
        }
    }
}

std::vector<std::string> dfs(std::unordered_map<std::string, std::vector<std::string>>& graph,
                              std::string start) {
    /*
    যত গভীরে যাওয়া যায়
    Use: Cycle detection, Path finding
    Time: O(V + E)
    */
    std::unordered_set<std::string> visited;
    std::vector<std::string> result;
    dfs_helper(graph, start, visited, result);
    return result;
}

// Iterative DFS
std::vector<std::string> dfs_iterative(std::unordered_map<std::string, std::vector<std::string>>& graph,
                                         std::string start) {
    std::unordered_set<std::string> visited;
    std::stack<std::string> stack;
    std::vector<std::string> result;
    
    stack.push(start);
    
    while (!stack.empty()) {
        std::string node = stack.top();
        stack.pop();
        
        if (visited.find(node) == visited.end()) {
            visited.insert(node);
            result.push_back(node);
            
            for (auto it = graph[node].rbegin(); it != graph[node].rend(); ++it) {
                stack.push(*it);
            }
        }
    }
    
    return result;
}
```

<details>
<summary>🐍 Python</summary>

```python
from typing import Dict, List, Set

# DFS রিকার্সিভ - যত গভীরে যাওয়া যায়, তারপর ব্যাকট্র্যাক করে
# Cycle detection, Path finding, Topological sort এ ব্যবহৃত
def dfs(graph: Dict[str, List[str]], start: str) -> List[str]:
    """
    Time: O(V + E) - প্রতিটি vertex এবং edge একবার ভিজিট হয়
    Space: O(V) - visited সেট এবং recursion stack
    """
    visited: Set[str] = set()
    result: List[str] = []
    
    def dfs_helper(node: str):
        visited.add(node)
        result.append(node)
        
        # প্রতিটি প্রতিবেশীতে গভীরে যাওয়া
        for neighbor in graph[node]:
            if neighbor not in visited:
                dfs_helper(neighbor)
    
    dfs_helper(start)
    return result

# DFS ইটারেটিভ - স্ট্যাক ব্যবহার করে রিকার্শন এড়ানো
# বড় গ্রাফে stack overflow এড়াতে ব্যবহৃত
def dfs_iterative(graph: Dict[str, List[str]], start: str) -> List[str]:
    visited: Set[str] = set()
    stack = [start]  # LIFO - শেষে ঢুকেছে, প্রথমে বের হবে
    result: List[str] = []
    
    while stack:
        node = stack.pop()
        
        if node not in visited:
            visited.add(node)
            result.append(node)
            
            # রিভার্স অর্ডারে পুশ করা যাতে সঠিক ক্রমে পপ হয়
            for neighbor in reversed(graph[node]):
                stack.append(neighbor)
    
    return result
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::{HashMap, HashSet};

// DFS রিকার্সিভ - গভীরতা-প্রথম অনুসন্ধান
// একটি পথ ধরে যতদূর যাওয়া যায় যায়, তারপর ব্যাকট্র্যাক
// Time: O(V + E), Space: O(V)
fn dfs(graph: &HashMap<String, Vec<String>>, start: &str) -> Vec<String> {
    let mut visited = HashSet::new();
    let mut result = Vec::new();
    
    // হেল্পার ফাংশন - রিকার্সিভ DFS
    fn dfs_helper(
        graph: &HashMap<String, Vec<String>>,
        node: &str,
        visited: &mut HashSet<String>,
        result: &mut Vec<String>,
    ) {
        visited.insert(node.to_string());
        result.push(node.to_string());
        
        if let Some(neighbors) = graph.get(node) {
            for neighbor in neighbors {
                if !visited.contains(neighbor) {
                    dfs_helper(graph, neighbor, visited, result);
                }
            }
        }
    }
    
    dfs_helper(graph, start, &mut visited, &mut result);
    result
}

// DFS ইটারেটিভ - স্ট্যাক ব্যবহার করে রিকার্শন এড়ানো
// গভীর গ্রাফে stack overflow প্রতিরোধ করে
fn dfs_iterative(graph: &HashMap<String, Vec<String>>, start: &str) -> Vec<String> {
    let mut visited = HashSet::new();
    let mut stack = vec![start.to_string()];
    let mut result = Vec::new();
    
    while let Some(node) = stack.pop() {
        if !visited.contains(&node) {
            visited.insert(node.clone());
            result.push(node.clone());
            
            // রিভার্স অর্ডারে পুশ করা
            if let Some(neighbors) = graph.get(&node) {
                for neighbor in neighbors.iter().rev() {
                    stack.push(neighbor.clone());
                }
            }
        }
    }
    
    result
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// DFS রিকার্সিভ - গভীরতা-প্রথম অনুসন্ধান
// Time: O(V + E), cycle detection এবং path finding এ ব্যবহৃত
func dfs(graph map[string][]string, start string) []string {
    visited := make(map[string]bool)
    result := []string{}
    
    // ক্লোজার ফাংশন - রিকার্সিভ হেল্পার
    var dfsHelper func(node string)
    dfsHelper = func(node string) {
        visited[node] = true
        result = append(result, node)
        
        // প্রতিটি প্রতিবেশীতে গভীরে যাওয়া
        for _, neighbor := range graph[node] {
            if !visited[neighbor] {
                dfsHelper(neighbor)
            }
        }
    }
    
    dfsHelper(start)
    return result
}

// DFS ইটারেটিভ - স্ট্যাক ব্যবহার করে রিকার্শন এড়ানো
// বড় গ্রাফে stack overflow এড়াতে কার্যকর
func dfsIterative(graph map[string][]string, start string) []string {
    visited := make(map[string]bool)
    stack := []string{start}
    result := []string{}
    
    for len(stack) > 0 {
        // স্ট্যাক থেকে পপ (LIFO)
        node := stack[len(stack)-1]
        stack = stack[:len(stack)-1]
        
        if !visited[node] {
            visited[node] = true
            result = append(result, node)
            
            // রিভার্স অর্ডারে পুশ করা যাতে সঠিক ক্রমে প্রসেস হয়
            neighbors := graph[node]
            for i := len(neighbors) - 1; i >= 0; i-- {
                stack = append(stack, neighbors[i])
            }
        }
    }
    
    return result
}
```

</details>

---

## 🛤️ Shortest Path Algorithms

### Dijkstra's Algorithm (Single Source, Non-negative weights)
```cpp
// #include <unordered_map>
// #include <vector>
// #include <queue>
// #include <string>
// #include <climits>

std::unordered_map<std::string, int> dijkstra(
    std::unordered_map<std::string, std::vector<std::pair<std::string, int>>>& graph,
    std::string start) {
    /*
    Time: O((V + E) log V)
    graph = {node: [(neighbor, weight), ...]}
    */
    std::unordered_map<std::string, int> distances;
    for (const auto& [node, _] : graph) {
        distances[node] = INT_MAX;
    }
    distances[start] = 0;
    
    auto cmp = [](const std::pair<int, std::string>& a, const std::pair<int, std::string>& b) {
        return a.first > b.first;
    };
    std::priority_queue<std::pair<int, std::string>,
                       std::vector<std::pair<int, std::string>>,
                       decltype(cmp)> pq(cmp);
    pq.push({0, start});
    
    while (!pq.empty()) {
        auto [curr_dist, curr_node] = pq.top();
        pq.pop();
        
        if (curr_dist > distances[curr_node]) continue;
        
        for (const auto& [neighbor, weight] : graph[curr_node]) {
            int distance = curr_dist + weight;
            if (distance < distances[neighbor]) {
                distances[neighbor] = distance;
                pq.push({distance, neighbor});
            }
        }
    }
    
    return distances;
}

// Weighted graph example
std::unordered_map<std::string, std::vector<std::pair<std::string, int>>> weighted_graph = {
    {"A", {{"B", 1}, {"C", 4}}},
    {"B", {{"A", 1}, {"C", 2}, {"D", 5}}},
    {"C", {{"A", 4}, {"B", 2}, {"D", 1}}},
    {"D", {{"B", 5}, {"C", 1}}}
};
// dijkstra(weighted_graph, "A") => {"A": 0, "B": 1, "C": 3, "D": 4}
```

<details>
<summary>🐍 Python</summary>

```python
import heapq
from typing import Dict, List, Tuple

# ডায়াক্সট্রা অ্যালগরিদম - একক উৎস থেকে সবচেয়ে ছোট পথ
# শুধুমাত্র non-negative weights এ কাজ করে
def dijkstra(graph: Dict[str, List[Tuple[str, int]]], start: str) -> Dict[str, int]:
    """
    Time: O((V + E) log V) - প্রায়োরিটি কিউ অপারেশনের জন্য
    Space: O(V) - distances এবং priority queue
    graph = {node: [(neighbor, weight), ...]}
    """
    # সব দূরত্ব অসীম দিয়ে শুরু, শুধু start = 0
    distances = {node: float('inf') for node in graph}
    distances[start] = 0
    
    # মিন-হিপ: (দূরত্ব, নোড) - ছোট দূরত্ব আগে প্রসেস হবে
    pq = [(0, start)]
    
    while pq:
        curr_dist, curr_node = heapq.heappop(pq)
        
        # যদি ইতিমধ্যে ভালো পথ পাওয়া গেছে, স্কিপ করো
        if curr_dist > distances[curr_node]:
            continue
        
        # প্রতিবেশীদের দূরত্ব রিল্যাক্স করা (আপডেট)
        for neighbor, weight in graph[curr_node]:
            distance = curr_dist + weight
            if distance < distances[neighbor]:
                distances[neighbor] = distance
                heapq.heappush(pq, (distance, neighbor))
    
    return distances

# Weighted graph উদাহরণ
weighted_graph = {
    'A': [('B', 1), ('C', 4)],
    'B': [('A', 1), ('C', 2), ('D', 5)],
    'C': [('A', 4), ('B', 2), ('D', 1)],
    'D': [('B', 5), ('C', 1)]
}
# dijkstra(weighted_graph, 'A') => {'A': 0, 'B': 1, 'C': 3, 'D': 4}
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::{BinaryHeap, HashMap};
use std::cmp::Reverse;

// ডায়াক্সট্রা অ্যালগরিদম - গ্রিডি পদ্ধতিতে shortest path
// Time: O((V + E) log V), negative weight সমর্থন করে না
// Reverse ব্যবহার করে মিন-হিপ তৈরি করা হয়েছে
fn dijkstra(
    graph: &HashMap<String, Vec<(String, i32)>>,
    start: &str,
) -> HashMap<String, i32> {
    let mut distances: HashMap<String, i32> = HashMap::new();
    
    // সব নোডের দূরত্ব অসীম সেট করা
    for node in graph.keys() {
        distances.insert(node.clone(), i32::MAX);
    }
    distances.insert(start.to_string(), 0);
    
    // মিন-হিপ: Reverse ব্যবহার করে ছোট মান আগে বের হয়
    let mut pq = BinaryHeap::new();
    pq.push(Reverse((0, start.to_string())));
    
    while let Some(Reverse((curr_dist, curr_node))) = pq.pop() {
        // পুরানো এন্ট্রি স্কিপ করা
        if curr_dist > *distances.get(&curr_node).unwrap_or(&i32::MAX) {
            continue;
        }
        
        // প্রতিবেশীদের রিল্যাক্স করা
        if let Some(neighbors) = graph.get(&curr_node) {
            for (neighbor, weight) in neighbors {
                let distance = curr_dist + weight;
                if distance < *distances.get(neighbor).unwrap_or(&i32::MAX) {
                    distances.insert(neighbor.clone(), distance);
                    pq.push(Reverse((distance, neighbor.clone())));
                }
            }
        }
    }
    
    distances
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
import (
    "container/heap"
    "math"
)

// প্রায়োরিটি কিউ আইটেম - নোড এবং তার দূরত্ব ধারণ করে
type Item struct {
    node string
    dist int
}

// মিন-হিপ ইমপ্লিমেন্টেশন - Go এর heap.Interface ইমপ্লিমেন্ট করা
type PriorityQueue []*Item

func (pq PriorityQueue) Len() int           { return len(pq) }
func (pq PriorityQueue) Less(i, j int) bool { return pq[i].dist < pq[j].dist }  // ছোট দূরত্ব আগে
func (pq PriorityQueue) Swap(i, j int)      { pq[i], pq[j] = pq[j], pq[i] }
func (pq *PriorityQueue) Push(x any)        { *pq = append(*pq, x.(*Item)) }
func (pq *PriorityQueue) Pop() any {
    old := *pq
    n := len(old)
    item := old[n-1]
    *pq = old[0 : n-1]
    return item
}

// ডায়াক্সট্রা - একক উৎস থেকে সবচেয়ে ছোট পথ খোঁজা
// Time: O((V + E) log V), non-negative weights প্রয়োজন
func dijkstra(graph map[string][][]interface{}, start string) map[string]int {
    distances := make(map[string]int)
    
    // সব নোডের দূরত্ব অসীম সেট করা
    for node := range graph {
        distances[node] = math.MaxInt32
    }
    distances[start] = 0
    
    // প্রায়োরিটি কিউ ইনিশিয়ালাইজ
    pq := &PriorityQueue{}
    heap.Init(pq)
    heap.Push(pq, &Item{node: start, dist: 0})
    
    for pq.Len() > 0 {
        item := heap.Pop(pq).(*Item)
        currNode := item.node
        currDist := item.dist
        
        // পুরানো এন্ট্রি স্কিপ
        if currDist > distances[currNode] {
            continue
        }
        
        // প্রতিবেশীদের রিল্যাক্স করা
        for _, edge := range graph[currNode] {
            neighbor := edge[0].(string)
            weight := edge[1].(int)
            distance := currDist + weight
            
            if distance < distances[neighbor] {
                distances[neighbor] = distance
                heap.Push(pq, &Item{node: neighbor, dist: distance})
            }
        }
    }
    
    return distances
}
```

</details>

### Bellman-Ford (Negative weights allowed)
```cpp
// #include <vector>
// #include <string>
// #include <unordered_map>
// #include <climits>

std::unordered_map<std::string, int> bellman_ford(
    const std::vector<std::string>& vertices,
    const std::vector<std::tuple<std::string, std::string, int>>& edges,
    std::string start) {
    /*
    Time: O(V × E)
    edges = [(u, v, weight), ...]
    Negative weight সমর্থন করে
    */
    std::unordered_map<std::string, int> dist;
    for (const auto& v : vertices) {
        dist[v] = INT_MAX;
    }
    dist[start] = 0;
    
    // V-1 বার সব edge রিল্যাক্স করা
    for (int i = 0; i < vertices.size() - 1; i++) {
        for (const auto& [u, v, w] : edges) {
            if (dist[u] != INT_MAX && dist[u] + w < dist[v]) {
                dist[v] = dist[u] + w;
            }
        }
    }
    
    // Negative cycle চেক
    for (const auto& [u, v, w] : edges) {
        if (dist[u] != INT_MAX && dist[u] + w < dist[v]) {
            return {};  // Negative cycle আছে
        }
    }
    
    return dist;
}
```

<details>
<summary>🐍 Python</summary>

```python
from typing import Dict, List, Tuple, Optional

# বেলম্যান-ফোর্ড অ্যালগরিদম - নেগেটিভ ওয়েট সমর্থন করে
# ডায়াক্সট্রার চেয়ে ধীর কিন্তু আরও versatile
def bellman_ford(
    vertices: List[str],
    edges: List[Tuple[str, str, int]],
    start: str
) -> Optional[Dict[str, float]]:
    """
    Time: O(V × E) - V-1 বার সব edge রিল্যাক্স করা
    Space: O(V) - distances dictionary
    edges = [(u, v, weight), ...] - directed edge u থেকে v
    নেগেটিভ সাইকেল থাকলে None রিটার্ন করে
    """
    # সব দূরত্ব অসীম দিয়ে শুরু
    dist = {v: float('inf') for v in vertices}
    dist[start] = 0
    
    # V-1 বার সব edge রিল্যাক্স করা
    # V-1 কারণ shortest path এ সর্বোচ্চ V-1 টি edge থাকতে পারে
    for _ in range(len(vertices) - 1):
        for u, v, w in edges:
            if dist[u] != float('inf') and dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
    
    # নেগেটিভ সাইকেল চেক - আরেকবার রিল্যাক্স করলে যদি কিছু বদলায়
    for u, v, w in edges:
        if dist[u] != float('inf') and dist[u] + w < dist[v]:
            return None  # নেগেটিভ সাইকেল আছে
    
    return dist
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::HashMap;

// বেলম্যান-ফোর্ড - নেগেটিভ ওয়েট এজ সমর্থন করে
// Time: O(V × E), নেগেটিভ সাইকেল ডিটেক্ট করতে পারে
// Dijkstra কাজ না করলে এটি ব্যবহার করা হয়
fn bellman_ford(
    vertices: &[String],
    edges: &[(String, String, i32)],
    start: &str,
) -> Option<HashMap<String, i32>> {
    let mut dist: HashMap<String, i32> = HashMap::new();
    
    // সব vertex এর দূরত্ব অসীম সেট করা
    for v in vertices {
        dist.insert(v.clone(), i32::MAX);
    }
    dist.insert(start.to_string(), 0);
    
    // V-1 বার সব edge রিল্যাক্স করা
    for _ in 0..vertices.len() - 1 {
        for (u, v, w) in edges {
            if let Some(&du) = dist.get(u) {
                if du != i32::MAX {
                    let new_dist = du + w;
                    if let Some(dv) = dist.get_mut(v) {
                        if new_dist < *dv {
                            *dv = new_dist;
                        }
                    }
                }
            }
        }
    }
    
    // নেগেটিভ সাইকেল চেক - V তম iteration এ যদি কিছু বদলায়
    for (u, v, w) in edges {
        if let (Some(&du), Some(&dv)) = (dist.get(u), dist.get(v)) {
            if du != i32::MAX && du + w < dv {
                return None; // নেগেটিভ সাইকেল পাওয়া গেছে
            }
        }
    }
    
    Some(dist)
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
import "math"

// বেলম্যান-ফোর্ড - নেগেটিভ ওয়েট সাপোর্ট করে, নেগেটিভ সাইকেল ডিটেক্ট করে
// Time: O(V × E), Dijkstra কাজ না করলে এটি ব্যবহার করুন
// edges ফরম্যাট: []{from, to, weight}
func bellmanFord(vertices []string, edges [][3]interface{}, start string) (map[string]int, bool) {
    dist := make(map[string]int)
    
    // সব vertex এর দূরত্ব অসীম সেট করা
    for _, v := range vertices {
        dist[v] = math.MaxInt32
    }
    dist[start] = 0
    
    // V-1 বার সব edge রিল্যাক্স করা
    // প্রতিটি iteration এ অন্তত একটি সঠিক দূরত্ব নির্ধারিত হয়
    for i := 0; i < len(vertices)-1; i++ {
        for _, edge := range edges {
            u := edge[0].(string)
            v := edge[1].(string)
            w := edge[2].(int)
            
            if dist[u] != math.MaxInt32 && dist[u]+w < dist[v] {
                dist[v] = dist[u] + w
            }
        }
    }
    
    // নেগেটিভ সাইকেল চেক - আরেকবার রিল্যাক্স করে দেখা
    for _, edge := range edges {
        u := edge[0].(string)
        v := edge[1].(string)
        w := edge[2].(int)
        
        if dist[u] != math.MaxInt32 && dist[u]+w < dist[v] {
            return nil, false // নেগেটিভ সাইকেল আছে
        }
    }
    
    return dist, true
}
```

</details>

---

## 🔥 গুরুত্বপূর্ণ Graph Problems

### Cycle Detection (Undirected)
```cpp
bool dfs_cycle(const std::unordered_map<std::string, std::vector<std::string>>& graph,
               std::string node,
               std::string parent,
               std::unordered_set<std::string>& visited) {
    visited.insert(node);
    for (const std::string& neighbor : graph.at(node)) {
        if (visited.find(neighbor) == visited.end()) {
            if (dfs_cycle(graph, neighbor, node, visited)) {
                return true;
            }
        } else if (neighbor != parent) {
            return true;  // Back edge পাওয়া গেছে
        }
    }
    return false;
}

bool has_cycle_undirected(const std::unordered_map<std::string, std::vector<std::string>>& graph) {
    std::unordered_set<std::string> visited;
    
    for (const auto& [node, _] : graph) {
        if (visited.find(node) == visited.end()) {
            if (dfs_cycle(graph, node, "", visited)) {
                return true;
            }
        }
    }
    return false;
}
```

<details>
<summary>🐍 Python</summary>

```python
from typing import Dict, List, Set

# আনডাইরেক্টেড গ্রাফে সাইকেল ডিটেকশন
# DFS দিয়ে back edge খোঁজা - parent ছাড়া অন্য visited node পেলে সাইকেল
def has_cycle_undirected(graph: Dict[str, List[str]]) -> bool:
    """
    Time: O(V + E)
    Space: O(V) - visited set এবং recursion stack
    """
    visited: Set[str] = set()
    
    def dfs_cycle(node: str, parent: str) -> bool:
        visited.add(node)
        
        for neighbor in graph[node]:
            if neighbor not in visited:
                # প্রতিবেশী ভিজিট না করা থাকলে রিকার্সিভ কল
                if dfs_cycle(neighbor, node):
                    return True
            elif neighbor != parent:
                # ভিজিটেড প্রতিবেশী যদি parent না হয়, সাইকেল আছে
                # এটি back edge - সাইকেলের প্রমাণ
                return True
        
        return False
    
    # সব কম্পোনেন্ট চেক করা (ডিসকানেক্টেড গ্রাফের জন্য)
    for node in graph:
        if node not in visited:
            if dfs_cycle(node, ""):
                return True
    
    return False
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::{HashMap, HashSet};

// আনডাইরেক্টেড গ্রাফে সাইকেল খোঁজা - DFS ব্যবহার করে
// parent ট্র্যাক করে false positive এড়ানো
// কারণ undirected graph এ A-B মানে B-A ও আছে
fn has_cycle_undirected(graph: &HashMap<String, Vec<String>>) -> bool {
    let mut visited = HashSet::new();
    
    // হেল্পার ফাংশন - DFS দিয়ে সাইকেল খোঁজা
    fn dfs_cycle(
        graph: &HashMap<String, Vec<String>>,
        node: &str,
        parent: &str,
        visited: &mut HashSet<String>,
    ) -> bool {
        visited.insert(node.to_string());
        
        if let Some(neighbors) = graph.get(node) {
            for neighbor in neighbors {
                if !visited.contains(neighbor) {
                    if dfs_cycle(graph, neighbor, node, visited) {
                        return true;
                    }
                } else if neighbor != parent {
                    // Back edge পাওয়া গেছে - সাইকেল আছে
                    return true;
                }
            }
        }
        false
    }
    
    // সব connected component চেক করা
    for node in graph.keys() {
        if !visited.contains(node) {
            if dfs_cycle(graph, node, "", &mut visited) {
                return true;
            }
        }
    }
    
    false
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// আনডাইরেক্টেড গ্রাফে সাইকেল ডিটেকশন
// DFS দিয়ে parent ছাড়া অন্য ভিজিটেড নোড পেলে সাইকেল আছে
// Time: O(V + E), Space: O(V)
func hasCycleUndirected(graph map[string][]string) bool {
    visited := make(map[string]bool)
    
    // ক্লোজার ফাংশন - DFS সাইকেল চেক
    var dfsCycle func(node, parent string) bool
    dfsCycle = func(node, parent string) bool {
        visited[node] = true
        
        for _, neighbor := range graph[node] {
            if !visited[neighbor] {
                // অভিজিটেড প্রতিবেশীতে DFS
                if dfsCycle(neighbor, node) {
                    return true
                }
            } else if neighbor != parent {
                // ভিজিটেড নোড parent না হলে back edge = সাইকেল
                return true
            }
        }
        return false
    }
    
    // সব কম্পোনেন্ট চেক (ডিসকানেক্টেড গ্রাফ হ্যান্ডেল)
    for node := range graph {
        if !visited[node] {
            if dfsCycle(node, "") {
                return true
            }
        }
    }
    
    return false
}
```

</details>

### Topological Sort (DAG only)
```cpp
void dfs_topo(const std::unordered_map<std::string, std::vector<std::string>>& graph,
              std::string node,
              std::unordered_set<std::string>& visited,
              std::vector<std::string>& result) {
    visited.insert(node);
    if (graph.find(node) != graph.end()) {
        for (const std::string& neighbor : graph.at(node)) {
            if (visited.find(neighbor) == visited.end()) {
                dfs_topo(graph, neighbor, visited, result);
            }
        }
    }
    result.push_back(node);
}

std::vector<std::string> topological_sort(
    const std::unordered_map<std::string, std::vector<std::string>>& graph) {
    // শুধুমাত্র Directed Acyclic Graph এর জন্য
    // নির্ভরতা অনুযায়ী নোড সাজানো
    std::unordered_set<std::string> visited;
    std::vector<std::string> result;
    
    for (const auto& [node, _] : graph) {
        if (visited.find(node) == visited.end()) {
            dfs_topo(graph, node, visited, result);
        }
    }
    
    std::reverse(result.begin(), result.end());
    return result;
}
```

<details>
<summary>🐍 Python</summary>

```python
from typing import Dict, List, Set

# টপোলজিক্যাল সর্ট - DAG (Directed Acyclic Graph) এর জন্য
# নির্ভরতা অনুযায়ী নোড সাজানো - A -> B মানে A আগে আসবে
def topological_sort(graph: Dict[str, List[str]]) -> List[str]:
    """
    ব্যবহার: কোর্স শিডিউলিং, বিল্ড সিস্টেম, টাস্ক ডিপেন্ডেন্সি
    Time: O(V + E)
    Space: O(V)
    """
    visited: Set[str] = set()
    result: List[str] = []
    
    def dfs_topo(node: str):
        visited.add(node)
        
        # প্রথমে সব নির্ভরতা (dependency) প্রসেস করা
        if node in graph:
            for neighbor in graph[node]:
                if neighbor not in visited:
                    dfs_topo(neighbor)
        
        # সব dependency শেষ হলে নিজেকে result এ যোগ করা
        result.append(node)
    
    # সব নোড থেকে DFS শুরু করা
    for node in graph:
        if node not in visited:
            dfs_topo(node)
    
    # রিভার্স করে সঠিক অর্ডার পাওয়া
    # কারণ DFS শেষে যোগ করে, তাই dependency আগে থাকে
    return result[::-1]
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::{HashMap, HashSet};

// টপোলজিক্যাল সর্ট - DAG এর নোডগুলো নির্ভরতা অনুযায়ী সাজানো
// ব্যবহার: টাস্ক শিডিউলিং, কম্পাইলেশন অর্ডার, প্যাকেজ ডিপেন্ডেন্সি
// Time: O(V + E), Space: O(V)
fn topological_sort(graph: &HashMap<String, Vec<String>>) -> Vec<String> {
    let mut visited = HashSet::new();
    let mut result = Vec::new();
    
    // DFS হেল্পার - পোস্ট-অর্ডার ট্রাভার্সাল
    fn dfs_topo(
        graph: &HashMap<String, Vec<String>>,
        node: &str,
        visited: &mut HashSet<String>,
        result: &mut Vec<String>,
    ) {
        visited.insert(node.to_string());
        
        // প্রথমে সব dependency প্রসেস করা
        if let Some(neighbors) = graph.get(node) {
            for neighbor in neighbors {
                if !visited.contains(neighbor) {
                    dfs_topo(graph, neighbor, visited, result);
                }
            }
        }
        // তারপর নিজেকে যোগ করা (post-order)
        result.push(node.to_string());
    }
    
    // সব নোড থেকে DFS
    for node in graph.keys() {
        if !visited.contains(node) {
            dfs_topo(graph, node, &mut visited, &mut result);
        }
    }
    
    // রিভার্স করে সঠিক topological order
    result.reverse();
    result
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// টপোলজিক্যাল সর্ট - শুধুমাত্র DAG (Directed Acyclic Graph) এর জন্য
// নির্ভরতা অনুযায়ী নোড সাজায়, যেমন কোর্স প্রিরিকুইজিট
// Time: O(V + E), Space: O(V)
func topologicalSort(graph map[string][]string) []string {
    visited := make(map[string]bool)
    result := []string{}
    
    // DFS হেল্পার - post-order এ নোড যোগ করা
    var dfsTopo func(node string)
    dfsTopo = func(node string) {
        visited[node] = true
        
        // প্রথমে সব নির্ভরতা (outgoing edges) প্রসেস
        if neighbors, ok := graph[node]; ok {
            for _, neighbor := range neighbors {
                if !visited[neighbor] {
                    dfsTopo(neighbor)
                }
            }
        }
        
        // সব dependency শেষে নিজেকে যোগ
        result = append(result, node)
    }
    
    // সব নোড থেকে DFS শুরু
    for node := range graph {
        if !visited[node] {
            dfsTopo(node)
        }
    }
    
    // রিভার্স করা - Go তে manual reverse
    for i, j := 0, len(result)-1; i < j; i, j = i+1, j-1 {
        result[i], result[j] = result[j], result[i]
    }
    
    return result
}
```

</details>

### Number of Islands
```cpp
// #include <vector>

void dfs_island(std::vector<std::vector<char>>& grid, int r, int c) {
    int rows = grid.size();
    int cols = grid[0].size();
    
    // বাউন্ডারি চেক এবং পানি/ভিজিটেড চেক
    if (r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] == '0') {
        return;
    }
    
    // ভিজিটেড হিসেবে মার্ক (পানিতে পরিণত)
    grid[r][c] = '0';
    
    // চার দিকে DFS
    dfs_island(grid, r + 1, c);
    dfs_island(grid, r - 1, c);
    dfs_island(grid, r, c + 1);
    dfs_island(grid, r, c - 1);
}

int num_islands(std::vector<std::vector<char>>& grid) {
    /*
    Count connected components
    Time: O(m × n)
    '1' হলো ভূমি, '0' হলো পানি
    */
    if (grid.empty()) return 0;
    
    int rows = grid.size();
    int cols = grid[0].size();
    int count = 0;
    
    for (int r = 0; r < rows; r++) {
        for (int c = 0; c < cols; c++) {
            if (grid[r][c] == '1') {
                count++;
                dfs_island(grid, r, c);
            }
        }
    }
    
    return count;
}
```

<details>
<summary>🐍 Python</summary>

```python
from typing import List

# দ্বীপ সংখ্যা গণনা - গ্রিডে connected components খোঁজা
# এটি flood fill অ্যালগরিদমের একটি অ্যাপ্লিকেশন
def num_islands(grid: List[List[str]]) -> int:
    """
    Time: O(m × n) - প্রতিটি সেল একবার ভিজিট হয়
    Space: O(m × n) - worst case recursion depth
    '1' হলো ভূমি, '0' হলো পানি
    """
    if not grid:
        return 0
    
    rows, cols = len(grid), len(grid[0])
    count = 0
    
    def dfs_island(r: int, c: int):
        # বাউন্ডারি চেক এবং পানি/ভিজিটেড চেক
        if r < 0 or r >= rows or c < 0 or c >= cols or grid[r][c] == '0':
            return
        
        # ভিজিটেড হিসেবে মার্ক (পানিতে পরিণত করে দেওয়া)
        # এতে আলাদা visited array লাগে না
        grid[r][c] = '0'
        
        # চার দিকে (উপর, নিচ, বাম, ডান) DFS
        dfs_island(r + 1, c)  # নিচে
        dfs_island(r - 1, c)  # উপরে
        dfs_island(r, c + 1)  # ডানে
        dfs_island(r, c - 1)  # বামে
    
    # প্রতিটি সেল চেক করা
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1':
                count += 1  # নতুন দ্বীপ পাওয়া গেছে
                dfs_island(r, c)  # পুরো দ্বীপ মার্ক করা
    
    return count
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// দ্বীপ সংখ্যা - গ্রিডে connected components গণনা
// DFS দিয়ে সংযুক্ত ভূমি মার্ক করা
// Time: O(m × n), Space: O(m × n) recursion stack
fn num_islands(grid: &mut Vec<Vec<char>>) -> i32 {
    if grid.is_empty() {
        return 0;
    }
    
    let rows = grid.len();
    let cols = grid[0].len();
    let mut count = 0;
    
    // DFS হেল্পার - একটি দ্বীপের সব সেল মার্ক করে
    fn dfs_island(grid: &mut Vec<Vec<char>>, r: i32, c: i32, rows: i32, cols: i32) {
        // বাউন্ডারি চেক
        if r < 0 || r >= rows || c < 0 || c >= cols {
            return;
        }
        let (ru, cu) = (r as usize, c as usize);
        
        // পানি বা ভিজিটেড হলে রিটার্ন
        if grid[ru][cu] == '0' {
            return;
        }
        
        // ভিজিটেড মার্ক
        grid[ru][cu] = '0';
        
        // চার দিকে DFS
        dfs_island(grid, r + 1, c, rows, cols);
        dfs_island(grid, r - 1, c, rows, cols);
        dfs_island(grid, r, c + 1, rows, cols);
        dfs_island(grid, r, c - 1, rows, cols);
    }
    
    // প্রতিটি সেল স্ক্যান করা
    for r in 0..rows {
        for c in 0..cols {
            if grid[r][c] == '1' {
                count += 1;
                dfs_island(grid, r as i32, c as i32, rows as i32, cols as i32);
            }
        }
    }
    
    count
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// দ্বীপ সংখ্যা গণনা - connected components খোঁজা
// Time: O(m × n), প্রতিটি সেল একবার ভিজিট হয়
// '1' = ভূমি, '0' = পানি
func numIslands(grid [][]byte) int {
    if len(grid) == 0 {
        return 0
    }
    
    rows, cols := len(grid), len(grid[0])
    count := 0
    
    // DFS হেল্পার - ক্লোজার ফাংশন
    var dfsIsland func(r, c int)
    dfsIsland = func(r, c int) {
        // বাউন্ডারি এবং পানি চেক
        if r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] == '0' {
            return
        }
        
        // ভিজিটেড মার্ক - পানিতে পরিণত করা
        grid[r][c] = '0'
        
        // চার দিকে DFS (উপর, নিচ, বাম, ডান)
        dfsIsland(r+1, c)
        dfsIsland(r-1, c)
        dfsIsland(r, c+1)
        dfsIsland(r, c-1)
    }
    
    // গ্রিড স্ক্যান করা
    for r := 0; r < rows; r++ {
        for c := 0; c < cols; c++ {
            if grid[r][c] == '1' {
                count++              // নতুন দ্বীপ পাওয়া গেছে
                dfsIsland(r, c)      // পুরো দ্বীপ ডুবিয়ে দেওয়া
            }
        }
    }
    
    return count
}
```

</details>

---

## 📝 প্র্যাকটিস প্রবলেম

| # | প্রবলেম | ডিফিকাল্টি | টপিক |
|---|---------|-----------|------|
| 1 | [Number of Islands](https://leetcode.com/problems/number-of-islands/) | Medium | DFS/BFS |
| 2 | [Clone Graph](https://leetcode.com/problems/clone-graph/) | Medium | DFS/BFS |
| 3 | [Course Schedule](https://leetcode.com/problems/course-schedule/) | Medium | Topological |
| 4 | [Network Delay Time](https://leetcode.com/problems/network-delay-time/) | Medium | Dijkstra |
| 5 | [Word Ladder](https://leetcode.com/problems/word-ladder/) | Hard | BFS |
