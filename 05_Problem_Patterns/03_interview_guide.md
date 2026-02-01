# 💼 Interview Preparation Guide

বাংলাদেশ এবং বিদেশের টপ কোম্পানির জন্য ইন্টারভিউ প্রস্তুতি গাইড।

---

## 🎯 Interview Types

### 1. Online Assessment (OA)
- 2-3টি কোডিং প্রবলেম
- 60-90 মিনিট সময়
- Auto-graded

### 2. Phone Screen
- 45-60 মিনিট
- 1-2টি medium প্রবলেম
- Live coding (CoderPad, HackerRank)

### 3. Onsite/Virtual Onsite
- 4-5 রাউন্ড
- Data Structures & Algorithms
- System Design (Senior)
- Behavioral

---

## 📅 3-Month Preparation Plan

### Month 1: Foundation
| Week | Focus | Topics |
|------|-------|--------|
| 1 | Array | Two Pointers, Sliding Window |
| 2 | String | Palindrome, Anagram, Substring |
| 3 | Hash Table | Two Sum, Group Anagrams |
| 4 | Stack/Queue | Valid Parentheses, Next Greater |

### Month 2: Intermediate
| Week | Focus | Topics |
|------|-------|--------|
| 1 | Linked List | Reverse, Merge, Cycle |
| 2 | Tree | Traversals, BST operations |
| 3 | Graph | BFS, DFS, Shortest Path |
| 4 | Recursion | Backtracking, Subsets |

### Month 3: Advanced
| Week | Focus | Topics |
|------|-------|--------|
| 1 | Binary Search | Variations, Rotated Array |
| 2 | DP Easy | Fibonacci, Climbing Stairs |
| 3 | DP Medium | Knapsack, LCS, Coin Change |
| 4 | Mock Interview | Full Practice |

---

## ✅ Company-wise Focus

### FAANG/MAANG
- **Meta (Facebook):** Graph, DP, String
- **Amazon:** Array, Tree, OOP Design
- **Apple:** Array, String, Memory Management
- **Netflix:** System Design, DP
- **Google:** Graph, DP, Bit Manipulation

### Bangladesh
- **Optimizely:** DSA + System Design
- **Kona SL:** DSA + Problem Solving
- **Brain Station 23:** DSA + OOP
- **Chaldal:** Practical DSA
- **bKash:** DSA + System Design

---

## 🔥 Most Asked Problems

### Array (মাস্ট জানতে হবে)

<details>
<summary>🐍 Python</summary>

```python
# ১. Two Sum - O(n) হ্যাশম্যাপ দিয়ে
def two_sum(nums, target):
    seen = {}  # দেখা সংখ্যাগুলো রাখার জন্য
    for i, num in enumerate(nums):
        complement = target - num  # টার্গেট থেকে বিয়োগ
        if complement in seen:
            return [seen[complement], i]  # জোড়া পাওয়া গেছে
        seen[num] = i
    return []

# ২. Maximum Subarray (Kadane's Algorithm)
def max_subarray(nums):
    max_sum = curr_sum = nums[0]  # প্রথম এলিমেন্ট দিয়ে শুরু
    for num in nums[1:]:
        curr_sum = max(num, curr_sum + num)  # বর্তমান যোগফল
        max_sum = max(max_sum, curr_sum)  # সর্বোচ্চ যোগফল আপডেট
    return max_sum

# ৩. Merge Intervals - ওভারল্যাপিং ইন্টারভাল মার্জ করা
def merge(intervals):
    intervals.sort()  # শুরু অনুযায়ী সর্ট
    merged = [intervals[0]]
    for start, end in intervals[1:]:
        if start <= merged[-1][1]:  # ওভারল্যাপ আছে?
            merged[-1][1] = max(merged[-1][1], end)  # মার্জ করো
        else:
            merged.append([start, end])  # নতুন ইন্টারভাল যোগ
    return merged
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::HashMap;

// ১. Two Sum - O(n) হ্যাশম্যাপ দিয়ে
fn two_sum(nums: Vec<i32>, target: i32) -> Vec<i32> {
    let mut seen: HashMap<i32, i32> = HashMap::new(); // দেখা সংখ্যাগুলো রাখার জন্য
    for (i, &num) in nums.iter().enumerate() {
        let complement = target - num; // টার্গেট থেকে বিয়োগ
        if let Some(&j) = seen.get(&complement) {
            return vec![j, i as i32]; // জোড়া পাওয়া গেছে
        }
        seen.insert(num, i as i32);
    }
    vec![]
}

// ২. Maximum Subarray (Kadane's Algorithm)
fn max_subarray(nums: Vec<i32>) -> i32 {
    let mut max_sum = nums[0]; // প্রথম এলিমেন্ট দিয়ে শুরু
    let mut curr_sum = nums[0];
    for &num in nums.iter().skip(1) {
        curr_sum = num.max(curr_sum + num); // বর্তমান যোগফল
        max_sum = max_sum.max(curr_sum); // সর্বোচ্চ যোগফল আপডেট
    }
    max_sum
}

// ৩. Merge Intervals - ওভারল্যাপিং ইন্টারভাল মার্জ করা
fn merge(mut intervals: Vec<Vec<i32>>) -> Vec<Vec<i32>> {
    intervals.sort(); // শুরু অনুযায়ী সর্ট
    let mut merged: Vec<Vec<i32>> = vec![intervals[0].clone()];
    for interval in intervals.iter().skip(1) {
        let last = merged.last_mut().unwrap();
        if interval[0] <= last[1] { // ওভারল্যাপ আছে?
            last[1] = last[1].max(interval[1]); // মার্জ করো
        } else {
            merged.push(interval.clone()); // নতুন ইন্টারভাল যোগ
        }
    }
    merged
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// ১. Two Sum - O(n) হ্যাশম্যাপ দিয়ে
func twoSum(nums []int, target int) []int {
    seen := make(map[int]int) // দেখা সংখ্যাগুলো রাখার জন্য
    for i, num := range nums {
        complement := target - num // টার্গেট থেকে বিয়োগ
        if j, ok := seen[complement]; ok {
            return []int{j, i} // জোড়া পাওয়া গেছে
        }
        seen[num] = i
    }
    return []int{}
}

// ২. Maximum Subarray (Kadane's Algorithm)
func maxSubarray(nums []int) int {
    maxSum := nums[0] // প্রথম এলিমেন্ট দিয়ে শুরু
    currSum := nums[0]
    for _, num := range nums[1:] {
        currSum = max(num, currSum+num) // বর্তমান যোগফল
        maxSum = max(maxSum, currSum)   // সর্বোচ্চ যোগফল আপডেট
    }
    return maxSum
}

// ৩. Merge Intervals - ওভারল্যাপিং ইন্টারভাল মার্জ করা
func merge(intervals [][]int) [][]int {
    sort.Slice(intervals, func(i, j int) bool {
        return intervals[i][0] < intervals[j][0] // শুরু অনুযায়ী সর্ট
    })
    merged := [][]int{intervals[0]}
    for _, interval := range intervals[1:] {
        last := merged[len(merged)-1]
        if interval[0] <= last[1] { // ওভারল্যাপ আছে?
            last[1] = max(last[1], interval[1]) // মার্জ করো
        } else {
            merged = append(merged, interval) // নতুন ইন্টারভাল যোগ
        }
    }
    return merged
}
```

</details>

### Linked List

<details>
<summary>🐍 Python</summary>

```python
# লিংকড লিস্ট উল্টানো (Reverse)
def reverse(head):
    prev = None  # আগের নোড
    while head:
        nxt = head.next  # পরের নোড সেভ করো
        head.next = prev  # পয়েন্টার উল্টাও
        prev = head  # prev এগিয়ে যাও
        head = nxt  # head এগিয়ে যাও
    return prev

# সাইকেল ডিটেক্ট করা (Floyd's Algorithm)
def has_cycle(head):
    slow = fast = head  # দুইটা পয়েন্টার
    while fast and fast.next:
        slow, fast = slow.next, fast.next.next  # slow ১ স্টেপ, fast ২ স্টেপ
        if slow == fast:
            return True  # সাইকেল আছে
    return False
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// লিংকড লিস্ট নোড স্ট্রাকচার
#[derive(Debug)]
struct ListNode {
    val: i32,
    next: Option<Box<ListNode>>,
}

// লিংকড লিস্ট উল্টানো (Reverse)
fn reverse(head: Option<Box<ListNode>>) -> Option<Box<ListNode>> {
    let mut prev = None; // আগের নোড
    let mut curr = head;
    while let Some(mut node) = curr {
        let nxt = node.next.take(); // পরের নোড সেভ করো
        node.next = prev; // পয়েন্টার উল্টাও
        prev = Some(node); // prev এগিয়ে যাও
        curr = nxt; // curr এগিয়ে যাও
    }
    prev
}

// সাইকেল ডিটেক্ট করা (Raw pointer দিয়ে)
// নোট: Rust এ সাইকেল ডিটেকশন জটিল কারণ ownership rules
fn has_cycle(head: &Option<Box<ListNode>>) -> bool {
    // Rust এর ownership এ এটা সাধারণত HashMap দিয়ে করা হয়
    // অথবা unsafe raw pointer ব্যবহার করে
    false // সিম্পলিফাইড
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// লিংকড লিস্ট নোড স্ট্রাকচার
type ListNode struct {
    Val  int
    Next *ListNode
}

// লিংকড লিস্ট উল্টানো (Reverse)
func reverse(head *ListNode) *ListNode {
    var prev *ListNode = nil // আগের নোড
    for head != nil {
        nxt := head.Next  // পরের নোড সেভ করো
        head.Next = prev  // পয়েন্টার উল্টাও
        prev = head       // prev এগিয়ে যাও
        head = nxt        // head এগিয়ে যাও
    }
    return prev
}

// সাইকেল ডিটেক্ট করা (Floyd's Algorithm)
func hasCycle(head *ListNode) bool {
    slow, fast := head, head // দুইটা পয়েন্টার
    for fast != nil && fast.Next != nil {
        slow = slow.Next      // slow ১ স্টেপ
        fast = fast.Next.Next // fast ২ স্টেপ
        if slow == fast {
            return true // সাইকেল আছে
        }
    }
    return false
}
```

</details>

### Tree

<details>
<summary>🐍 Python</summary>

```python
from collections import deque

# লেভেল অর্ডার ট্রাভার্সাল (BFS দিয়ে)
def level_order(root):
    if not root: return []  # খালি ট্রি
    result, q = [], deque([root])  # রেজাল্ট এবং কিউ
    while q:
        level = []  # বর্তমান লেভেলের নোডগুলো
        for _ in range(len(q)):
            node = q.popleft()  # কিউ থেকে বের করো
            level.append(node.val)
            if node.left: q.append(node.left)    # বাম সন্তান যোগ
            if node.right: q.append(node.right)  # ডান সন্তান যোগ
        result.append(level)
    return result

# বৈধ BST কিনা যাচাই করা
def is_valid_bst(root, lo=float('-inf'), hi=float('inf')):
    if not root: return True  # খালি ট্রি সবসময় বৈধ
    if not (lo < root.val < hi): return False  # সীমার বাইরে
    # বাম সাবট্রি এবং ডান সাবট্রি চেক করো
    return is_valid_bst(root.left, lo, root.val) and \
           is_valid_bst(root.right, root.val, hi)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::rc::Rc;
use std::cell::RefCell;
use std::collections::VecDeque;

// ট্রি নোড স্ট্রাকচার
#[derive(Debug)]
struct TreeNode {
    val: i32,
    left: Option<Rc<RefCell<TreeNode>>>,
    right: Option<Rc<RefCell<TreeNode>>>,
}

// লেভেল অর্ডার ট্রাভার্সাল (BFS দিয়ে)
fn level_order(root: Option<Rc<RefCell<TreeNode>>>) -> Vec<Vec<i32>> {
    let mut result = Vec::new();
    if root.is_none() { return result; } // খালি ট্রি
    
    let mut queue = VecDeque::new();
    queue.push_back(root.unwrap());
    
    while !queue.is_empty() {
        let mut level = Vec::new(); // বর্তমান লেভেলের নোডগুলো
        let size = queue.len();
        for _ in 0..size {
            let node = queue.pop_front().unwrap();
            let node_ref = node.borrow();
            level.push(node_ref.val);
            if let Some(ref left) = node_ref.left { // বাম সন্তান যোগ
                queue.push_back(Rc::clone(left));
            }
            if let Some(ref right) = node_ref.right { // ডান সন্তান যোগ
                queue.push_back(Rc::clone(right));
            }
        }
        result.push(level);
    }
    result
}

// বৈধ BST কিনা যাচাই করা
fn is_valid_bst(root: &Option<Rc<RefCell<TreeNode>>>, lo: i64, hi: i64) -> bool {
    match root {
        None => true, // খালি ট্রি সবসময় বৈধ
        Some(node) => {
            let node_ref = node.borrow();
            let val = node_ref.val as i64;
            if val <= lo || val >= hi { return false; } // সীমার বাইরে
            // বাম এবং ডান সাবট্রি চেক করো
            is_valid_bst(&node_ref.left, lo, val) && 
            is_valid_bst(&node_ref.right, val, hi)
        }
    }
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
import "math"

// ট্রি নোড স্ট্রাকচার
type TreeNode struct {
    Val   int
    Left  *TreeNode
    Right *TreeNode
}

// লেভেল অর্ডার ট্রাভার্সাল (BFS দিয়ে)
func levelOrder(root *TreeNode) [][]int {
    if root == nil { return [][]int{} } // খালি ট্রি
    
    result := [][]int{}
    queue := []*TreeNode{root} // কিউ হিসেবে slice
    
    for len(queue) > 0 {
        level := []int{} // বর্তমান লেভেলের নোডগুলো
        size := len(queue)
        for i := 0; i < size; i++ {
            node := queue[0]
            queue = queue[1:] // কিউ থেকে বের করো
            level = append(level, node.Val)
            if node.Left != nil { queue = append(queue, node.Left) }   // বাম সন্তান যোগ
            if node.Right != nil { queue = append(queue, node.Right) } // ডান সন্তান যোগ
        }
        result = append(result, level)
    }
    return result
}

// বৈধ BST কিনা যাচাই করা
func isValidBST(root *TreeNode) bool {
    return validate(root, math.MinInt64, math.MaxInt64)
}

func validate(node *TreeNode, lo, hi int) bool {
    if node == nil { return true } // খালি ট্রি সবসময় বৈধ
    if node.Val <= lo || node.Val >= hi { return false } // সীমার বাইরে
    // বাম এবং ডান সাবট্রি চেক করো
    return validate(node.Left, lo, node.Val) && validate(node.Right, node.Val, hi)
}
```

</details>

### Graph

<details>
<summary>🐍 Python</summary>

```python
# দ্বীপের সংখ্যা বের করা (Number of Islands)
def num_islands(grid):
    if not grid: return 0  # খালি গ্রিড
    
    def dfs(r, c):
        # সীমার বাইরে বা পানি হলে ফিরে যাও
        if r < 0 or r >= len(grid) or c < 0 or c >= len(grid[0]):
            return
        if grid[r][c] != '1': return  # জমি না হলে
        grid[r][c] = '0'  # ভিজিট করা হয়েছে মার্ক করো
        # চার দিকে যাও (উপর, নিচ, ডান, বাম)
        dfs(r+1, c); dfs(r-1, c); dfs(r, c+1); dfs(r, c-1)
    
    count = 0
    for r in range(len(grid)):
        for c in range(len(grid[0])):
            if grid[r][c] == '1':  # নতুন দ্বীপ পাওয়া গেছে
                dfs(r, c)
                count += 1
    return count
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// দ্বীপের সংখ্যা বের করা (Number of Islands)
fn num_islands(grid: &mut Vec<Vec<char>>) -> i32 {
    if grid.is_empty() { return 0; } // খালি গ্রিড
    
    let rows = grid.len();
    let cols = grid[0].len();
    let mut count = 0;
    
    for r in 0..rows {
        for c in 0..cols {
            if grid[r][c] == '1' { // নতুন দ্বীপ পাওয়া গেছে
                dfs(grid, r as i32, c as i32);
                count += 1;
            }
        }
    }
    count
}

fn dfs(grid: &mut Vec<Vec<char>>, r: i32, c: i32) {
    let rows = grid.len() as i32;
    let cols = grid[0].len() as i32;
    
    // সীমার বাইরে বা পানি হলে ফিরে যাও
    if r < 0 || r >= rows || c < 0 || c >= cols {
        return;
    }
    if grid[r as usize][c as usize] != '1' { return; } // জমি না হলে
    
    grid[r as usize][c as usize] = '0'; // ভিজিট করা হয়েছে মার্ক করো
    // চার দিকে যাও (উপর, নিচ, ডান, বাম)
    dfs(grid, r + 1, c);
    dfs(grid, r - 1, c);
    dfs(grid, r, c + 1);
    dfs(grid, r, c - 1);
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// দ্বীপের সংখ্যা বের করা (Number of Islands)
func numIslands(grid [][]byte) int {
    if len(grid) == 0 { return 0 } // খালি গ্রিড
    
    count := 0
    for r := 0; r < len(grid); r++ {
        for c := 0; c < len(grid[0]); c++ {
            if grid[r][c] == '1' { // নতুন দ্বীপ পাওয়া গেছে
                dfs(grid, r, c)
                count++
            }
        }
    }
    return count
}

func dfs(grid [][]byte, r, c int) {
    // সীমার বাইরে বা পানি হলে ফিরে যাও
    if r < 0 || r >= len(grid) || c < 0 || c >= len(grid[0]) {
        return
    }
    if grid[r][c] != '1' { return } // জমি না হলে
    
    grid[r][c] = '0' // ভিজিট করা হয়েছে মার্ক করো
    // চার দিকে যাও (উপর, নিচ, ডান, বাম)
    dfs(grid, r+1, c)
    dfs(grid, r-1, c)
    dfs(grid, r, c+1)
    dfs(grid, r, c-1)
}
```

</details>

### Dynamic Programming

<details>
<summary>🐍 Python</summary>

```python
# সিঁড়ি বেয়ে ওঠা (Climbing Stairs)
# n তম সিঁড়িতে কতভাবে পৌঁছানো যায়?
def climb_stairs(n):
    if n <= 2: return n  # বেস কেস
    a, b = 1, 2  # প্রথম দুই ধাপ
    for _ in range(3, n + 1):
        a, b = b, a + b  # ফিবোনাচ্চি প্যাটার্ন
    return b

# কয়েন চেঞ্জ - minimum কয়েন দিয়ে amount বানাও
def coin_change(coins, amount):
    # dp[i] = i টাকা বানাতে minimum কয়েন লাগবে
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0  # ০ টাকা বানাতে কোন কয়েন লাগে না
    
    for coin in coins:
        for i in range(coin, amount + 1):
            # এই কয়েন নিলে কম লাগবে কিনা চেক করো
            dp[i] = min(dp[i], dp[i - coin] + 1)
    
    # যদি সম্ভব না হয় -১ রিটার্ন করো
    return dp[amount] if dp[amount] != float('inf') else -1
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// সিঁড়ি বেয়ে ওঠা (Climbing Stairs)
// n তম সিঁড়িতে কতভাবে পৌঁছানো যায়?
fn climb_stairs(n: i32) -> i32 {
    if n <= 2 { return n; } // বেস কেস
    let (mut a, mut b) = (1, 2); // প্রথম দুই ধাপ
    for _ in 3..=n {
        let temp = a + b; // ফিবোনাচ্চি প্যাটার্ন
        a = b;
        b = temp;
    }
    b
}

// কয়েন চেঞ্জ - minimum কয়েন দিয়ে amount বানাও
fn coin_change(coins: Vec<i32>, amount: i32) -> i32 {
    let amount = amount as usize;
    // dp[i] = i টাকা বানাতে minimum কয়েন লাগবে
    let mut dp = vec![i32::MAX; amount + 1];
    dp[0] = 0; // ০ টাকা বানাতে কোন কয়েন লাগে না
    
    for &coin in &coins {
        let coin = coin as usize;
        for i in coin..=amount {
            if dp[i - coin] != i32::MAX {
                // এই কয়েন নিলে কম লাগবে কিনা চেক করো
                dp[i] = dp[i].min(dp[i - coin] + 1);
            }
        }
    }
    
    // যদি সম্ভব না হয় -১ রিটার্ন করো
    if dp[amount] == i32::MAX { -1 } else { dp[amount] }
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
import "math"

// সিঁড়ি বেয়ে ওঠা (Climbing Stairs)
// n তম সিঁড়িতে কতভাবে পৌঁছানো যায়?
func climbStairs(n int) int {
    if n <= 2 { return n } // বেস কেস
    a, b := 1, 2 // প্রথম দুই ধাপ
    for i := 3; i <= n; i++ {
        a, b = b, a+b // ফিবোনাচ্চি প্যাটার্ন
    }
    return b
}

// কয়েন চেঞ্জ - minimum কয়েন দিয়ে amount বানাও
func coinChange(coins []int, amount int) int {
    // dp[i] = i টাকা বানাতে minimum কয়েন লাগবে
    dp := make([]int, amount+1)
    for i := range dp {
        dp[i] = math.MaxInt32
    }
    dp[0] = 0 // ০ টাকা বানাতে কোন কয়েন লাগে না
    
    for _, coin := range coins {
        for i := coin; i <= amount; i++ {
            if dp[i-coin] != math.MaxInt32 {
                // এই কয়েন নিলে কম লাগবে কিনা চেক করো
                dp[i] = min(dp[i], dp[i-coin]+1)
            }
        }
    }
    
    // যদি সম্ভব না হয় -১ রিটার্ন করো
    if dp[amount] == math.MaxInt32 {
        return -1
    }
    return dp[amount]
}
```

</details>

---

## 💡 Interview Tips

### Before Interview
- ✅ পর্যাপ্ত ঘুম নিন
- ✅ স্থিতিশীল ইন্টারনেট নিশ্চিত করুন
- ✅ Quiet environment
- ✅ পানি পাশে রাখুন

### During Interview
1. **প্রবলেম ভালোভাবে পড়ুন**
2. **Clarifying questions করুন**
3. **Examples দিয়ে বুঝুন**
4. **Approach explain করুন**
5. **Code লেখা শুরু করুন**
6. **Test cases দিয়ে verify করুন**

### Communication Template
```
"Let me make sure I understand the problem correctly..."
"So we need to find..."
"A brute force approach would be..."
"But we can optimize by..."
"The time complexity is O(...) because..."
"Let me trace through an example..."
```

---

## 📚 Resources

### Practice Platforms
- [LeetCode](https://leetcode.com) - Best for interview prep
- [HackerRank](https://hackerrank.com) - Skill assessment
- [Codeforces](https://codeforces.com) - CP practice

### Mock Interview
- [Pramp](https://pramp.com) - Free peer mock
- [Interviewing.io](https://interviewing.io) - Anonymous practice

---

## 🎯 Daily Schedule (During Prep)

| Time | Activity |
|------|----------|
| Morning (1-2 hrs) | নতুন টপিক শেখা |
| Afternoon (2-3 hrs) | প্রবলেম সলভ |
| Evening (1 hr) | রিভিশন ও Discussion |

**প্রতিদিন কমপক্ষে 3-5 টা প্রবলেম সলভ করুন!**
