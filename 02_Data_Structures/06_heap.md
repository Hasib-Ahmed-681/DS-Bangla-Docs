# 🏔️ হিপ (Heap)

## 🤔 এটা কি?
Heap হলো একটি complete binary tree যেখানে প্রতিটি parent node তার children থেকে বড় (Max Heap) বা ছোট (Min Heap)।

## 🎯 দুই ধরনের Heap
- **Min Heap:** Root সবচেয়ে ছোট
- **Max Heap:** Root সবচেয়ে বড়

---

## ✅ Operations ও Complexity

| Operation | Time |
|-----------|------|
| Insert | O(log n) |
| Extract Min/Max | O(log n) |
| Get Min/Max | O(1) |
| Heapify | O(n) |

---

## 💻 C++ priority_queue (Min/Max Heap)

```cpp
// #include <queue>
// #include <vector>
// #include <iostream>

// Min Heap তৈরি
std::priority_queue<int, std::vector<int>, std::greater<int>> min_heap;
min_heap.push(3);
min_heap.push(1);
min_heap.push(4);
min_heap.push(1);
min_heap.push(5);

// Pop minimum
std::cout << min_heap.top() << std::endl;  // 1
min_heap.pop();

// Peek minimum
std::cout << min_heap.top() << std::endl;  // 1

// Max Heap (ডিফল্ট)
std::priority_queue<int> max_heap;
max_heap.push(3);
max_heap.push(1);
max_heap.push(4);

std::cout << max_heap.top() << std::endl;  // 4 (largest)
max_heap.pop();

// Create heap from vector
std::vector<int> nums = {5, 3, 8, 1, 2};
std::priority_queue<int, std::vector<int>, std::greater<int>> heap(nums.begin(), nums.end());
```

<details>
<summary>🐍 Python</summary>

```python
import heapq

# মিন হিপ তৈরি করা (পাইথনে ডিফল্ট মিন হিপ)
min_heap = []
heapq.heappush(min_heap, 3)
heapq.heappush(min_heap, 1)
heapq.heappush(min_heap, 4)
heapq.heappush(min_heap, 1)
heapq.heappush(min_heap, 5)

# সবচেয়ে ছোট এলিমেন্ট বের করা
print(heapq.heappop(min_heap))  # 1

# সবচেয়ে ছোট এলিমেন্ট দেখা (বের না করে)
print(min_heap[0])  # 1

# ম্যাক্স হিপ (নেগেটিভ মান ব্যবহার করে)
max_heap = []
heapq.heappush(max_heap, -3)
heapq.heappush(max_heap, -1)
heapq.heappush(max_heap, -4)

print(-heapq.heappop(max_heap))  # 4 (সবচেয়ে বড়)

# লিস্ট থেকে হিপ তৈরি
nums = [5, 3, 8, 1, 2]
heapq.heapify(nums)  # ইন-প্লেস হিপিফাই
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::BinaryHeap;
use std::cmp::Reverse;

fn main() {
    // মিন হিপ তৈরি (Reverse ব্যবহার করে)
    let mut min_heap = BinaryHeap::new();
    min_heap.push(Reverse(3));
    min_heap.push(Reverse(1));
    min_heap.push(Reverse(4));
    min_heap.push(Reverse(1));
    min_heap.push(Reverse(5));

    // সবচেয়ে ছোট এলিমেন্ট বের করা
    if let Some(Reverse(val)) = min_heap.pop() {
        println!("{}", val);  // 1
    }

    // সবচেয়ে ছোট এলিমেন্ট দেখা
    if let Some(Reverse(val)) = min_heap.peek() {
        println!("{}", val);  // 1
    }

    // ম্যাক্স হিপ (রাস্টে ডিফল্ট)
    let mut max_heap = BinaryHeap::new();
    max_heap.push(3);
    max_heap.push(1);
    max_heap.push(4);

    println!("{}", max_heap.pop().unwrap());  // 4 (সবচেয়ে বড়)

    // ভেক্টর থেকে হিপ তৈরি
    let nums = vec![5, 3, 8, 1, 2];
    let heap: BinaryHeap<Reverse<i32>> = nums.into_iter().map(Reverse).collect();
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
package main

import (
    "container/heap"
    "fmt"
)

// মিন হিপের জন্য ইন্টারফেস ইমপ্লিমেন্টেশন
type MinHeap []int

func (h MinHeap) Len() int           { return len(h) }
func (h MinHeap) Less(i, j int) bool { return h[i] < h[j] }
func (h MinHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }

func (h *MinHeap) Push(x any) {
    *h = append(*h, x.(int))
}

func (h *MinHeap) Pop() any {
    old := *h
    n := len(old)
    x := old[n-1]
    *h = old[0 : n-1]
    return x
}

func main() {
    // মিন হিপ তৈরি ও ব্যবহার
    h := &MinHeap{3, 1, 4, 1, 5}
    heap.Init(h)

    // সবচেয়ে ছোট এলিমেন্ট বের করা
    fmt.Println(heap.Pop(h))  // 1

    // নতুন এলিমেন্ট যোগ করা
    heap.Push(h, 2)

    // সবচেয়ে ছোট দেখা (বের না করে)
    fmt.Println((*h)[0])  // 1
}
```

</details>

---

## 🔥 Heap Applications

### ১. Kth Largest Element
```cpp
// #include <queue>
// #include <vector>

int find_kth_largest(std::vector<int>& nums, int k) {
    /*
    Min heap of size k
    Time: O(n log k)
    */
    std::priority_queue<int, std::vector<int>, std::greater<int>> heap;
    
    for (int i = 0; i < k && i < nums.size(); i++) {
        heap.push(nums[i]);
    }
    
    for (int i = k; i < nums.size(); i++) {
        if (nums[i] > heap.top()) {
            heap.pop();
            heap.push(nums[i]);
        }
    }
    
    return heap.top();
}

// find_kth_largest([3, 2, 1, 5, 6, 4], 2)  // 5
```

<details>
<summary>🐍 Python</summary>

```python
import heapq

def find_kth_largest(nums: list[int], k: int) -> int:
    """
    k সাইজের মিন হিপ ব্যবহার করে kth সবচেয়ে বড় এলিমেন্ট খুঁজে বের করা
    টাইম কমপ্লেক্সিটি: O(n log k)
    """
    # প্রথম k এলিমেন্ট দিয়ে হিপ তৈরি
    heap = nums[:k]
    heapq.heapify(heap)
    
    # বাকি এলিমেন্টগুলো প্রসেস করা
    for num in nums[k:]:
        if num > heap[0]:
            heapq.heapreplace(heap, num)  # পপ ও পুশ একসাথে
    
    return heap[0]

# ব্যবহার: find_kth_largest([3, 2, 1, 5, 6, 4], 2)  # 5
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::BinaryHeap;
use std::cmp::Reverse;

fn find_kth_largest(nums: Vec<i32>, k: usize) -> i32 {
    // k সাইজের মিন হিপ ব্যবহার করে kth সবচেয়ে বড় খুঁজে বের করা
    // টাইম: O(n log k)
    let mut heap: BinaryHeap<Reverse<i32>> = BinaryHeap::with_capacity(k);
    
    for num in nums {
        heap.push(Reverse(num));
        // হিপ সাইজ k এর বেশি হলে ছোটটা বাদ দেওয়া
        if heap.len() > k {
            heap.pop();
        }
    }
    
    // হিপের টপে kth সবচেয়ে বড় আছে
    heap.peek().unwrap().0
}

// ব্যবহার: find_kth_largest(vec![3, 2, 1, 5, 6, 4], 2)  // 5
```

</details>

<details>
<summary>🐹 Go</summary>

```go
package main

import "container/heap"

// মিন হিপ ইমপ্লিমেন্টেশন
type MinHeap []int

func (h MinHeap) Len() int           { return len(h) }
func (h MinHeap) Less(i, j int) bool { return h[i] < h[j] }
func (h MinHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *MinHeap) Push(x any)        { *h = append(*h, x.(int)) }
func (h *MinHeap) Pop() any {
    old := *h
    x := old[len(old)-1]
    *h = old[:len(old)-1]
    return x
}

func findKthLargest(nums []int, k int) int {
    // k সাইজের মিন হিপ দিয়ে kth সবচেয়ে বড় খুঁজে বের করা
    // টাইম: O(n log k)
    h := &MinHeap{}
    heap.Init(h)
    
    for _, num := range nums {
        heap.Push(h, num)
        // সাইজ k এর বেশি হলে ছোটটা বাদ দেওয়া
        if h.Len() > k {
            heap.Pop(h)
        }
    }
    
    return (*h)[0]
}

// ব্যবহার: findKthLargest([]int{3, 2, 1, 5, 6, 4}, 2)  // 5
```

</details>

### ২. Merge K Sorted Lists
```cpp
// #include <queue>
// #include <vector>

std::vector<int> merge_k_lists(std::vector<std::vector<int>>& lists) {
    // Time: O(n log k)
    auto cmp = [](const std::tuple<int, int, int>& a, const std::tuple<int, int, int>& b) {
        return std::get<0>(a) > std::get<0>(b);
    };
    std::priority_queue<std::tuple<int, int, int>, 
                       std::vector<std::tuple<int, int, int>>, 
                       decltype(cmp)> heap(cmp);
    
    // Add first element of each list
    for (int i = 0; i < lists.size(); i++) {
        if (!lists[i].empty()) {
            heap.push({lists[i][0], i, 0});
        }
    }
    
    std::vector<int> result;
    while (!heap.empty()) {
        auto [val, list_idx, elem_idx] = heap.top();
        heap.pop();
        result.push_back(val);
        
        if (elem_idx + 1 < lists[list_idx].size()) {
            int next_val = lists[list_idx][elem_idx + 1];
            heap.push({next_val, list_idx, elem_idx + 1});
        }
    }
    
    return result;
}
```

<details>
<summary>🐍 Python</summary>

```python
import heapq

def merge_k_lists(lists: list[list[int]]) -> list[int]:
    """
    k সংখ্যক সর্টেড লিস্ট মার্জ করা
    টাইম: O(n log k) যেখানে n = মোট এলিমেন্ট, k = লিস্ট সংখ্যা
    """
    # মিন হিপ: (মান, লিস্ট_ইনডেক্স, এলিমেন্ট_ইনডেক্স)
    heap = []
    
    # প্রতিটি লিস্টের প্রথম এলিমেন্ট হিপে যোগ করা
    for i, lst in enumerate(lists):
        if lst:
            heapq.heappush(heap, (lst[0], i, 0))
    
    result = []
    while heap:
        val, list_idx, elem_idx = heapq.heappop(heap)
        result.append(val)
        
        # ঐ লিস্টে পরবর্তী এলিমেন্ট থাকলে হিপে যোগ করা
        if elem_idx + 1 < len(lists[list_idx]):
            next_val = lists[list_idx][elem_idx + 1]
            heapq.heappush(heap, (next_val, list_idx, elem_idx + 1))
    
    return result
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::BinaryHeap;
use std::cmp::Reverse;

fn merge_k_lists(lists: Vec<Vec<i32>>) -> Vec<i32> {
    // k সংখ্যক সর্টেড লিস্ট মার্জ করা
    // টাইম: O(n log k)
    
    // মিন হিপ: (মান, লিস্ট_ইনডেক্স, এলিমেন্ট_ইনডেক্স)
    let mut heap: BinaryHeap<Reverse<(i32, usize, usize)>> = BinaryHeap::new();
    
    // প্রতিটি লিস্টের প্রথম এলিমেন্ট হিপে যোগ করা
    for (i, list) in lists.iter().enumerate() {
        if !list.is_empty() {
            heap.push(Reverse((list[0], i, 0)));
        }
    }
    
    let mut result = Vec::new();
    while let Some(Reverse((val, list_idx, elem_idx))) = heap.pop() {
        result.push(val);
        
        // ঐ লিস্টে পরবর্তী এলিমেন্ট থাকলে হিপে যোগ করা
        if elem_idx + 1 < lists[list_idx].len() {
            let next_val = lists[list_idx][elem_idx + 1];
            heap.push(Reverse((next_val, list_idx, elem_idx + 1)));
        }
    }
    
    result
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
package main

import "container/heap"

// হিপ আইটেম: মান, লিস্ট ইনডেক্স, এলিমেন্ট ইনডেক্স
type Item struct {
    val, listIdx, elemIdx int
}

type MinHeap []Item

func (h MinHeap) Len() int           { return len(h) }
func (h MinHeap) Less(i, j int) bool { return h[i].val < h[j].val }
func (h MinHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *MinHeap) Push(x any)        { *h = append(*h, x.(Item)) }
func (h *MinHeap) Pop() any {
    old := *h
    x := old[len(old)-1]
    *h = old[:len(old)-1]
    return x
}

func mergeKLists(lists [][]int) []int {
    // k সংখ্যক সর্টেড লিস্ট মার্জ করা
    // টাইম: O(n log k)
    h := &MinHeap{}
    heap.Init(h)
    
    // প্রতিটি লিস্টের প্রথম এলিমেন্ট হিপে যোগ করা
    for i, list := range lists {
        if len(list) > 0 {
            heap.Push(h, Item{list[0], i, 0})
        }
    }
    
    var result []int
    for h.Len() > 0 {
        item := heap.Pop(h).(Item)
        result = append(result, item.val)
        
        // ঐ লিস্টে পরবর্তী এলিমেন্ট থাকলে হিপে যোগ করা
        if item.elemIdx+1 < len(lists[item.listIdx]) {
            nextVal := lists[item.listIdx][item.elemIdx+1]
            heap.Push(h, Item{nextVal, item.listIdx, item.elemIdx + 1})
        }
    }
    
    return result
}
```

</details>

### ৩. Top K Frequent Elements
```cpp
// #include <vector>
// #include <unordered_map>
// #include <queue>

std::vector<int> top_k_frequent(std::vector<int>& nums, int k) {
    // Time: O(n log k)
    std::unordered_map<int, int> freq;
    for (int num : nums) {
        freq[num]++;
    }
    
    auto cmp = [](const std::pair<int, int>& a, const std::pair<int, int>& b) {
        return a.second > b.second;
    };
    std::priority_queue<std::pair<int, int>, 
                       std::vector<std::pair<int, int>>, 
                       decltype(cmp)> heap(cmp);
    
    for (const auto& [num, count] : freq) {
        heap.push({num, count});
        if (heap.size() > k) {
            heap.pop();
        }
    }
    
    std::vector<int> result;
    while (!heap.empty()) {
        result.push_back(heap.top().first);
        heap.pop();
    }
    return result;
}

// top_k_frequent([1, 1, 1, 2, 2, 3], 2)  // [1, 2]
```

<details>
<summary>🐍 Python</summary>

```python
import heapq
from collections import Counter

def top_k_frequent(nums: list[int], k: int) -> list[int]:
    """
    সবচেয়ে বেশি বার আসা k টি এলিমেন্ট বের করা
    টাইম: O(n log k)
    """
    # প্রতিটি সংখ্যার ফ্রিকোয়েন্সি গণনা
    freq = Counter(nums)
    
    # k সাইজের মিন হিপ (ফ্রিকোয়েন্সি অনুযায়ী)
    heap = []
    for num, count in freq.items():
        heapq.heappush(heap, (count, num))
        if len(heap) > k:
            heapq.heappop(heap)  # সবচেয়ে কম ফ্রিকোয়েন্সিরটা বাদ
    
    # রেজাল্ট বের করা
    return [num for count, num in heap]

# ব্যবহার: top_k_frequent([1, 1, 1, 2, 2, 3], 2)  # [2, 1]
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::{BinaryHeap, HashMap};
use std::cmp::Reverse;

fn top_k_frequent(nums: Vec<i32>, k: usize) -> Vec<i32> {
    // সবচেয়ে বেশি বার আসা k টি এলিমেন্ট বের করা
    // টাইম: O(n log k)
    
    // প্রতিটি সংখ্যার ফ্রিকোয়েন্সি গণনা
    let mut freq: HashMap<i32, i32> = HashMap::new();
    for num in nums {
        *freq.entry(num).or_insert(0) += 1;
    }
    
    // k সাইজের মিন হিপ (ফ্রিকোয়েন্সি, সংখ্যা)
    let mut heap: BinaryHeap<Reverse<(i32, i32)>> = BinaryHeap::new();
    for (num, count) in freq {
        heap.push(Reverse((count, num)));
        if heap.len() > k {
            heap.pop();  // সবচেয়ে কম ফ্রিকোয়েন্সিরটা বাদ
        }
    }
    
    // রেজাল্ট বের করা
    heap.into_iter().map(|Reverse((_, num))| num).collect()
}

// ব্যবহার: top_k_frequent(vec![1, 1, 1, 2, 2, 3], 2)
```

</details>

<details>
<summary>🐹 Go</summary>

```go
package main

import "container/heap"

// ফ্রিকোয়েন্সি হিপ আইটেম
type FreqItem struct {
    num, count int
}

type FreqHeap []FreqItem

func (h FreqHeap) Len() int           { return len(h) }
func (h FreqHeap) Less(i, j int) bool { return h[i].count < h[j].count }
func (h FreqHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *FreqHeap) Push(x any)        { *h = append(*h, x.(FreqItem)) }
func (h *FreqHeap) Pop() any {
    old := *h
    x := old[len(old)-1]
    *h = old[:len(old)-1]
    return x
}

func topKFrequent(nums []int, k int) []int {
    // সবচেয়ে বেশি বার আসা k টি এলিমেন্ট বের করা
    // টাইম: O(n log k)
    
    // প্রতিটি সংখ্যার ফ্রিকোয়েন্সি গণনা
    freq := make(map[int]int)
    for _, num := range nums {
        freq[num]++
    }
    
    // k সাইজের মিন হিপ
    h := &FreqHeap{}
    heap.Init(h)
    
    for num, count := range freq {
        heap.Push(h, FreqItem{num, count})
        if h.Len() > k {
            heap.Pop(h)  // সবচেয়ে কম ফ্রিকোয়েন্সিরটা বাদ
        }
    }
    
    // রেজাল্ট বের করা
    result := make([]int, h.Len())
    for i := range result {
        result[i] = heap.Pop(h).(FreqItem).num
    }
    return result
}

// ব্যবহার: topKFrequent([]int{1, 1, 1, 2, 2, 3}, 2)
```

</details>

### ৪. Task Scheduler
```cpp
// #include <vector>
// #include <unordered_map>
// #include <queue>

int least_interval(std::vector<char>& tasks, int n) {
    /*
    Minimum time to complete all tasks with cooldown n
    */
    std::unordered_map<char, int> freq;
    for (char task : tasks) {
        freq[task]++;
    }
    
    std::priority_queue<int> max_heap;
    for (const auto& [task, count] : freq) {
        max_heap.push(count);
    }
    
    int time = 0;
    while (!max_heap.empty()) {
        std::vector<int> temp;
        for (int i = 0; i <= n; i++) {
            if (!max_heap.empty()) {
                int count = max_heap.top();
                max_heap.pop();
                if (count > 1) {
                    temp.push_back(count - 1);
                }
            }
            time++;
            if (max_heap.empty() && temp.empty()) {
                break;
            }
        }
        
        for (int item : temp) {
            max_heap.push(item);
        }
    }
    
    return time;
}
```

<details>
<summary>🐍 Python</summary>

```python
import heapq
from collections import Counter

def least_interval(tasks: list[str], n: int) -> int:
    """
    n কুলডাউন সহ সব টাস্ক শেষ করতে মিনিমাম সময়
    ম্যাক্স হিপ ব্যবহার করে সবচেয়ে বেশি ফ্রিকোয়েন্সির টাস্ক আগে করা
    """
    # টাস্ক ফ্রিকোয়েন্সি গণনা
    freq = Counter(tasks)
    
    # ম্যাক্স হিপ (নেগেটিভ মান দিয়ে)
    max_heap = [-count for count in freq.values()]
    heapq.heapify(max_heap)
    
    time = 0
    while max_heap:
        temp = []  # কুলডাউনে থাকা টাস্কগুলো
        
        # n+1 স্লটে যতগুলো টাস্ক পারা যায়
        for _ in range(n + 1):
            if max_heap:
                count = -heapq.heappop(max_heap)
                if count > 1:
                    temp.append(-(count - 1))
            time += 1
            
            # সব শেষ হলে থামা
            if not max_heap and not temp:
                break
        
        # কুলডাউন শেষে টাস্কগুলো ফেরত দেওয়া
        for item in temp:
            heapq.heappush(max_heap, item)
    
    return time
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::{BinaryHeap, HashMap};

fn least_interval(tasks: Vec<char>, n: i32) -> i32 {
    // n কুলডাউন সহ সব টাস্ক শেষ করতে মিনিমাম সময়
    // ম্যাক্স হিপ ব্যবহার করে সবচেয়ে বেশি ফ্রিকোয়েন্সির টাস্ক আগে করা
    
    // টাস্ক ফ্রিকোয়েন্সি গণনা
    let mut freq: HashMap<char, i32> = HashMap::new();
    for task in tasks {
        *freq.entry(task).or_insert(0) += 1;
    }
    
    // ম্যাক্স হিপ (রাস্টে ডিফল্ট)
    let mut max_heap: BinaryHeap<i32> = freq.values().cloned().collect();
    
    let mut time = 0;
    while !max_heap.is_empty() {
        let mut temp = Vec::new();
        
        // n+1 স্লটে যতগুলো টাস্ক পারা যায়
        for _ in 0..=n {
            if let Some(count) = max_heap.pop() {
                if count > 1 {
                    temp.push(count - 1);
                }
            }
            time += 1;
            
            // সব শেষ হলে থামা
            if max_heap.is_empty() && temp.is_empty() {
                break;
            }
        }
        
        // কুলডাউন শেষে টাস্কগুলো ফেরত দেওয়া
        for item in temp {
            max_heap.push(item);
        }
    }
    
    time
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
package main

import "container/heap"

// ম্যাক্স হিপ ইমপ্লিমেন্টেশন
type MaxHeap []int

func (h MaxHeap) Len() int           { return len(h) }
func (h MaxHeap) Less(i, j int) bool { return h[i] > h[j] } // বড় আগে
func (h MaxHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *MaxHeap) Push(x any)        { *h = append(*h, x.(int)) }
func (h *MaxHeap) Pop() any {
    old := *h
    x := old[len(old)-1]
    *h = old[:len(old)-1]
    return x
}

func leastInterval(tasks []byte, n int) int {
    // n কুলডাউন সহ সব টাস্ক শেষ করতে মিনিমাম সময়
    // ম্যাক্স হিপ ব্যবহার করে সবচেয়ে বেশি ফ্রিকোয়েন্সির টাস্ক আগে করা
    
    // টাস্ক ফ্রিকোয়েন্সি গণনা
    freq := make(map[byte]int)
    for _, task := range tasks {
        freq[task]++
    }
    
    // ম্যাক্স হিপ তৈরি
    h := &MaxHeap{}
    for _, count := range freq {
        *h = append(*h, count)
    }
    heap.Init(h)
    
    time := 0
    for h.Len() > 0 {
        var temp []int
        
        // n+1 স্লটে যতগুলো টাস্ক পারা যায়
        for i := 0; i <= n; i++ {
            if h.Len() > 0 {
                count := heap.Pop(h).(int)
                if count > 1 {
                    temp = append(temp, count-1)
                }
            }
            time++
            
            // সব শেষ হলে থামা
            if h.Len() == 0 && len(temp) == 0 {
                break
            }
        }
        
        // কুলডাউন শেষে টাস্কগুলো ফেরত দেওয়া
        for _, item := range temp {
            heap.Push(h, item)
        }
    }
    
    return time
}
```

</details>

---

## 📝 প্র্যাকটিস প্রবলেম

| # | প্রবলেম | ডিফিকাল্টি |
|---|---------|-----------|
| 1 | [Kth Largest Element in Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) | Medium |
| 2 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) | Medium |
| 3 | [Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/) | Hard |
| 4 | [Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/) | Hard |
