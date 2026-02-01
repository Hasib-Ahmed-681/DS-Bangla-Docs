# 🔄 রিকার্শন (Recursion)

## 🤔 এটা কি?
যখন একটি ফাংশন **নিজেকেই কল করে**, তখন তাকে রিকার্শন বলে।

## 🎯 দুটি প্রধান অংশ
1. **Base Case:** কখন থামতে হবে
2. **Recursive Case:** নিজেকে কল করা

---

## 💻 কোড উদাহরণ

### ১. ফ্যাক্টোরিয়াল
```cpp
int factorial(int n) {
    if (n <= 1) {
        return 1;
    }
    return n * factorial(n - 1);
}

// factorial(5)  // 120
```

<details>
<summary>🐍 Python</summary>

```python
# ফ্যাক্টোরিয়াল বের করার রিকার্সিভ ফাংশন
# বেস কেস: n <= 1 হলে 1 রিটার্ন করে
# রিকার্সিভ কেস: n * factorial(n-1)
def factorial(n: int) -> int:
    if n <= 1:
        return 1
    return n * factorial(n - 1)

# factorial(5)  # 120
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// ফ্যাক্টোরিয়াল বের করার রিকার্সিভ ফাংশন
// বেস কেস: n <= 1 হলে 1 রিটার্ন করে
fn factorial(n: i32) -> i32 {
    if n <= 1 {
        return 1;
    }
    n * factorial(n - 1)
}

// factorial(5)  // 120
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// ফ্যাক্টোরিয়াল বের করার রিকার্সিভ ফাংশন
// বেস কেস: n <= 1 হলে 1 রিটার্ন করে
func factorial(n int) int {
    if n <= 1 {
        return 1
    }
    return n * factorial(n-1)
}

// factorial(5)  // 120
```

</details>

### ২. ফিবোনাচ্চি (Optimized)
```cpp
// #include <unordered_map>

int fibonacci(int n, std::unordered_map<int, int>& memo) {
    if (memo.find(n) != memo.end()) {
        return memo[n];
    }
    if (n <= 1) {
        return n;
    }
    memo[n] = fibonacci(n - 1, memo) + fibonacci(n - 2, memo);
    return memo[n];
}

int fibonacci(int n) {
    std::unordered_map<int, int> memo;
    return fibonacci(n, memo);
}

// fibonacci(10)  // 55
```

<details>
<summary>🐍 Python</summary>

```python
# মেমোাইজেশন সহ ফিবোনাচ্চি - একই মান বারবার হিসাব না করে মনে রাখে
# এটি টাইম কমপ্লেক্সিটি O(2^n) থেকে O(n) এ নিয়ে আসে
def fibonacci(n: int, memo: dict = None) -> int:
    if memo is None:
        memo = {}
    if n in memo:
        return memo[n]
    if n <= 1:
        return n
    memo[n] = fibonacci(n - 1, memo) + fibonacci(n - 2, memo)
    return memo[n]

# fibonacci(10)  # 55
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::HashMap;

// মেমোাইজেশন সহ ফিবোনাচ্চি - একই মান বারবার হিসাব না করে মনে রাখে
// হেল্পার ফাংশন যা মেমো ম্যাপ ব্যবহার করে
fn fibonacci_helper(n: i32, memo: &mut HashMap<i32, i32>) -> i32 {
    if let Some(&val) = memo.get(&n) {
        return val;
    }
    if n <= 1 {
        return n;
    }
    let result = fibonacci_helper(n - 1, memo) + fibonacci_helper(n - 2, memo);
    memo.insert(n, result);
    result
}

fn fibonacci(n: i32) -> i32 {
    let mut memo = HashMap::new();
    fibonacci_helper(n, &mut memo)
}

// fibonacci(10)  // 55
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// মেমোাইজেশন সহ ফিবোনাচ্চি - একই মান বারবার হিসাব না করে মনে রাখে
// এটি টাইম কমপ্লেক্সিটি O(2^n) থেকে O(n) এ নিয়ে আসে
func fibonacciHelper(n int, memo map[int]int) int {
    if val, exists := memo[n]; exists {
        return val
    }
    if n <= 1 {
        return n
    }
    memo[n] = fibonacciHelper(n-1, memo) + fibonacciHelper(n-2, memo)
    return memo[n]
}

func fibonacci(n int) int {
    memo := make(map[int]int)
    return fibonacciHelper(n, memo)
}

// fibonacci(10)  // 55
```

</details>

### ৩. Power
```cpp
int power(int base, int exp) {
    if (exp == 0) {
        return 1;
    }
    int half = power(base, exp / 2);
    if (exp % 2 == 0) {
        return half * half;
    }
    return base * half * half;
}
```

<details>
<summary>🐍 Python</summary>

```python
# দ্রুত পাওয়ার ক্যালকুলেশন - O(log n) টাইম কমপ্লেক্সিটি
# exp কে অর্ধেক করে করে হিসাব করে (Exponentiation by squaring)
def power(base: int, exp: int) -> int:
    if exp == 0:
        return 1
    half = power(base, exp // 2)
    if exp % 2 == 0:
        return half * half
    return base * half * half

# power(2, 10)  # 1024
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// দ্রুত পাওয়ার ক্যালকুলেশন - O(log n) টাইম কমপ্লেক্সিটি
// exp কে অর্ধেক করে করে হিসাব করে (Exponentiation by squaring)
fn power(base: i64, exp: i32) -> i64 {
    if exp == 0 {
        return 1;
    }
    let half = power(base, exp / 2);
    if exp % 2 == 0 {
        half * half
    } else {
        base * half * half
    }
}

// power(2, 10)  // 1024
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// দ্রুত পাওয়ার ক্যালকুলেশন - O(log n) টাইম কমপ্লেক্সিটি
// exp কে অর্ধেক করে করে হিসাব করে (Exponentiation by squaring)
func power(base int, exp int) int {
    if exp == 0 {
        return 1
    }
    half := power(base, exp/2)
    if exp%2 == 0 {
        return half * half
    }
    return base * half * half
}

// power(2, 10)  // 1024
```

</details>

### ৪. Subsets Generation
```cpp
// #include <vector>

void backtrack(int index, std::vector<int>& current, 
               const std::vector<int>& arr, 
               std::vector<std::vector<int>>& result) {
    if (index == arr.size()) {
        result.push_back(current);
        return;
    }
    
    current.push_back(arr[index]);
    backtrack(index + 1, current, arr, result);
    current.pop_back();
    backtrack(index + 1, current, arr, result);
}

std::vector<std::vector<int>> generate_subsets(const std::vector<int>& arr) {
    std::vector<std::vector<int>> result;
    std::vector<int> current;
    backtrack(0, current, arr, result);
    return result;
}

// generate_subsets({1, 2, 3})
```

<details>
<summary>🐍 Python</summary>

```python
# সাবসেট জেনারেশন - ব্যাকট্র্যাকিং ব্যবহার করে সব সাবসেট বের করে
# প্রতিটি এলিমেন্টের জন্য দুটি চয়েস: নেওয়া বা না নেওয়া
from typing import List

def generate_subsets(arr: List[int]) -> List[List[int]]:
    result = []
    
    def backtrack(index: int, current: List[int]):
        # বেস কেস: সব এলিমেন্ট দেখা হয়ে গেছে
        if index == len(arr):
            result.append(current[:])  # কপি করে সেভ করা
            return
        
        # এলিমেন্ট নিয়ে রিকার্স করা
        current.append(arr[index])
        backtrack(index + 1, current)
        # এলিমেন্ট বাদ দিয়ে রিকার্স করা (ব্যাকট্র্যাক)
        current.pop()
        backtrack(index + 1, current)
    
    backtrack(0, [])
    return result

# generate_subsets([1, 2, 3])
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// সাবসেট জেনারেশন - ব্যাকট্র্যাকিং ব্যবহার করে সব সাবসেট বের করে
// প্রতিটি এলিমেন্টের জন্য দুটি চয়েস: নেওয়া বা না নেওয়া
fn backtrack(index: usize, current: &mut Vec<i32>, arr: &[i32], result: &mut Vec<Vec<i32>>) {
    // বেস কেস: সব এলিমেন্ট দেখা হয়ে গেছে
    if index == arr.len() {
        result.push(current.clone());
        return;
    }
    
    // এলিমেন্ট নিয়ে রিকার্স করা
    current.push(arr[index]);
    backtrack(index + 1, current, arr, result);
    // এলিমেন্ট বাদ দিয়ে রিকার্স করা (ব্যাকট্র্যাক)
    current.pop();
    backtrack(index + 1, current, arr, result);
}

fn generate_subsets(arr: &[i32]) -> Vec<Vec<i32>> {
    let mut result = Vec::new();
    let mut current = Vec::new();
    backtrack(0, &mut current, arr, &mut result);
    result
}

// generate_subsets(&[1, 2, 3])
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// সাবসেট জেনারেশন - ব্যাকট্র্যাকিং ব্যবহার করে সব সাবসেট বের করে
// প্রতিটি এলিমেন্টের জন্য দুটি চয়েস: নেওয়া বা না নেওয়া
func generateSubsets(arr []int) [][]int {
    var result [][]int
    
    var backtrack func(index int, current []int)
    backtrack = func(index int, current []int) {
        // বেস কেস: সব এলিমেন্ট দেখা হয়ে গেছে
        if index == len(arr) {
            // কপি করে সেভ করা
            temp := make([]int, len(current))
            copy(temp, current)
            result = append(result, temp)
            return
        }
        
        // এলিমেন্ট নিয়ে রিকার্স করা
        current = append(current, arr[index])
        backtrack(index+1, current)
        // এলিমেন্ট বাদ দিয়ে রিকার্স করা (ব্যাকট্র্যাক)
        current = current[:len(current)-1]
        backtrack(index+1, current)
    }
    
    backtrack(0, []int{})
    return result
}

// generateSubsets([]int{1, 2, 3})
```

</details>

### ৫. Permutations
```cpp
// #include <vector>

void backtrack(std::vector<int>& current, std::vector<int>& remaining,
               std::vector<std::vector<int>>& result) {
    if (remaining.empty()) {
        result.push_back(current);
        return;
    }
    
    for (int i = 0; i < remaining.size(); i++) {
        current.push_back(remaining[i]);
        std::vector<int> new_remaining;
        for (int j = 0; j < remaining.size(); j++) {
            if (j != i) new_remaining.push_back(remaining[j]);
        }
        backtrack(current, new_remaining, result);
        current.pop_back();
    }
}

std::vector<std::vector<int>> permutations(std::vector<int>& arr) {
    std::vector<std::vector<int>> result;
    std::vector<int> current;
    backtrack(current, arr, result);
    return result;
}
```

<details>
<summary>🐍 Python</summary>

```python
# পারমুটেশন জেনারেশন - সব সম্ভাব্য সাজানোর ক্রম বের করে
# ব্যাকট্র্যাকিং দিয়ে প্রতিটি পজিশনে প্রতিটি এলিমেন্ট বসানোর চেষ্টা করে
from typing import List

def permutations(arr: List[int]) -> List[List[int]]:
    result = []
    
    def backtrack(current: List[int], remaining: List[int]):
        # বেস কেস: কোন এলিমেন্ট বাকি নেই
        if not remaining:
            result.append(current[:])
            return
        
        # প্রতিটি বাকি এলিমেন্টকে পরবর্তী পজিশনে বসানোর চেষ্টা
        for i in range(len(remaining)):
            current.append(remaining[i])
            new_remaining = remaining[:i] + remaining[i+1:]
            backtrack(current, new_remaining)
            current.pop()  # ব্যাকট্র্যাক
    
    backtrack([], arr)
    return result

# permutations([1, 2, 3])
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// পারমুটেশন জেনারেশন - সব সম্ভাব্য সাজানোর ক্রম বের করে
// ব্যাকট্র্যাকিং দিয়ে প্রতিটি পজিশনে প্রতিটি এলিমেন্ট বসানোর চেষ্টা করে
fn backtrack(current: &mut Vec<i32>, remaining: &mut Vec<i32>, result: &mut Vec<Vec<i32>>) {
    // বেস কেস: কোন এলিমেন্ট বাকি নেই
    if remaining.is_empty() {
        result.push(current.clone());
        return;
    }
    
    // প্রতিটি বাকি এলিমেন্টকে পরবর্তী পজিশনে বসানোর চেষ্টা
    for i in 0..remaining.len() {
        current.push(remaining[i]);
        let mut new_remaining: Vec<i32> = remaining.iter()
            .enumerate()
            .filter(|&(j, _)| j != i)
            .map(|(_, &v)| v)
            .collect();
        backtrack(current, &mut new_remaining, result);
        current.pop();  // ব্যাকট্র্যাক
    }
}

fn permutations(arr: &mut Vec<i32>) -> Vec<Vec<i32>> {
    let mut result = Vec::new();
    let mut current = Vec::new();
    backtrack(&mut current, arr, &mut result);
    result
}

// permutations(&mut vec![1, 2, 3])
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// পারমুটেশন জেনারেশন - সব সম্ভাব্য সাজানোর ক্রম বের করে
// ব্যাকট্র্যাকিং দিয়ে প্রতিটি পজিশনে প্রতিটি এলিমেন্ট বসানোর চেষ্টা করে
func permutations(arr []int) [][]int {
    var result [][]int
    
    var backtrack func(current, remaining []int)
    backtrack = func(current, remaining []int) {
        // বেস কেস: কোন এলিমেন্ট বাকি নেই
        if len(remaining) == 0 {
            temp := make([]int, len(current))
            copy(temp, current)
            result = append(result, temp)
            return
        }
        
        // প্রতিটি বাকি এলিমেন্টকে পরবর্তী পজিশনে বসানোর চেষ্টা
        for i := 0; i < len(remaining); i++ {
            current = append(current, remaining[i])
            // নতুন remaining তৈরি করা (i-তম এলিমেন্ট বাদ দিয়ে)
            newRemaining := make([]int, 0, len(remaining)-1)
            for j := 0; j < len(remaining); j++ {
                if j != i {
                    newRemaining = append(newRemaining, remaining[j])
                }
            }
            backtrack(current, newRemaining)
            current = current[:len(current)-1]  // ব্যাকট্র্যাক
        }
    }
    
    backtrack([]int{}, arr)
    return result
}

// permutations([]int{1, 2, 3})
```

</details>

---

## 📝 প্র্যাকটিস প্রবলেম

| # | প্রবলেম | ডিফিকাল্টি |
|---|---------|-----------|
| 1 | [Pow(x, n)](https://leetcode.com/problems/powx-n/) | Medium |
| 2 | [Subsets](https://leetcode.com/problems/subsets/) | Medium |
| 3 | [Permutations](https://leetcode.com/problems/permutations/) | Medium |
| 4 | [N-Queens](https://leetcode.com/problems/n-queens/) | Hard |
