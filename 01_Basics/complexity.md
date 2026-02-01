# ⏱ টাইম ও স্পেস কমপ্লেক্সিটি (Time & Space Complexity)

## 🤔 এটা কি?
কোন অ্যালগরিদম কত দ্রুত কাজ করে (Time) এবং মেমোরিতে কতটুকু জায়গা নেয় (Space), তা মাপার উপায় হলো Complexity Analysis। এটি প্রোগ্রামিং ইন্টারভিউতে অত্যন্ত গুরুত্বপূর্ণ।

## 🎯 কেন শেখা দরকার?
- ✅ অ্যালগরিদম তুলনা করতে
- ✅ কোড অপটিমাইজ করতে
- ✅ বড় ডাটাসেটে পারফরম্যান্স বুঝতে
- ✅ ইন্টারভিউতে জিজ্ঞাসা করা হয়

---

## 📉 Asymptotic Notations

### ১. Big O Notation (O) - Worst Case
সবচেয়ে বেশি ব্যবহৃত। **সবচেয়ে খারাপ পরিস্থিতিতে** কোড কেমন পারফর্ম করবে তা বোঝায়।

### ২. Omega Notation (Ω) - Best Case
**সবচেয়ে ভালো পরিস্থিতিতে** কোড কেমন পারফর্ম করবে।

### ৩. Theta Notation (Θ) - Average Case
**গড় পরিস্থিতিতে** কোড কেমন পারফর্ম করবে।

> 💡 **মনে রাখুন:** ইন্টারভিউতে সাধারণত Big O (Worst Case) জিজ্ঞাসা করা হয়।

---

## 📊 সাধারণ কমপ্লেক্সিটি চার্ট (ভালো থেকে খারাপ)

| Notation | Name | উদাহরণ | 1000 এলিমেন্টে অপারেশন |
|---|---|---|---|
| **O(1)** | Constant | অ্যারের ইনডেক্স অ্যাক্সেস | 1 |
| **O(log n)** | Logarithmic | বাইনারি সার্চ | ~10 |
| **O(n)** | Linear | একটা লুপ | 1,000 |
| **O(n log n)** | Log Linear | মার্জ সর্ট, কুইক সর্ট | ~10,000 |
| **O(n²)** | Quadratic | নেস্টেড লুপ | 1,000,000 |
| **O(n³)** | Cubic | ট্রিপল নেস্টেড লুপ | 1,000,000,000 |
| **O(2ⁿ)** | Exponential | রিকার্সিভ ফিবোনাচ্চি | 🔥 অকল্পনীয় |
| **O(n!)** | Factorial | সব পারমুটেশন জেনারেট | 💀 অসম্ভব |

### 📈 গ্রাফিক্যাল ভিউ (দ্রুততার ক্রম)
```
O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ) < O(n!)
 👑        🚀        ✅        👍           ⚠️       ❌        💀
Best                                                        Worst
```

---

## 💻 কোড উদাহরণ (Python)

### O(1) - Constant Time

<details>
<summary>🐍 Python</summary>

```python
def check_first_element(arr):
    """
    ইনপুট যত বড়ই হোক, এটি শুধু প্রথম উপাদান চেক করে।
    Time: O(1), Space: O(1)
    """
    if len(arr) > 0:
        return arr[0]
    return None

# অ্যারে 10 এলিমেন্টের হোক বা 10 মিলিয়ন, সময় একই
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// ইনপুট যত বড়ই হোক, এটি শুধু প্রথম উপাদান চেক করে।
// Time: O(1), Space: O(1)
fn check_first_element(arr: &[i32]) -> Option<i32> {
    if !arr.is_empty() {
        return Some(arr[0]);
    }
    None
}

// অ্যারে 10 এলিমেন্টের হোক বা 10 মিলিয়ন, সময় একই
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// ইনপুট যত বড়ই হোক, এটি শুধু প্রথম উপাদান চেক করে।
// Time: O(1), Space: O(1)
func checkFirstElement(arr []int) *int {
    if len(arr) > 0 {
        return &arr[0]
    }
    return nil
}

// অ্যারে 10 এলিমেন্টের হোক বা 10 মিলিয়ন, সময় একই
```

</details>

### O(log n) - Logarithmic Time

<details>
<summary>🐍 Python</summary>

```python
def binary_search(arr, target):
    """
    প্রতি স্টেপে ডাটা অর্ধেক হয়ে যায়।
    Time: O(log n), Space: O(1)
    """
    left, right = 0, len(arr) - 1
    
    while left <= right:
        mid = (left + right) // 2
        if arr[mid] == target:
            return mid  # পাওয়া গেছে
        elif arr[mid] < target:
            left = mid + 1  # ডান দিকে খুঁজো
        else:
            right = mid - 1  # বাম দিকে খুঁজো
    return -1

# 1000 এলিমেন্টে সর্বোচ্চ 10 বার লুপ ঘুরবে (log₂1000 ≈ 10)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// প্রতি স্টেপে ডাটা অর্ধেক হয়ে যায়।
// Time: O(log n), Space: O(1)
fn binary_search(arr: &[i32], target: i32) -> i32 {
    let mut left = 0i32;
    let mut right = arr.len() as i32 - 1;
    
    while left <= right {
        let mid = left + (right - left) / 2;
        if arr[mid as usize] == target {
            return mid; // পাওয়া গেছে
        } else if arr[mid as usize] < target {
            left = mid + 1; // ডান দিকে খুঁজো
        } else {
            right = mid - 1; // বাম দিকে খুঁজো
        }
    }
    -1
}

// 1000 এলিমেন্টে সর্বোচ্চ 10 বার লুপ ঘুরবে (log₂1000 ≈ 10)
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// প্রতি স্টেপে ডাটা অর্ধেক হয়ে যায়।
// Time: O(log n), Space: O(1)
func binarySearch(arr []int, target int) int {
    left, right := 0, len(arr)-1
    
    for left <= right {
        mid := left + (right-left)/2
        if arr[mid] == target {
            return mid // পাওয়া গেছে
        } else if arr[mid] < target {
            left = mid + 1 // ডান দিকে খুঁজো
        } else {
            right = mid - 1 // বাম দিকে খুঁজো
        }
    }
    return -1
}

// 1000 এলিমেন্টে সর্বোচ্চ 10 বার লুপ ঘুরবে (log₂1000 ≈ 10)
```

</details>

### O(n) - Linear Time

<details>
<summary>🐍 Python</summary>

```python
def find_max(arr):
    """
    সব এলিমেন্ট একবার করে চেক করতে হয়।
    Time: O(n), Space: O(1)
    """
    if not arr:
        return None
    
    max_val = arr[0]  # প্রথম এলিমেন্ট দিয়ে শুরু
    for num in arr:
        if num > max_val:
            max_val = num  # বড় পেলে আপডেট
    return max_val

# 1000 এলিমেন্টে 1000 বার লুপ ঘুরবে
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// সব এলিমেন্ট একবার করে চেক করতে হয়।
// Time: O(n), Space: O(1)
fn find_max(arr: &[i32]) -> Option<i32> {
    if arr.is_empty() {
        return None;
    }
    
    let mut max_val = arr[0]; // প্রথম এলিমেন্ট দিয়ে শুরু
    for &num in arr {
        if num > max_val {
            max_val = num; // বড় পেলে আপডেট
        }
    }
    Some(max_val)
}

// 1000 এলিমেন্টে 1000 বার লুপ ঘুরবে
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// সব এলিমেন্ট একবার করে চেক করতে হয়।
// Time: O(n), Space: O(1)
func findMax(arr []int) *int {
    if len(arr) == 0 {
        return nil
    }
    
    maxVal := arr[0] // প্রথম এলিমেন্ট দিয়ে শুরু
    for _, num := range arr {
        if num > maxVal {
            maxVal = num // বড় পেলে আপডেট
        }
    }
    return &maxVal
}

// 1000 এলিমেন্টে 1000 বার লুপ ঘুরবে
```

</details>

### O(n log n) - Log Linear Time

<details>
<summary>🐍 Python</summary>

```python
def merge_sort(arr):
    """
    Divide & Conquer: ভাগ করতে log n, মার্জ করতে n
    Time: O(n log n), Space: O(n)
    """
    if len(arr) <= 1:
        return arr
    
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])   # বাম অর্ধেক সর্ট
    right = merge_sort(arr[mid:])  # ডান অর্ধেক সর্ট
    
    return merge(left, right)

def merge(left, right):
    """দুটি সর্টেড অ্যারে মার্জ করা"""
    result = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    result.extend(left[i:])
    result.extend(right[j:])
    return result
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// Divide & Conquer: ভাগ করতে log n, মার্জ করতে n
// Time: O(n log n), Space: O(n)
fn merge_sort(arr: Vec<i32>) -> Vec<i32> {
    if arr.len() <= 1 {
        return arr;
    }
    
    let mid = arr.len() / 2;
    let left = merge_sort(arr[..mid].to_vec());  // বাম অর্ধেক সর্ট
    let right = merge_sort(arr[mid..].to_vec()); // ডান অর্ধেক সর্ট
    
    merge(&left, &right)
}

// দুটি সর্টেড অ্যারে মার্জ করা
fn merge(left: &[i32], right: &[i32]) -> Vec<i32> {
    let mut result = Vec::new();
    let (mut i, mut j) = (0, 0);
    
    while i < left.len() && j < right.len() {
        if left[i] <= right[j] {
            result.push(left[i]);
            i += 1;
        } else {
            result.push(right[j]);
            j += 1;
        }
    }
    
    result.extend_from_slice(&left[i..]);
    result.extend_from_slice(&right[j..]);
    result
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// Divide & Conquer: ভাগ করতে log n, মার্জ করতে n
// Time: O(n log n), Space: O(n)
func mergeSort(arr []int) []int {
    if len(arr) <= 1 {
        return arr
    }
    
    mid := len(arr) / 2
    left := mergeSort(arr[:mid])  // বাম অর্ধেক সর্ট
    right := mergeSort(arr[mid:]) // ডান অর্ধেক সর্ট
    
    return merge(left, right)
}

// দুটি সর্টেড অ্যারে মার্জ করা
func merge(left, right []int) []int {
    result := []int{}
    i, j := 0, 0
    
    for i < len(left) && j < len(right) {
        if left[i] <= right[j] {
            result = append(result, left[i])
            i++
        } else {
            result = append(result, right[j])
            j++
        }
    }
    
    result = append(result, left[i:]...)
    result = append(result, right[j:]...)
    return result
}
```

</details>

### O(n²) - Quadratic Time

<details>
<summary>🐍 Python</summary>

```python
def print_all_pairs(arr):
    """
    নেস্টেড লুপ - প্রতিটি উপাদানের সাথে প্রতিটি।
    Time: O(n²), Space: O(1)
    """
    for i in arr:
        for j in arr:
            print(i, j)  # প্রতিটি জোড়া প্রিন্ট

# 1000 এলিমেন্টে 1000 × 1000 = 1,000,000 বার প্রিন্ট হবে
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// নেস্টেড লুপ - প্রতিটি উপাদানের সাথে প্রতিটি।
// Time: O(n²), Space: O(1)
fn print_all_pairs(arr: &[i32]) {
    for &i in arr {
        for &j in arr {
            println!("{} {}", i, j); // প্রতিটি জোড়া প্রিন্ট
        }
    }
}

// 1000 এলিমেন্টে 1000 × 1000 = 1,000,000 বার প্রিন্ট হবে
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// নেস্টেড লুপ - প্রতিটি উপাদানের সাথে প্রতিটি।
// Time: O(n²), Space: O(1)
func printAllPairs(arr []int) {
    for _, i := range arr {
        for _, j := range arr {
            fmt.Println(i, j) // প্রতিটি জোড়া প্রিন্ট
        }
    }
}

// 1000 এলিমেন্টে 1000 × 1000 = 1,000,000 বার প্রিন্ট হবে
```

</details>

### O(2ⁿ) - Exponential Time

<details>
<summary>🐍 Python</summary>

```python
def fibonacci_recursive(n):
    """
    প্রতি কলে দুটি করে নতুন কল - এক্সপোনেনশিয়াল গ্রোথ।
    Time: O(2ⁿ), Space: O(n) - Call Stack
    ⚠️ n > 40 হলে অনেক স্লো হয়ে যায়!
    """
    if n <= 1:
        return n
    # দুইটা recursive call - এক্সপোনেনশিয়াল!
    return fibonacci_recursive(n-1) + fibonacci_recursive(n-2)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// প্রতি কলে দুটি করে নতুন কল - এক্সপোনেনশিয়াল গ্রোথ।
// Time: O(2ⁿ), Space: O(n) - Call Stack
// ⚠️ n > 40 হলে অনেক স্লো হয়ে যায়!
fn fibonacci_recursive(n: u32) -> u64 {
    if n <= 1 {
        return n as u64;
    }
    // দুইটা recursive call - এক্সপোনেনশিয়াল!
    fibonacci_recursive(n - 1) + fibonacci_recursive(n - 2)
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// প্রতি কলে দুটি করে নতুন কল - এক্সপোনেনশিয়াল গ্রোথ।
// Time: O(2ⁿ), Space: O(n) - Call Stack
// ⚠️ n > 40 হলে অনেক স্লো হয়ে যায়!
func fibonacciRecursive(n int) int {
    if n <= 1 {
        return n
    }
    // দুইটা recursive call - এক্সপোনেনশিয়াল!
    return fibonacciRecursive(n-1) + fibonacciRecursive(n-2)
}
```

</details>

---

## 🧠 স্পেস কমপ্লেক্সিটি (Space Complexity)

মেমোরি কত দরকার তা বোঝায়।

### উদাহরণ:

<details>
<summary>🐍 Python</summary>

```python
# O(1) Space - কোনো এক্সট্রা মেমোরি লাগছে না
def sum_array(arr):
    total = 0  # শুধু একটি variable
    for num in arr:
        total += num
    return total

# O(n) Space - ইনপুট সাইজের সমান নতুন অ্যারে
def double_array(arr):
    result = []  # নতুন অ্যারে তৈরি
    for num in arr:
        result.append(num * 2)
    return result

# O(n) Space - Recursion Call Stack
def factorial(n):
    if n <= 1:
        return 1
    return n * factorial(n - 1)  # প্রতিটি কল স্ট্যাকে জমা হয়
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// O(1) Space - কোনো এক্সট্রা মেমোরি লাগছে না
fn sum_array(arr: &[i32]) -> i32 {
    let mut total = 0; // শুধু একটি variable
    for &num in arr {
        total += num;
    }
    total
}

// O(n) Space - ইনপুট সাইজের সমান নতুন অ্যারে
fn double_array(arr: &[i32]) -> Vec<i32> {
    let mut result = Vec::new(); // নতুন অ্যারে তৈরি
    for &num in arr {
        result.push(num * 2);
    }
    result
}

// O(n) Space - Recursion Call Stack
fn factorial(n: u64) -> u64 {
    if n <= 1 {
        return 1;
    }
    n * factorial(n - 1) // প্রতিটি কল স্ট্যাকে জমা হয়
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// O(1) Space - কোনো এক্সট্রা মেমোরি লাগছে না
func sumArray(arr []int) int {
    total := 0 // শুধু একটি variable
    for _, num := range arr {
        total += num
    }
    return total
}

// O(n) Space - ইনপুট সাইজের সমান নতুন অ্যারে
func doubleArray(arr []int) []int {
    result := []int{} // নতুন অ্যারে তৈরি
    for _, num := range arr {
        result = append(result, num*2)
    }
    return result
}

// O(n) Space - Recursion Call Stack
func factorial(n int) int {
    if n <= 1 {
        return 1
    }
    return n * factorial(n-1) // প্রতিটি কল স্ট্যাকে জমা হয়
}
```

</details>

---

## 🔥 কমপ্লেক্সিটি হিসাব করার নিয়ম

### ১. ড্রপ দ্য কনস্ট্যান্ট
```python
# O(2n) → O(n)
for i in range(n):
    print(i)
for i in range(n):
    print(i)
# দুইটা লুপ, কিন্তু O(n)
```

### ২. ড্রপ দ্য নন-ডমিন্যান্ট টার্ম
```python
# O(n² + n) → O(n²)
for i in range(n):
    for j in range(n):
        print(i, j)  # O(n²)

for i in range(n):
    print(i)  # O(n)
# মোট: O(n² + n) = O(n²), n² ডমিনেট করে
```

### ৩. বিভিন্ন ইনপুটের জন্য বিভিন্ন ভেরিয়েবল
```python
def print_two_arrays(arr1, arr2):  # O(a + b)
    for i in arr1:
        print(i)  # O(a)
    for j in arr2:
        print(j)  # O(b)
```

---

## 📝 প্র্যাকটিস প্রবলেম

1. নিচের কোডের টাইম কমপ্লেক্সিটি কত?
```python
def mystery(n):
    i = 1
    while i < n:
        print(i)
        i = i * 2
```
<details>
<summary>উত্তর দেখুন</summary>
O(log n) - কারণ i প্রতিবার দ্বিগুণ হচ্ছে
</details>

2. নিচের কোডের কমপ্লেক্সিটি কত?
```python
def func(n):
    for i in range(n):
        for j in range(i):
            print(i, j)
```
<details>
<summary>উত্তর দেখুন</summary>
O(n²) - Inner loop গড়ে n/2 বার চলে, তাই n × (n/2) = O(n²)
</details>

---

## 🎯 ইন্টারভিউ টিপস

| প্রশ্ন শুনলে | চিন্তা করুন |
|------------|------------|
| "Optimize করুন" | কম কমপ্লেক্সিটির সল্যুশন খুঁজুন |
| "O(1) space এ করুন" | In-place অপারেশন করুন |
| "Trade-off বলুন" | Time vs Space ব্যালান্স করুন |

---

## 📚 আরও পড়ুন
- [Big O Cheat Sheet](https://www.bigocheatsheet.com/)
- [Visualizing Algorithms](https://visualgo.net/)
