# 🔗 ডিসজয়েন্ট সেট (Union-Find)

## 🤔 এটা কি?
Union-Find (Disjoint Set Union) হলো একটি data structure যা disjoint sets track করে এবং efficiently union ও find operations করে।

## 🎯 Use Cases
- Connected components
- Cycle detection
- Kruskal's MST algorithm
- Network connectivity

---

## ✅ Operations (with optimizations)

| Operation | Time |
|-----------|------|
| Find | O(α(n)) ≈ O(1) |
| Union | O(α(n)) ≈ O(1) |

*α(n) = Inverse Ackermann function, practically constant*

---

## 💻 Union-Find Implementation

<details>
<summary>🐍 Python</summary>

```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))  # প্রত্যেকে নিজের প্যারেন্ট
        self.rank = [0] * n  # ট্রি এর উচ্চতা
        self.count = n  # কম্পোনেন্ট সংখ্যা
    
    def find(self, x):
        """Path compression দিয়ে root খোঁজা"""
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # পাথ ছোট করা
        return self.parent[x]
    
    def union(self, x, y):
        """Union by rank - ছোট ট্রি বড়তে যোগ"""
        px, py = self.find(x), self.find(y)
        
        if px == py:
            return False  # ইতিমধ্যে কানেক্টেড
        
        # ছোট ট্রি বড়তে যোগ করো
        if self.rank[px] < self.rank[py]:
            px, py = py, px
        
        self.parent[py] = px
        
        if self.rank[px] == self.rank[py]:
            self.rank[px] += 1
        
        self.count -= 1  # কম্পোনেন্ট কমলো
        return True
    
    def connected(self, x, y):
        """একই কম্পোনেন্টে আছে কিনা"""
        return self.find(x) == self.find(y)


# ব্যবহার
uf = UnionFind(5)
uf.union(0, 1)  # 0 এবং 1 যোগ
uf.union(2, 3)  # 2 এবং 3 যোগ
uf.union(1, 2)  # এখন 0,1,2,3 একসাথে

print(uf.connected(0, 3))  # True - একই কম্পোনেন্টে
print(uf.connected(0, 4))  # False - ভিন্ন কম্পোনেন্টে
print(uf.count)            # 2 - দুইটা কম্পোনেন্ট
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
struct UnionFind {
    parent: Vec<usize>,
    rank: Vec<usize>,
    count: usize, // কম্পোনেন্ট সংখ্যা
}

impl UnionFind {
    fn new(n: usize) -> Self {
        UnionFind {
            parent: (0..n).collect(), // প্রত্যেকে নিজের প্যারেন্ট
            rank: vec![0; n],         // ট্রি এর উচ্চতা
            count: n,
        }
    }
    
    // Path compression দিয়ে root খোঁজা
    fn find(&mut self, x: usize) -> usize {
        if self.parent[x] != x {
            self.parent[x] = self.find(self.parent[x]); // পাথ ছোট করা
        }
        self.parent[x]
    }
    
    // Union by rank - ছোট ট্রি বড়তে যোগ
    fn union(&mut self, x: usize, y: usize) -> bool {
        let px = self.find(x);
        let py = self.find(y);
        
        if px == py {
            return false; // ইতিমধ্যে কানেক্টেড
        }
        
        // ছোট ট্রি বড়তে যোগ করো
        let (px, py) = if self.rank[px] < self.rank[py] {
            (py, px)
        } else {
            (px, py)
        };
        
        self.parent[py] = px;
        
        if self.rank[px] == self.rank[py] {
            self.rank[px] += 1;
        }
        
        self.count -= 1; // কম্পোনেন্ট কমলো
        true
    }
    
    // একই কম্পোনেন্টে আছে কিনা
    fn connected(&mut self, x: usize, y: usize) -> bool {
        self.find(x) == self.find(y)
    }
}

// ব্যবহার
fn main() {
    let mut uf = UnionFind::new(5);
    uf.union(0, 1);
    uf.union(2, 3);
    uf.union(1, 2);
    
    println!("{}", uf.connected(0, 3)); // true
    println!("{}", uf.connected(0, 4)); // false
    println!("{}", uf.count);           // 2
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
type UnionFind struct {
    parent []int
    rank   []int
    count  int // কম্পোনেন্ট সংখ্যা
}

func NewUnionFind(n int) *UnionFind {
    parent := make([]int, n)
    for i := range parent {
        parent[i] = i // প্রত্যেকে নিজের প্যারেন্ট
    }
    return &UnionFind{
        parent: parent,
        rank:   make([]int, n), // ট্রি এর উচ্চতা
        count:  n,
    }
}

// Path compression দিয়ে root খোঁজা
func (uf *UnionFind) Find(x int) int {
    if uf.parent[x] != x {
        uf.parent[x] = uf.Find(uf.parent[x]) // পাথ ছোট করা
    }
    return uf.parent[x]
}

// Union by rank - ছোট ট্রি বড়তে যোগ
func (uf *UnionFind) Union(x, y int) bool {
    px, py := uf.Find(x), uf.Find(y)
    
    if px == py {
        return false // ইতিমধ্যে কানেক্টেড
    }
    
    // ছোট ট্রি বড়তে যোগ করো
    if uf.rank[px] < uf.rank[py] {
        px, py = py, px
    }
    
    uf.parent[py] = px
    
    if uf.rank[px] == uf.rank[py] {
        uf.rank[px]++
    }
    
    uf.count-- // কম্পোনেন্ট কমলো
    return true
}

// একই কম্পোনেন্টে আছে কিনা
func (uf *UnionFind) Connected(x, y int) bool {
    return uf.Find(x) == uf.Find(y)
}

// ব্যবহার
// uf := NewUnionFind(5)
// uf.Union(0, 1)
// uf.Union(2, 3)
// uf.Union(1, 2)
// fmt.Println(uf.Connected(0, 3)) // true
// fmt.Println(uf.Connected(0, 4)) // false
// fmt.Println(uf.count)           // 2
```

</details>

---

## 🔥 Applications

### Number of Connected Components

<details>
<summary>🐍 Python</summary>

```python
def count_components(n, edges):
    """কানেক্টেড কম্পোনেন্ট গণনা"""
    uf = UnionFind(n)
    for u, v in edges:
        uf.union(u, v)
    return uf.count
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// কানেক্টেড কম্পোনেন্ট গণনা
fn count_components(n: usize, edges: &[(usize, usize)]) -> usize {
    let mut uf = UnionFind::new(n);
    for &(u, v) in edges {
        uf.union(u, v);
    }
    uf.count
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// কানেক্টেড কম্পোনেন্ট গণনা
func countComponents(n int, edges [][]int) int {
    uf := NewUnionFind(n)
    for _, edge := range edges {
        uf.Union(edge[0], edge[1])
    }
    return uf.count
}
```

</details>

### Detect Cycle in Undirected Graph

<details>
<summary>🐍 Python</summary>

```python
def has_cycle(n, edges):
    """Undirected গ্রাফে সাইকেল আছে কিনা"""
    uf = UnionFind(n)
    for u, v in edges:
        if uf.connected(u, v):
            return True  # ইতিমধ্যে কানেক্টেড, edge যোগ করলে সাইকেল হবে
        uf.union(u, v)
    return False
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// Undirected গ্রাফে সাইকেল আছে কিনা
fn has_cycle(n: usize, edges: &[(usize, usize)]) -> bool {
    let mut uf = UnionFind::new(n);
    for &(u, v) in edges {
        if uf.connected(u, v) {
            return true; // ইতিমধ্যে কানেক্টেড, সাইকেল হবে
        }
        uf.union(u, v);
    }
    false
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// Undirected গ্রাফে সাইকেল আছে কিনা
func hasCycle(n int, edges [][]int) bool {
    uf := NewUnionFind(n)
    for _, edge := range edges {
        if uf.Connected(edge[0], edge[1]) {
            return true // ইতিমধ্যে কানেক্টেড, সাইকেল হবে
        }
        uf.Union(edge[0], edge[1])
    }
    return false
}
```

</details>

### Number of Islands (Union-Find approach)

<details>
<summary>🐍 Python</summary>

```python
def num_islands(grid):
    """দ্বীপ গণনা Union-Find দিয়ে"""
    if not grid:
        return 0
    
    rows, cols = len(grid), len(grid[0])
    uf = UnionFind(rows * cols)
    water_count = 0
    
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '0':
                water_count += 1
                continue
            
            # ডান এবং নিচের neighbour চেক
            for dr, dc in [(0, 1), (1, 0)]:
                nr, nc = r + dr, c + dc
                if nr < rows and nc < cols and grid[nr][nc] == '1':
                    uf.union(r * cols + c, nr * cols + nc)
    
    return uf.count - water_count
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// দ্বীপ গণনা Union-Find দিয়ে
fn num_islands(grid: &Vec<Vec<char>>) -> usize {
    if grid.is_empty() { return 0; }
    
    let rows = grid.len();
    let cols = grid[0].len();
    let mut uf = UnionFind::new(rows * cols);
    let mut water_count = 0;
    
    for r in 0..rows {
        for c in 0..cols {
            if grid[r][c] == '0' {
                water_count += 1;
                continue;
            }
            
            // ডান এবং নিচের neighbour চেক
            let directions = [(0i32, 1i32), (1, 0)];
            for (dr, dc) in directions {
                let nr = r as i32 + dr;
                let nc = c as i32 + dc;
                if nr >= 0 && nr < rows as i32 && nc >= 0 && nc < cols as i32 {
                    if grid[nr as usize][nc as usize] == '1' {
                        uf.union(r * cols + c, nr as usize * cols + nc as usize);
                    }
                }
            }
        }
    }
    
    uf.count - water_count
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// দ্বীপ গণনা Union-Find দিয়ে
func numIslands(grid [][]byte) int {
    if len(grid) == 0 { return 0 }
    
    rows, cols := len(grid), len(grid[0])
    uf := NewUnionFind(rows * cols)
    waterCount := 0
    
    for r := 0; r < rows; r++ {
        for c := 0; c < cols; c++ {
            if grid[r][c] == '0' {
                waterCount++
                continue
            }
            
            // ডান এবং নিচের neighbour চেক
            directions := [][]int{{0, 1}, {1, 0}}
            for _, d := range directions {
                nr, nc := r+d[0], c+d[1]
                if nr < rows && nc < cols && grid[nr][nc] == '1' {
                    uf.Union(r*cols+c, nr*cols+nc)
                }
            }
        }
    }
    
    return uf.count - waterCount
}
```

</details>

---

## 📝 প্র্যাকটিস প্রবলেম

| # | প্রবলেম | ডিফিকাল্টি |
|---|---------|-----------|
| 1 | [Number of Provinces](https://leetcode.com/problems/number-of-provinces/) | Medium |
| 2 | [Redundant Connection](https://leetcode.com/problems/redundant-connection/) | Medium |
| 3 | [Accounts Merge](https://leetcode.com/problems/accounts-merge/) | Medium |
