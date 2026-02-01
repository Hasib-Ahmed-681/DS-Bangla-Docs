# 🎯 Common Problem Patterns

ইন্টারভিউতে বারবার আসা প্রবলেম প্যাটার্ন গুলো।

---

## 1️⃣ Sliding Window

**কখন:** Subarray/substring with condition

<details>
<summary>🐍 Python</summary>

```python
def max_sum_subarray(arr, k):
    """Fixed size window - নির্দিষ্ট সাইজের window"""
    window_sum = sum(arr[:k])  # প্রথম window
    max_sum = window_sum
    
    for i in range(k, len(arr)):
        # নতুন এলিমেন্ট যোগ, পুরাতন বাদ
        window_sum += arr[i] - arr[i - k]
        max_sum = max(max_sum, window_sum)
    
    return max_sum

def longest_substring_k_distinct(s, k):
    """Variable size window - পরিবর্তনশীল সাইজ"""
    from collections import defaultdict
    
    char_count = defaultdict(int)
    left = 0
    max_len = 0
    
    for right, char in enumerate(s):
        char_count[char] += 1  # ডান দিকে expand
        
        while len(char_count) > k:  # k এর বেশি distinct হলে shrink
            char_count[s[left]] -= 1
            if char_count[s[left]] == 0:
                del char_count[s[left]]
            left += 1
        
        max_len = max(max_len, right - left + 1)
    
    return max_len
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::HashMap;

// Fixed size window - নির্দিষ্ট সাইজের window
fn max_sum_subarray(arr: &[i32], k: usize) -> i32 {
    let mut window_sum: i32 = arr[..k].iter().sum(); // প্রথম window
    let mut max_sum = window_sum;
    
    for i in k..arr.len() {
        // নতুন এলিমেন্ট যোগ, পুরাতন বাদ
        window_sum += arr[i] - arr[i - k];
        max_sum = max_sum.max(window_sum);
    }
    
    max_sum
}

// Variable size window - পরিবর্তনশীল সাইজ
fn longest_substring_k_distinct(s: &str, k: usize) -> usize {
    let mut char_count: HashMap<char, usize> = HashMap::new();
    let chars: Vec<char> = s.chars().collect();
    let mut left = 0;
    let mut max_len = 0;
    
    for right in 0..chars.len() {
        *char_count.entry(chars[right]).or_insert(0) += 1; // ডান দিকে expand
        
        while char_count.len() > k { // k এর বেশি distinct হলে shrink
            let entry = char_count.get_mut(&chars[left]).unwrap();
            *entry -= 1;
            if *entry == 0 {
                char_count.remove(&chars[left]);
            }
            left += 1;
        }
        
        max_len = max_len.max(right - left + 1);
    }
    
    max_len
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// Fixed size window - নির্দিষ্ট সাইজের window
func maxSumSubarray(arr []int, k int) int {
    windowSum := 0
    for i := 0; i < k; i++ {
        windowSum += arr[i] // প্রথম window
    }
    maxSum := windowSum
    
    for i := k; i < len(arr); i++ {
        // নতুন এলিমেন্ট যোগ, পুরাতন বাদ
        windowSum += arr[i] - arr[i-k]
        if windowSum > maxSum {
            maxSum = windowSum
        }
    }
    
    return maxSum
}

// Variable size window - পরিবর্তনশীল সাইজ
func longestSubstringKDistinct(s string, k int) int {
    charCount := make(map[byte]int)
    left := 0
    maxLen := 0
    
    for right := 0; right < len(s); right++ {
        charCount[s[right]]++ // ডান দিকে expand
        
        for len(charCount) > k { // k এর বেশি distinct হলে shrink
            charCount[s[left]]--
            if charCount[s[left]] == 0 {
                delete(charCount, s[left])
            }
            left++
        }
        
        if right-left+1 > maxLen {
            maxLen = right - left + 1
        }
    }
    
    return maxLen
}
```

</details>

---

## 2️⃣ Two Pointers

**কখন:** Sorted array, pairs finding

<details>
<summary>🐍 Python</summary>

```python
def pair_with_target_sum(arr, target):
    """সর্টেড অ্যারেতে target যোগফলের জোড়া খোঁজা"""
    left, right = 0, len(arr) - 1
    
    while left < right:
        curr_sum = arr[left] + arr[right]
        if curr_sum == target:
            return [left, right]  # পাওয়া গেছে!
        elif curr_sum < target:
            left += 1   # বড় সংখ্যা দরকার
        else:
            right -= 1  # ছোট সংখ্যা দরকার
    
    return [-1, -1]  # না পাওয়া গেলে
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// সর্টেড অ্যারেতে target যোগফলের জোড়া খোঁজা
fn pair_with_target_sum(arr: &[i32], target: i32) -> [i32; 2] {
    let mut left = 0i32;
    let mut right = arr.len() as i32 - 1;
    
    while left < right {
        let curr_sum = arr[left as usize] + arr[right as usize];
        if curr_sum == target {
            return [left, right]; // পাওয়া গেছে!
        } else if curr_sum < target {
            left += 1;  // বড় সংখ্যা দরকার
        } else {
            right -= 1; // ছোট সংখ্যা দরকার
        }
    }
    
    [-1, -1] // না পাওয়া গেলে
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// সর্টেড অ্যারেতে target যোগফলের জোড়া খোঁজা
func pairWithTargetSum(arr []int, target int) []int {
    left, right := 0, len(arr)-1
    
    for left < right {
        currSum := arr[left] + arr[right]
        if currSum == target {
            return []int{left, right} // পাওয়া গেছে!
        } else if currSum < target {
            left++  // বড় সংখ্যা দরকার
        } else {
            right-- // ছোট সংখ্যা দরকার
        }
    }
    
    return []int{-1, -1} // না পাওয়া গেলে
}
```

</details>

---

## 3️⃣ Fast & Slow Pointers

**কখন:** Cycle detection, middle finding

<details>
<summary>🐍 Python</summary>

```python
def has_cycle(head):
    """লিঙ্কড লিস্টে সাইকেল আছে কিনা চেক"""
    slow = fast = head
    while fast and fast.next:
        slow = slow.next       # এক ধাপ
        fast = fast.next.next  # দুই ধাপ
        if slow == fast:
            return True  # সাইকেল আছে!
    return False

def find_middle(head):
    """মাঝের নোড খোঁজা"""
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    return slow  # slow = middle
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::rc::Rc;
use std::cell::RefCell;

type Link = Option<Rc<RefCell<ListNode>>>;

struct ListNode {
    val: i32,
    next: Link,
}

// লিঙ্কড লিস্টে সাইকেল আছে কিনা চেক
fn has_cycle(head: &Link) -> bool {
    let mut slow = head.clone();
    let mut fast = head.clone();
    
    while let Some(f) = fast.clone() {
        let f_borrow = f.borrow();
        if let Some(next) = &f_borrow.next {
            slow = slow.and_then(|n| n.borrow().next.clone()); // এক ধাপ
            fast = next.borrow().next.clone(); // দুই ধাপ
            
            // একই জায়গায় মিললে সাইকেল আছে
            if let (Some(s), Some(f)) = (&slow, &fast) {
                if Rc::ptr_eq(s, f) {
                    return true;
                }
            }
        } else {
            break;
        }
    }
    false
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
type ListNode struct {
    Val  int
    Next *ListNode
}

// লিঙ্কড লিস্টে সাইকেল আছে কিনা চেক
func hasCycle(head *ListNode) bool {
    slow, fast := head, head
    for fast != nil && fast.Next != nil {
        slow = slow.Next      // এক ধাপ
        fast = fast.Next.Next // দুই ধাপ
        if slow == fast {
            return true // সাইকেল আছে!
        }
    }
    return false
}

// মাঝের নোড খোঁজা
func findMiddle(head *ListNode) *ListNode {
    slow, fast := head, head
    for fast != nil && fast.Next != nil {
        slow = slow.Next
        fast = fast.Next.Next
    }
    return slow // slow = middle
}
```

</details>

---

## 4️⃣ Merge Intervals

**কখন:** Overlapping intervals

<details>
<summary>🐍 Python</summary>

```python
def merge_intervals(intervals):
    """ওভারল্যাপিং ইন্টারভাল মার্জ করা"""
    intervals.sort()  # শুরু অনুযায়ী সর্ট
    merged = [intervals[0]]
    
    for start, end in intervals[1:]:
        if start <= merged[-1][1]:  # ওভারল্যাপ করলে
            merged[-1][1] = max(merged[-1][1], end)  # end বাড়াও
        else:
            merged.append([start, end])  # নতুন ইন্টারভাল
    
    return merged
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// ওভারল্যাপিং ইন্টারভাল মার্জ করা
fn merge_intervals(mut intervals: Vec<Vec<i32>>) -> Vec<Vec<i32>> {
    intervals.sort(); // শুরু অনুযায়ী সর্ট
    let mut merged: Vec<Vec<i32>> = vec![intervals[0].clone()];
    
    for interval in intervals.iter().skip(1) {
        let last = merged.last_mut().unwrap();
        if interval[0] <= last[1] { // ওভারল্যাপ করলে
            last[1] = last[1].max(interval[1]); // end বাড়াও
        } else {
            merged.push(interval.clone()); // নতুন ইন্টারভাল
        }
    }
    
    merged
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
import "sort"

// ওভারল্যাপিং ইন্টারভাল মার্জ করা
func mergeIntervals(intervals [][]int) [][]int {
    // শুরু অনুযায়ী সর্ট
    sort.Slice(intervals, func(i, j int) bool {
        return intervals[i][0] < intervals[j][0]
    })
    
    merged := [][]int{intervals[0]}
    
    for _, interval := range intervals[1:] {
        last := merged[len(merged)-1]
        if interval[0] <= last[1] { // ওভারল্যাপ করলে
            if interval[1] > last[1] {
                merged[len(merged)-1][1] = interval[1] // end বাড়াও
            }
        } else {
            merged = append(merged, interval) // নতুন ইন্টারভাল
        }
    }
    
    return merged
}
```

</details>

---

## 5️⃣ Cyclic Sort

**কখন:** Numbers in range [1, n]

<details>
<summary>🐍 Python</summary>

```python
def find_missing_number(nums):
    """nums contains [0, n] with one missing
    প্রতিটি সংখ্যা তার সঠিক জায়গায় বসাও"""
    i = 0
    while i < len(nums):
        j = nums[i]  # এই সংখ্যা যেখানে থাকা উচিত
        if j < len(nums) and nums[i] != nums[j]:
            nums[i], nums[j] = nums[j], nums[i]  # সঠিক জায়গায় swap
        else:
            i += 1
    
    # কোন index-এ ভুল সংখ্যা আছে?
    for i in range(len(nums)):
        if nums[i] != i:
            return i  # এই সংখ্যা missing
    
    return len(nums)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// nums contains [0, n] with one missing
// প্রতিটি সংখ্যা তার সঠিক জায়গায় বসাও
fn find_missing_number(nums: &mut Vec<i32>) -> i32 {
    let n = nums.len();
    let mut i = 0;
    
    while i < n {
        let j = nums[i] as usize;
        // এই সংখ্যা যেখানে থাকা উচিত
        if j < n && nums[i] != nums[j] {
            nums.swap(i, j); // সঠিক জায়গায় swap
        } else {
            i += 1;
        }
    }
    
    // কোন index-এ ভুল সংখ্যা আছে?
    for i in 0..n {
        if nums[i] != i as i32 {
            return i as i32; // এই সংখ্যা missing
        }
    }
    
    n as i32
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// nums contains [0, n] with one missing
// প্রতিটি সংখ্যা তার সঠিক জায়গায় বসাও
func findMissingNumber(nums []int) int {
    i := 0
    for i < len(nums) {
        j := nums[i] // এই সংখ্যা যেখানে থাকা উচিত
        if j < len(nums) && nums[i] != nums[j] {
            nums[i], nums[j] = nums[j], nums[i] // সঠিক জায়গায় swap
        } else {
            i++
        }
    }
    
    // কোন index-এ ভুল সংখ্যা আছে?
    for i := 0; i < len(nums); i++ {
        if nums[i] != i {
            return i // এই সংখ্যা missing
        }
    }
    
    return len(nums)
}
```

</details>

---

## 6️⃣ In-place Reversal of Linked List

<details>
<summary>🐍 Python</summary>

```python
def reverse_list(head):
    """লিঙ্কড লিস্ট উল্টানো - O(1) space"""
    prev = None
    current = head
    
    while current:
        next_node = current.next  # পরের নোড সংরক্ষণ
        current.next = prev       # লিংক উল্টানো
        prev = current            # prev এগিয়ে নাও
        current = next_node       # current এগিয়ে নাও
    
    return prev  # নতুন head
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
type Link = Option<Box<ListNode>>;

struct ListNode {
    val: i32,
    next: Link,
}

// লিঙ্কড লিস্ট উল্টানো - O(1) space
fn reverse_list(head: Link) -> Link {
    let mut prev: Link = None;
    let mut current = head;
    
    while let Some(mut node) = current {
        let next_node = node.next.take(); // পরের নোড সংরক্ষণ
        node.next = prev;                  // লিংক উল্টানো
        prev = Some(node);                 // prev এগিয়ে নাও
        current = next_node;               // current এগিয়ে নাও
    }
    
    prev // নতুন head
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
type ListNode struct {
    Val  int
    Next *ListNode
}

// লিঙ্কড লিস্ট উল্টানো - O(1) space
func reverseList(head *ListNode) *ListNode {
    var prev *ListNode = nil
    current := head
    
    for current != nil {
        nextNode := current.Next // পরের নোড সংরক্ষণ
        current.Next = prev      // লিংক উল্টানো
        prev = current           // prev এগিয়ে নাও
        current = nextNode       // current এগিয়ে নাও
    }
    
    return prev // নতুন head
}
```

</details>

---

## 7️⃣ BFS for Tree/Graph

<details>
<summary>🐍 Python</summary>

```python
def level_order(root):
    """ট্রি-এর level order traversal (BFS)"""
    from collections import deque
    
    if not root:
        return []
    
    result = []
    queue = deque([root])  # queue দিয়ে BFS
    
    while queue:
        level = []
        for _ in range(len(queue)):  # বর্তমান level-এর সব নোড
            node = queue.popleft()
            level.append(node.val)
            if node.left:
                queue.append(node.left)   # বাম child যোগ
            if node.right:
                queue.append(node.right)  # ডান child যোগ
        result.append(level)
    
    return result
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::VecDeque;
use std::rc::Rc;
use std::cell::RefCell;

type TreeLink = Option<Rc<RefCell<TreeNode>>>;

struct TreeNode {
    val: i32,
    left: TreeLink,
    right: TreeLink,
}

// ট্রি-এর level order traversal (BFS)
fn level_order(root: TreeLink) -> Vec<Vec<i32>> {
    let mut result = Vec::new();
    if root.is_none() {
        return result;
    }
    
    let mut queue = VecDeque::new(); // queue দিয়ে BFS
    queue.push_back(root.unwrap());
    
    while !queue.is_empty() {
        let mut level = Vec::new();
        let level_size = queue.len();
        
        for _ in 0..level_size { // বর্তমান level-এর সব নোড
            let node = queue.pop_front().unwrap();
            let node_borrow = node.borrow();
            level.push(node_borrow.val);
            
            if let Some(left) = &node_borrow.left {
                queue.push_back(left.clone()); // বাম child যোগ
            }
            if let Some(right) = &node_borrow.right {
                queue.push_back(right.clone()); // ডান child যোগ
            }
        }
        result.push(level);
    }
    
    result
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
type TreeNode struct {
    Val   int
    Left  *TreeNode
    Right *TreeNode
}

// ট্রি-এর level order traversal (BFS)
func levelOrder(root *TreeNode) [][]int {
    if root == nil {
        return [][]int{}
    }
    
    result := [][]int{}
    queue := []*TreeNode{root} // queue দিয়ে BFS
    
    for len(queue) > 0 {
        level := []int{}
        levelSize := len(queue)
        
        for i := 0; i < levelSize; i++ { // বর্তমান level-এর সব নোড
            node := queue[0]
            queue = queue[1:]
            level = append(level, node.Val)
            
            if node.Left != nil {
                queue = append(queue, node.Left) // বাম child যোগ
            }
            if node.Right != nil {
                queue = append(queue, node.Right) // ডান child যোগ
            }
        }
        result = append(result, level)
    }
    
    return result
}
```

</details>

---

## 8️⃣ DFS for Tree/Graph

<details>
<summary>🐍 Python</summary>

```python
def all_paths(root):
    """সব root-to-leaf paths খোঁজা (DFS)"""
    result = []
    
    def dfs(node, path):
        if not node:
            return
        
        path.append(node.val)  # বর্তমান নোড যোগ
        
        if not node.left and not node.right:
            result.append(path[:])  # leaf! path সেভ করো
        else:
            dfs(node.left, path)    # বামে যাও
            dfs(node.right, path)   # ডানে যাও
        
        path.pop()  # backtrack - ফিরে আসার সময় বাদ দাও
    
    dfs(root, [])
    return result
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::rc::Rc;
use std::cell::RefCell;

type TreeLink = Option<Rc<RefCell<TreeNode>>>;

struct TreeNode {
    val: i32,
    left: TreeLink,
    right: TreeLink,
}

// সব root-to-leaf paths খোঁজা (DFS)
fn all_paths(root: TreeLink) -> Vec<Vec<i32>> {
    let mut result = Vec::new();
    
    fn dfs(node: &TreeLink, path: &mut Vec<i32>, result: &mut Vec<Vec<i32>>) {
        if let Some(n) = node {
            let n_borrow = n.borrow();
            path.push(n_borrow.val); // বর্তমান নোড যোগ
            
            if n_borrow.left.is_none() && n_borrow.right.is_none() {
                result.push(path.clone()); // leaf! path সেভ করো
            } else {
                dfs(&n_borrow.left, path, result);  // বামে যাও
                dfs(&n_borrow.right, path, result); // ডানে যাও
            }
            
            path.pop(); // backtrack - ফিরে আসার সময় বাদ দাও
        }
    }
    
    dfs(&root, &mut Vec::new(), &mut result);
    result
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
type TreeNode struct {
    Val   int
    Left  *TreeNode
    Right *TreeNode
}

// সব root-to-leaf paths খোঁজা (DFS)
func allPaths(root *TreeNode) [][]int {
    result := [][]int{}
    
    var dfs func(node *TreeNode, path []int)
    dfs = func(node *TreeNode, path []int) {
        if node == nil {
            return
        }
        
        path = append(path, node.Val) // বর্তমান নোড যোগ
        
        if node.Left == nil && node.Right == nil {
            // leaf! path সেভ করো
            pathCopy := make([]int, len(path))
            copy(pathCopy, path)
            result = append(result, pathCopy)
        } else {
            dfs(node.Left, path)  // বামে যাও
            dfs(node.Right, path) // ডানে যাও
        }
        // Go তে slice copy হয়, তাই explicit pop দরকার নেই
    }
    
    dfs(root, []int{})
    return result
}
```

</details>

---

## 9️⃣ Binary Search Variations

<details>
<summary>🐍 Python</summary>

```python
# প্রথম occurrence খোঁজা
def first_occurrence(arr, target):
    """target এর প্রথম position"""
    left, right = 0, len(arr) - 1
    result = -1
    
    while left <= right:
        mid = (left + right) // 2
        if arr[mid] == target:
            result = mid      # পাওয়া গেছে, কিন্তু আরো বামে থাকতে পারে
            right = mid - 1   # বামে খোঁজা চালিয়ে যাও
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    
    return result

# Ceiling খোঁজা (smallest >= target)
def ceiling(arr, target):
    """target এর সমান বা বড় সবচেয়ে ছোট সংখ্যা"""
    left, right = 0, len(arr) - 1
    
    while left <= right:
        mid = (left + right) // 2
        if arr[mid] < target:
            left = mid + 1   # target ডানে আছে
        else:
            right = mid - 1  # এটা হতে পারে, বামে দেখি
    
    return left if left < len(arr) else -1
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// প্রথম occurrence খোঁজা
fn first_occurrence(arr: &[i32], target: i32) -> i32 {
    let mut left = 0i32;
    let mut right = arr.len() as i32 - 1;
    let mut result = -1;
    
    while left <= right {
        let mid = (left + right) / 2;
        if arr[mid as usize] == target {
            result = mid;     // পাওয়া গেছে, কিন্তু আরো বামে থাকতে পারে
            right = mid - 1;  // বামে খোঁজা চালিয়ে যাও
        } else if arr[mid as usize] < target {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    
    result
}

// Ceiling খোঁজা (smallest >= target)
fn ceiling(arr: &[i32], target: i32) -> i32 {
    let mut left = 0i32;
    let mut right = arr.len() as i32 - 1;
    
    while left <= right {
        let mid = (left + right) / 2;
        if arr[mid as usize] < target {
            left = mid + 1;  // target ডানে আছে
        } else {
            right = mid - 1; // এটা হতে পারে, বামে দেখি
        }
    }
    
    if left < arr.len() as i32 { left } else { -1 }
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// প্রথম occurrence খোঁজা
func firstOccurrence(arr []int, target int) int {
    left, right := 0, len(arr)-1
    result := -1
    
    for left <= right {
        mid := (left + right) / 2
        if arr[mid] == target {
            result = mid     // পাওয়া গেছে, কিন্তু আরো বামে থাকতে পারে
            right = mid - 1  // বামে খোঁজা চালিয়ে যাও
        } else if arr[mid] < target {
            left = mid + 1
        } else {
            right = mid - 1
        }
    }
    
    return result
}

// Ceiling খোঁজা (smallest >= target)
func ceiling(arr []int, target int) int {
    left, right := 0, len(arr)-1
    
    for left <= right {
        mid := (left + right) / 2
        if arr[mid] < target {
            left = mid + 1  // target ডানে আছে
        } else {
            right = mid - 1 // এটা হতে পারে, বামে দেখি
        }
    }
    
    if left < len(arr) {
        return left
    }
    return -1
}
```

</details>

---

## 🔟 Top K Elements (Heap)

<details>
<summary>🐍 Python</summary>

```python
import heapq
from collections import Counter

def top_k_frequent(nums, k):
    """সবচেয়ে বেশি বার আসা k টি সংখ্যা"""
    freq = Counter(nums)  # frequency গোনা
    return heapq.nlargest(k, freq.keys(), key=freq.get)

def k_closest_points(points, k):
    """Origin থেকে k টি কাছের points"""
    # distance দিয়ে heap তৈরি
    return heapq.nsmallest(k, points, key=lambda p: p[0]**2 + p[1]**2)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::{BinaryHeap, HashMap};
use std::cmp::Reverse;

// সবচেয়ে বেশি বার আসা k টি সংখ্যা
fn top_k_frequent(nums: Vec<i32>, k: usize) -> Vec<i32> {
    let mut freq: HashMap<i32, i32> = HashMap::new();
    for num in nums {
        *freq.entry(num).or_insert(0) += 1; // frequency গোনা
    }
    
    // min-heap with (frequency, number)
    let mut heap: BinaryHeap<Reverse<(i32, i32)>> = BinaryHeap::new();
    
    for (&num, &count) in &freq {
        heap.push(Reverse((count, num)));
        if heap.len() > k {
            heap.pop(); // k এর বেশি হলে smallest বাদ দাও
        }
    }
    
    heap.into_iter().map(|Reverse((_, num))| num).collect()
}

// Origin থেকে k টি কাছের points
fn k_closest_points(points: Vec<Vec<i32>>, k: usize) -> Vec<Vec<i32>> {
    let mut heap: BinaryHeap<(i32, Vec<i32>)> = BinaryHeap::new();
    
    for point in points {
        let dist = point[0] * point[0] + point[1] * point[1]; // distance^2
        heap.push((dist, point));
        if heap.len() > k {
            heap.pop(); // k এর বেশি হলে farthest বাদ দাও
        }
    }
    
    heap.into_iter().map(|(_, p)| p).collect()
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
import (
    "container/heap"
)

// Min-Heap for frequency
type FreqHeap [][]int // [frequency, number]

func (h FreqHeap) Len() int           { return len(h) }
func (h FreqHeap) Less(i, j int) bool { return h[i][0] < h[j][0] }
func (h FreqHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *FreqHeap) Push(x any)        { *h = append(*h, x.([]int)) }
func (h *FreqHeap) Pop() any {
    old := *h
    n := len(old)
    x := old[n-1]
    *h = old[0 : n-1]
    return x
}

// সবচেয়ে বেশি বার আসা k টি সংখ্যা
func topKFrequent(nums []int, k int) []int {
    freq := make(map[int]int)
    for _, num := range nums {
        freq[num]++ // frequency গোনা
    }
    
    h := &FreqHeap{}
    heap.Init(h)
    
    for num, count := range freq {
        heap.Push(h, []int{count, num})
        if h.Len() > k {
            heap.Pop(h) // k এর বেশি হলে smallest বাদ দাও
        }
    }
    
    result := make([]int, k)
    for i := 0; i < k; i++ {
        item := heap.Pop(h).([]int)
        result[i] = item[1]
    }
    return result
}
```

</details>

---

## Pattern Selection Guide

| Problem Type | Pattern |
|--------------|---------|
| Subarray with condition | Sliding Window |
| Sorted array pairs | Two Pointers |
| Linked list cycle | Fast & Slow |
| Overlapping ranges | Merge Intervals |
| Missing/duplicate in range | Cyclic Sort |
| Level-wise tree | BFS |
| Path finding | DFS |
| Sorted search | Binary Search |
| Top/Bottom K | Heap |
| Connected components | Union-Find |
| Optimization | DP |
