# 🌲 সেগমেন্ট ট্রি (Segment Tree)

## 🤔 এটা কি?
Segment Tree হলো একটি tree data structure যা range queries (sum, min, max) এবং point updates efficiently handle করে।

## 🎯 Use Cases
- Range sum/min/max queries
- Range updates
- Interval problems

---

## ✅ Operations

| Operation | Time |
|-----------|------|
| Build | O(n) |
| Query | O(log n) |
| Update | O(log n) |

---

## 💻 Segment Tree Implementation

<details>
<summary>🐍 Python</summary>

```python
class SegmentTree:
    def __init__(self, arr):
        self.n = len(arr)
        self.tree = [0] * (4 * self.n)  # ৪n সাইজের ট্রি
        self._build(arr, 0, 0, self.n - 1)
    
    def _build(self, arr, node, start, end):
        """ট্রি তৈরি করা - O(n)"""
        if start == end:
            self.tree[node] = arr[start]  # লিফ নোড
        else:
            mid = (start + end) // 2
            left_child = 2 * node + 1
            right_child = 2 * node + 2
            
            # রিকার্সিভ বিল্ড
            self._build(arr, left_child, start, mid)
            self._build(arr, right_child, mid + 1, end)
            
            # প্যারেন্ট = বাচ্চাদের যোগফল
            self.tree[node] = self.tree[left_child] + self.tree[right_child]
    
    def update(self, idx, val):
        """arr[idx] = val আপডেট করা"""
        self._update(0, 0, self.n - 1, idx, val)
    
    def _update(self, node, start, end, idx, val):
        """পয়েন্ট আপডেট - O(log n)"""
        if start == end:
            self.tree[node] = val  # লিফ আপডেট
        else:
            mid = (start + end) // 2
            left_child = 2 * node + 1
            right_child = 2 * node + 2
            
            if idx <= mid:
                self._update(left_child, start, mid, idx, val)
            else:
                self._update(right_child, mid + 1, end, idx, val)
            
            # প্যারেন্ট আপডেট
            self.tree[node] = self.tree[left_child] + self.tree[right_child]
    
    def query(self, left, right):
        """arr[left:right+1] এর যোগফল"""
        return self._query(0, 0, self.n - 1, left, right)
    
    def _query(self, node, start, end, left, right):
        """রেঞ্জ কোয়েরি - O(log n)"""
        # কোনো ওভারল্যাপ নেই
        if right < start or end < left:
            return 0
        
        # সম্পূর্ণ ওভারল্যাপ
        if left <= start and end <= right:
            return self.tree[node]
        
        # আংশিক ওভারল্যাপ
        mid = (start + end) // 2
        left_child = 2 * node + 1
        right_child = 2 * node + 2
        
        left_sum = self._query(left_child, start, mid, left, right)
        right_sum = self._query(right_child, mid + 1, end, left, right)
        
        return left_sum + right_sum


# ব্যবহার
arr = [1, 3, 5, 7, 9, 11]
st = SegmentTree(arr)

print(st.query(1, 3))  # 3 + 5 + 7 = 15
st.update(1, 10)       # arr[1] = 10 করলাম
print(st.query(1, 3))  # 10 + 5 + 7 = 22
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
struct SegmentTree {
    tree: Vec<i64>,
    n: usize,
}

impl SegmentTree {
    // ট্রি তৈরি করা - O(n)
    fn new(arr: &[i64]) -> Self {
        let n = arr.len();
        let mut tree = vec![0; 4 * n]; // ৪n সাইজের ট্রি
        let mut st = SegmentTree { tree, n };
        st.build(arr, 0, 0, n - 1);
        st
    }
    
    fn build(&mut self, arr: &[i64], node: usize, start: usize, end: usize) {
        if start == end {
            self.tree[node] = arr[start]; // লিফ নোড
        } else {
            let mid = (start + end) / 2;
            let left_child = 2 * node + 1;
            let right_child = 2 * node + 2;
            
            // রিকার্সিভ বিল্ড
            self.build(arr, left_child, start, mid);
            self.build(arr, right_child, mid + 1, end);
            
            // প্যারেন্ট = বাচ্চাদের যোগফল
            self.tree[node] = self.tree[left_child] + self.tree[right_child];
        }
    }
    
    // পয়েন্ট আপডেট - O(log n)
    fn update(&mut self, idx: usize, val: i64) {
        self.update_helper(0, 0, self.n - 1, idx, val);
    }
    
    fn update_helper(&mut self, node: usize, start: usize, end: usize, idx: usize, val: i64) {
        if start == end {
            self.tree[node] = val; // লিফ আপডেট
        } else {
            let mid = (start + end) / 2;
            let left_child = 2 * node + 1;
            let right_child = 2 * node + 2;
            
            if idx <= mid {
                self.update_helper(left_child, start, mid, idx, val);
            } else {
                self.update_helper(right_child, mid + 1, end, idx, val);
            }
            
            // প্যারেন্ট আপডেট
            self.tree[node] = self.tree[left_child] + self.tree[right_child];
        }
    }
    
    // রেঞ্জ কোয়েরি - O(log n)
    fn query(&self, left: usize, right: usize) -> i64 {
        self.query_helper(0, 0, self.n - 1, left, right)
    }
    
    fn query_helper(&self, node: usize, start: usize, end: usize, left: usize, right: usize) -> i64 {
        // কোনো ওভারল্যাপ নেই
        if right < start || end < left {
            return 0;
        }
        
        // সম্পূর্ণ ওভারল্যাপ
        if left <= start && end <= right {
            return self.tree[node];
        }
        
        // আংশিক ওভারল্যাপ
        let mid = (start + end) / 2;
        let left_sum = self.query_helper(2 * node + 1, start, mid, left, right);
        let right_sum = self.query_helper(2 * node + 2, mid + 1, end, left, right);
        
        left_sum + right_sum
    }
}

// ব্যবহার
fn main() {
    let arr = vec![1, 3, 5, 7, 9, 11];
    let mut st = SegmentTree::new(&arr);
    
    println!("{}", st.query(1, 3)); // 15
    st.update(1, 10);
    println!("{}", st.query(1, 3)); // 22
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
type SegmentTree struct {
    tree []int
    n    int
}

// ট্রি তৈরি করা - O(n)
func NewSegmentTree(arr []int) *SegmentTree {
    n := len(arr)
    st := &SegmentTree{
        tree: make([]int, 4*n), // ৪n সাইজের ট্রি
        n:    n,
    }
    st.build(arr, 0, 0, n-1)
    return st
}

func (st *SegmentTree) build(arr []int, node, start, end int) {
    if start == end {
        st.tree[node] = arr[start] // লিফ নোড
    } else {
        mid := (start + end) / 2
        leftChild := 2*node + 1
        rightChild := 2*node + 2
        
        // রিকার্সিভ বিল্ড
        st.build(arr, leftChild, start, mid)
        st.build(arr, rightChild, mid+1, end)
        
        // প্যারেন্ট = বাচ্চাদের যোগফল
        st.tree[node] = st.tree[leftChild] + st.tree[rightChild]
    }
}

// পয়েন্ট আপডেট - O(log n)
func (st *SegmentTree) Update(idx, val int) {
    st.updateHelper(0, 0, st.n-1, idx, val)
}

func (st *SegmentTree) updateHelper(node, start, end, idx, val int) {
    if start == end {
        st.tree[node] = val // লিফ আপডেট
    } else {
        mid := (start + end) / 2
        leftChild := 2*node + 1
        rightChild := 2*node + 2
        
        if idx <= mid {
            st.updateHelper(leftChild, start, mid, idx, val)
        } else {
            st.updateHelper(rightChild, mid+1, end, idx, val)
        }
        
        // প্যারেন্ট আপডেট
        st.tree[node] = st.tree[leftChild] + st.tree[rightChild]
    }
}

// রেঞ্জ কোয়েরি - O(log n)
func (st *SegmentTree) Query(left, right int) int {
    return st.queryHelper(0, 0, st.n-1, left, right)
}

func (st *SegmentTree) queryHelper(node, start, end, left, right int) int {
    // কোনো ওভারল্যাপ নেই
    if right < start || end < left {
        return 0
    }
    
    // সম্পূর্ণ ওভারল্যাপ
    if left <= start && end <= right {
        return st.tree[node]
    }
    
    // আংশিক ওভারল্যাপ
    mid := (start + end) / 2
    leftSum := st.queryHelper(2*node+1, start, mid, left, right)
    rightSum := st.queryHelper(2*node+2, mid+1, end, left, right)
    
    return leftSum + rightSum
}

// ব্যবহার
// arr := []int{1, 3, 5, 7, 9, 11}
// st := NewSegmentTree(arr)
// fmt.Println(st.Query(1, 3)) // 15
// st.Update(1, 10)
// fmt.Println(st.Query(1, 3)) // 22
```

</details>

---

## 📝 প্র্যাকটিস প্রবলেম

| # | প্রবলেম | ডিফিকাল্টি |
|---|---------|-----------|
| 1 | [Range Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-mutable/) | Medium |
| 2 | [Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) | Hard |
