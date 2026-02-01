# 🎯 গ্রিডি অ্যালগরিদম (Greedy Algorithm)

## 🤔 এটা কি?
প্রতিটি step এ **locally optimal choice** করা, আশা করে যে এটা **globally optimal solution** দেবে।

## 🎯 কখন কাজ করে?
- **Greedy Choice Property:** Local optimal leads to global optimal
- **Optimal Substructure:** Problem can be broken into subproblems

---

## 💻 Classic Greedy Problems

### ১. Activity Selection
```cpp
// #include <vector>
// #include <algorithm>

std::vector<std::pair<int, int>> activity_selection(std::vector<std::pair<int, int>> activities) {
    /*
    Maximum non-overlapping activities
    Sort by end time, pick greedily
    */
    // Sort by end time
    std::sort(activities.begin(), activities.end(), 
              [](const auto& a, const auto& b) { return a.second < b.second; });
    
    std::vector<std::pair<int, int>> selected;
    selected.push_back(activities[0]);
    int last_end = activities[0].second;
    
    for (int i = 1; i < activities.size(); i++) {
        if (activities[i].first >= last_end) {
            selected.push_back(activities[i]);
            last_end = activities[i].second;
        }
    }
    
    return selected;
}

std::vector<std::pair<int, int>> activities = {{1, 4}, {3, 5}, {0, 6}, {5, 7}, {3, 9}, {5, 9}};
// activity_selection(activities)
// {{1, 4}, {5, 7}}
```

<details>
<summary>🐍 Python</summary>

```python
# সর্বাধিক নন-ওভারল্যাপিং অ্যাক্টিভিটি নির্বাচন
# শেষ সময় অনুযায়ী সর্ট করে গ্রিডিলি বাছাই করা হয়
def activity_selection(activities):
    # শেষ সময় অনুযায়ী সর্ট করা
    activities.sort(key=lambda x: x[1])
    
    selected = [activities[0]]
    last_end = activities[0][1]
    
    for start, end in activities[1:]:
        if start >= last_end:
            selected.append((start, end))
            last_end = end
    
    return selected

activities = [(1, 4), (3, 5), (0, 6), (5, 7), (3, 9), (5, 9)]
# activity_selection(activities)
# [(1, 4), (5, 7)]
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// সর্বাধিক নন-ওভারল্যাপিং অ্যাক্টিভিটি নির্বাচন
// শেষ সময় অনুযায়ী সর্ট করে গ্রিডিলি বাছাই করা হয়
fn activity_selection(mut activities: Vec<(i32, i32)>) -> Vec<(i32, i32)> {
    // শেষ সময় অনুযায়ী সর্ট করা
    activities.sort_by_key(|a| a.1);
    
    let mut selected = vec![activities[0]];
    let mut last_end = activities[0].1;
    
    for &(start, end) in activities.iter().skip(1) {
        if start >= last_end {
            selected.push((start, end));
            last_end = end;
        }
    }
    
    selected
}

// let activities = vec![(1, 4), (3, 5), (0, 6), (5, 7), (3, 9), (5, 9)];
// activity_selection(activities)
// [(1, 4), (5, 7)]
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// সর্বাধিক নন-ওভারল্যাপিং অ্যাক্টিভিটি নির্বাচন
// শেষ সময় অনুযায়ী সর্ট করে গ্রিডিলি বাছাই করা হয়
func activitySelection(activities [][2]int) [][2]int {
    // শেষ সময় অনুযায়ী সর্ট করা
    sort.Slice(activities, func(i, j int) bool {
        return activities[i][1] < activities[j][1]
    })
    
    selected := [][2]int{activities[0]}
    lastEnd := activities[0][1]
    
    for _, activity := range activities[1:] {
        if activity[0] >= lastEnd {
            selected = append(selected, activity)
            lastEnd = activity[1]
        }
    }
    
    return selected
}

// activities := [][2]int{{1, 4}, {3, 5}, {0, 6}, {5, 7}, {3, 9}, {5, 9}}
// activitySelection(activities)
// [[1 4] [5 7]]
```

</details>

### ২. Fractional Knapsack
```cpp
double fractional_knapsack(std::vector<std::pair<int, int>>& items, int capacity) {
    /*
    items = [(value, weight), ...]
    Can take fraction of items
    */
    // Sort by value/weight ratio
    std::sort(items.begin(), items.end(), 
              [](const auto& a, const auto& b) {
                  return (double)a.first / a.second > (double)b.first / b.second;
              });
    
    double total_value = 0;
    
    for (const auto& [value, weight] : items) {
        if (capacity >= weight) {
            total_value += value;
            capacity -= weight;
        } else {
            total_value += value * ((double)capacity / weight);
            break;
        }
    }
    
    return total_value;
}
```

<details>
<summary>🐍 Python</summary>

```python
# ফ্র্যাকশনাল ন্যাপস্যাক - আইটেমের ভগ্নাংশ নেওয়া যায়
# মান/ওজন অনুপাত অনুযায়ী সর্ট করা হয়
def fractional_knapsack(items, capacity):
    # মান/ওজন অনুপাত অনুযায়ী সর্ট করা
    items.sort(key=lambda x: x[0] / x[1], reverse=True)
    
    total_value = 0
    
    for value, weight in items:
        if capacity >= weight:
            total_value += value
            capacity -= weight
        else:
            total_value += value * (capacity / weight)
            break
    
    return total_value
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// ফ্র্যাকশনাল ন্যাপস্যাক - আইটেমের ভগ্নাংশ নেওয়া যায়
// মান/ওজন অনুপাত অনুযায়ী সর্ট করা হয়
fn fractional_knapsack(items: &mut Vec<(i32, i32)>, mut capacity: i32) -> f64 {
    // মান/ওজন অনুপাত অনুযায়ী সর্ট করা
    items.sort_by(|a, b| {
        let ratio_a = a.0 as f64 / a.1 as f64;
        let ratio_b = b.0 as f64 / b.1 as f64;
        ratio_b.partial_cmp(&ratio_a).unwrap()
    });
    
    let mut total_value = 0.0;
    
    for &(value, weight) in items.iter() {
        if capacity >= weight {
            total_value += value as f64;
            capacity -= weight;
        } else {
            total_value += value as f64 * (capacity as f64 / weight as f64);
            break;
        }
    }
    
    total_value
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// ফ্র্যাকশনাল ন্যাপস্যাক - আইটেমের ভগ্নাংশ নেওয়া যায়
// মান/ওজন অনুপাত অনুযায়ী সর্ট করা হয়
func fractionalKnapsack(items [][2]int, capacity int) float64 {
    // মান/ওজন অনুপাত অনুযায়ী সর্ট করা
    sort.Slice(items, func(i, j int) bool {
        ratioI := float64(items[i][0]) / float64(items[i][1])
        ratioJ := float64(items[j][0]) / float64(items[j][1])
        return ratioI > ratioJ
    })
    
    totalValue := 0.0
    
    for _, item := range items {
        value, weight := item[0], item[1]
        if capacity >= weight {
            totalValue += float64(value)
            capacity -= weight
        } else {
            totalValue += float64(value) * (float64(capacity) / float64(weight))
            break
        }
    }
    
    return totalValue
}
```

</details>

### ৩. Jump Game
```cpp
bool can_jump(const std::vector<int>& nums) {
    // Can reach the last index?
    int max_reach = 0;
    
    for (int i = 0; i < nums.size(); i++) {
        if (i > max_reach) {
            return false;
        }
        max_reach = std::max(max_reach, i + nums[i]);
    }
    
    return true;
}

// can_jump({2, 3, 1, 1, 4})  // true
// can_jump({3, 2, 1, 0, 4})  // false
```

<details>
<summary>🐍 Python</summary>

```python
# শেষ ইনডেক্সে পৌঁছানো সম্ভব কিনা চেক করা
# সর্বোচ্চ পৌঁছানো যায় এমন দূরত্ব ট্র্যাক করা হয়
def can_jump(nums):
    max_reach = 0
    
    for i in range(len(nums)):
        if i > max_reach:
            return False
        max_reach = max(max_reach, i + nums[i])
    
    return True

# can_jump([2, 3, 1, 1, 4])  # True
# can_jump([3, 2, 1, 0, 4])  # False
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// শেষ ইনডেক্সে পৌঁছানো সম্ভব কিনা চেক করা
// সর্বোচ্চ পৌঁছানো যায় এমন দূরত্ব ট্র্যাক করা হয়
fn can_jump(nums: &[i32]) -> bool {
    let mut max_reach = 0i32;
    
    for (i, &num) in nums.iter().enumerate() {
        if i as i32 > max_reach {
            return false;
        }
        max_reach = max_reach.max(i as i32 + num);
    }
    
    true
}

// can_jump(&[2, 3, 1, 1, 4])  // true
// can_jump(&[3, 2, 1, 0, 4])  // false
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// শেষ ইনডেক্সে পৌঁছানো সম্ভব কিনা চেক করা
// সর্বোচ্চ পৌঁছানো যায় এমন দূরত্ব ট্র্যাক করা হয়
func canJump(nums []int) bool {
    maxReach := 0
    
    for i := 0; i < len(nums); i++ {
        if i > maxReach {
            return false
        }
        if i+nums[i] > maxReach {
            maxReach = i + nums[i]
        }
    }
    
    return true
}

// canJump([]int{2, 3, 1, 1, 4})  // true
// canJump([]int{3, 2, 1, 0, 4})  // false
```

</details>

### ৪. Jump Game II (Minimum jumps)
```cpp
int min_jumps(const std::vector<int>& nums) {
    // Minimum jumps to reach end
    if (nums.size() <= 1) return 0;
    
    int jumps = 0;
    int current_end = 0;
    int farthest = 0;
    
    for (int i = 0; i < nums.size() - 1; i++) {
        farthest = std::max(farthest, i + nums[i]);
        
        if (i == current_end) {
            jumps++;
            current_end = farthest;
        }
    }
    
    return jumps;
}

// min_jumps({2, 3, 1, 1, 4})  // 2
```

<details>
<summary>🐍 Python</summary>

```python
# শেষে পৌঁছাতে সর্বনিম্ন জাম্প সংখ্যা বের করা
# BFS স্টাইলে প্রতিটি লেভেলে জাম্প গণনা করা হয়
def min_jumps(nums):
    if len(nums) <= 1:
        return 0
    
    jumps = 0
    current_end = 0
    farthest = 0
    
    for i in range(len(nums) - 1):
        farthest = max(farthest, i + nums[i])
        
        if i == current_end:
            jumps += 1
            current_end = farthest
    
    return jumps

# min_jumps([2, 3, 1, 1, 4])  # 2
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// শেষে পৌঁছাতে সর্বনিম্ন জাম্প সংখ্যা বের করা
// BFS স্টাইলে প্রতিটি লেভেলে জাম্প গণনা করা হয়
fn min_jumps(nums: &[i32]) -> i32 {
    if nums.len() <= 1 {
        return 0;
    }
    
    let mut jumps = 0;
    let mut current_end = 0i32;
    let mut farthest = 0i32;
    
    for i in 0..nums.len() - 1 {
        farthest = farthest.max(i as i32 + nums[i]);
        
        if i as i32 == current_end {
            jumps += 1;
            current_end = farthest;
        }
    }
    
    jumps
}

// min_jumps(&[2, 3, 1, 1, 4])  // 2
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// শেষে পৌঁছাতে সর্বনিম্ন জাম্প সংখ্যা বের করা
// BFS স্টাইলে প্রতিটি লেভেলে জাম্প গণনা করা হয়
func minJumps(nums []int) int {
    if len(nums) <= 1 {
        return 0
    }
    
    jumps := 0
    currentEnd := 0
    farthest := 0
    
    for i := 0; i < len(nums)-1; i++ {
        if i+nums[i] > farthest {
            farthest = i + nums[i]
        }
        
        if i == currentEnd {
            jumps++
            currentEnd = farthest
        }
    }
    
    return jumps
}

// minJumps([]int{2, 3, 1, 1, 4})  // 2
```

</details>

### ৫. Gas Station
```cpp
int can_complete_circuit(const std::vector<int>& gas, const std::vector<int>& cost) {
    /*
    Starting point to complete circular trip
    */
    int total_tank = 0;
    int current_tank = 0;
    int start = 0;
    
    for (int i = 0; i < gas.size(); i++) {
        int diff = gas[i] - cost[i];
        total_tank += diff;
        current_tank += diff;
        
        if (current_tank < 0) {
            start = i + 1;
            current_tank = 0;
        }
    }
    
    return total_tank >= 0 ? start : -1;
}
```

<details>
<summary>🐍 Python</summary>

```python
# সার্কুলার ট্রিপ সম্পূর্ণ করার জন্য শুরুর পয়েন্ট খুঁজে বের করা
# যদি মোট গ্যাস >= মোট খরচ, তাহলে সমাধান আছে
def can_complete_circuit(gas, cost):
    total_tank = 0
    current_tank = 0
    start = 0
    
    for i in range(len(gas)):
        diff = gas[i] - cost[i]
        total_tank += diff
        current_tank += diff
        
        if current_tank < 0:
            start = i + 1
            current_tank = 0
    
    return start if total_tank >= 0 else -1
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// সার্কুলার ট্রিপ সম্পূর্ণ করার জন্য শুরুর পয়েন্ট খুঁজে বের করা
// যদি মোট গ্যাস >= মোট খরচ, তাহলে সমাধান আছে
fn can_complete_circuit(gas: &[i32], cost: &[i32]) -> i32 {
    let mut total_tank = 0;
    let mut current_tank = 0;
    let mut start = 0;
    
    for i in 0..gas.len() {
        let diff = gas[i] - cost[i];
        total_tank += diff;
        current_tank += diff;
        
        if current_tank < 0 {
            start = i as i32 + 1;
            current_tank = 0;
        }
    }
    
    if total_tank >= 0 { start } else { -1 }
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// সার্কুলার ট্রিপ সম্পূর্ণ করার জন্য শুরুর পয়েন্ট খুঁজে বের করা
// যদি মোট গ্যাস >= মোট খরচ, তাহলে সমাধান আছে
func canCompleteCircuit(gas []int, cost []int) int {
    totalTank := 0
    currentTank := 0
    start := 0
    
    for i := 0; i < len(gas); i++ {
        diff := gas[i] - cost[i]
        totalTank += diff
        currentTank += diff
        
        if currentTank < 0 {
            start = i + 1
            currentTank = 0
        }
    }
    
    if totalTank >= 0 {
        return start
    }
    return -1
}
```

</details>

### ৬. Meeting Rooms II
```cpp
// #include <queue>
// #include <algorithm>

int min_meeting_rooms(std::vector<std::pair<int, int>>& intervals) {
    // Minimum conference rooms needed
    if (intervals.empty()) return 0;
    
    std::sort(intervals.begin(), intervals.end());
    
    // Min heap of end times
    std::priority_queue<int, std::vector<int>, std::greater<int>> rooms;
    rooms.push(intervals[0].second);
    
    for (int i = 1; i < intervals.size(); i++) {
        if (intervals[i].first >= rooms.top()) {
            rooms.pop();
        }
        rooms.push(intervals[i].second);
    }
    
    return rooms.size();
}
```

<details>
<summary>🐍 Python</summary>

```python
# সর্বনিম্ন কনফারেন্স রুম প্রয়োজন কতগুলো তা বের করা
# মিন হিপ ব্যবহার করে শেষ সময় ট্র্যাক করা হয়
import heapq

def min_meeting_rooms(intervals):
    if not intervals:
        return 0
    
    intervals.sort()
    
    # শেষ সময়ের মিন হিপ
    rooms = [intervals[0][1]]
    
    for start, end in intervals[1:]:
        if start >= rooms[0]:
            heapq.heappop(rooms)
        heapq.heappush(rooms, end)
    
    return len(rooms)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// সর্বনিম্ন কনফারেন্স রুম প্রয়োজন কতগুলো তা বের করা
// মিন হিপ ব্যবহার করে শেষ সময় ট্র্যাক করা হয়
use std::collections::BinaryHeap;
use std::cmp::Reverse;

fn min_meeting_rooms(mut intervals: Vec<(i32, i32)>) -> usize {
    if intervals.is_empty() {
        return 0;
    }
    
    intervals.sort();
    
    // শেষ সময়ের মিন হিপ
    let mut rooms = BinaryHeap::new();
    rooms.push(Reverse(intervals[0].1));
    
    for &(start, end) in intervals.iter().skip(1) {
        if let Some(&Reverse(earliest_end)) = rooms.peek() {
            if start >= earliest_end {
                rooms.pop();
            }
        }
        rooms.push(Reverse(end));
    }
    
    rooms.len()
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// সর্বনিম্ন কনফারেন্স রুম প্রয়োজন কতগুলো তা বের করা
// মিন হিপ ব্যবহার করে শেষ সময় ট্র্যাক করা হয়
import (
    "container/heap"
    "sort"
)

type MinHeap []int

func (h MinHeap) Len() int           { return len(h) }
func (h MinHeap) Less(i, j int) bool { return h[i] < h[j] }
func (h MinHeap) Swap(i, j int)      { h[i], h[j] = h[j], h[i] }
func (h *MinHeap) Push(x any)        { *h = append(*h, x.(int)) }
func (h *MinHeap) Pop() any {
    old := *h
    n := len(old)
    x := old[n-1]
    *h = old[0 : n-1]
    return x
}

func minMeetingRooms(intervals [][2]int) int {
    if len(intervals) == 0 {
        return 0
    }
    
    sort.Slice(intervals, func(i, j int) bool {
        return intervals[i][0] < intervals[j][0]
    })
    
    // শেষ সময়ের মিন হিপ
    rooms := &MinHeap{intervals[0][1]}
    heap.Init(rooms)
    
    for _, interval := range intervals[1:] {
        if interval[0] >= (*rooms)[0] {
            heap.Pop(rooms)
        }
        heap.Push(rooms, interval[1])
    }
    
    return rooms.Len()
}
```

</details>

---

## 📝 প্র্যাকটিস প্রবলেম

| # | প্রবলেম | ডিফিকাল্টি |
|---|---------|-----------|
| 1 | [Jump Game](https://leetcode.com/problems/jump-game/) | Medium |
| 2 | [Jump Game II](https://leetcode.com/problems/jump-game-ii/) | Medium |
| 3 | [Gas Station](https://leetcode.com/problems/gas-station/) | Medium |
| 4 | [Task Scheduler](https://leetcode.com/problems/task-scheduler/) | Medium |
