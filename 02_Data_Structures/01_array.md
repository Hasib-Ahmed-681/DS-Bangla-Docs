# 📦 অ্যারে (Array)

## 🤔 এটা কি?
অ্যারে হলো একই ধরণের ডাটার কালেকশন যা মেমোরিতে পাশাপাশি (contiguous) থাকে। এটি সবচেয়ে মৌলিক এবং বহুল ব্যবহৃত ডাটা স্ট্রাকচার।

## 🎯 কেন অ্যারে ব্যবহার করবো?
- ✅ Random Access - যেকোনো এলিমেন্ট O(1) এ পাওয়া যায়
- ✅ Cache Friendly - মেমোরিতে পাশাপাশি থাকে
- ✅ সহজ ইমপ্লিমেন্টেশন
- ✅ বেশিরভাগ অ্যালগরিদমের ভিত্তি

---

## ✅ অপারেশন এবং কমপ্লেক্সিটি

| অপারেশন | Time Complexity | বিস্তারিত |
|---------|-----------------|----------|
| **Access** | O(1) | ইনডেক্স দিয়ে সরাসরি অ্যাক্সেস |
| **Search (Unsorted)** | O(n) | লিনিয়ার সার্চ |
| **Search (Sorted)** | O(log n) | বাইনারি সার্চ |
| **Insert (End)** | O(1) amortized | Dynamic array তে |
| **Insert (Middle)** | O(n) | এলিমেন্ট শিফট করতে হয় |
| **Delete (End)** | O(1) | শেষ থেকে রিমুভ |
| **Delete (Middle)** | O(n) | এলিমেন্ট শিফট করতে হয় |

---

## 💻 কোড উদাহরণ

### ১. অ্যারে তৈরি ও বেসিক অপারেশন

<details>
<summary>🐍 Python</summary>

```python
# অ্যারে/লিস্ট তৈরি
arr = [10, 20, 30, 40, 50]

# অ্যাক্সেস - O(1)
print(arr[0])       # Output: 10 (প্রথম এলিমেন্ট)
print(arr[-1])      # Output: 50 (শেষ এলিমেন্ট)

# দৈর্ঘ্য বের করা
print(len(arr))     # Output: 5

# এলিমেন্ট যোগ করা
arr.append(60)              # শেষে যোগ - O(1) amortized
arr.insert(0, 5)            # শুরুতে যোগ - O(n)

# এলিমেন্ট রিমুভ করা
arr.pop()                   # শেষ থেকে রিমুভ - O(1)
arr.remove(20)              # নির্দিষ্ট এলিমেন্ট রিমুভ - O(n)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
fn main() {
    // অ্যারে/ভেক্টর তৈরি
    let mut arr = vec![10, 20, 30, 40, 50];
    
    // অ্যাক্সেস - O(1)
    println!("{}", arr[0]);            // Output: 10 (প্রথম এলিমেন্ট)
    println!("{}", arr[arr.len()-1]);  // Output: 50 (শেষ এলিমেন্ট)
    
    // দৈর্ঘ্য বের করা
    println!("{}", arr.len());         // Output: 5
    
    // এলিমেন্ট যোগ করা
    arr.push(60);                      // শেষে যোগ - O(1) amortized
    arr.insert(0, 5);                  // শুরুতে যোগ - O(n)
    
    // এলিমেন্ট রিমুভ করা
    arr.pop();                         // শেষ থেকে রিমুভ - O(1)
    if let Some(pos) = arr.iter().position(|&x| x == 20) {
        arr.remove(pos);               // নির্দিষ্ট এলিমেন্ট রিমুভ - O(n)
    }
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
package main

import "fmt"

func main() {
    // অ্যারে/স্লাইস তৈরি
    arr := []int{10, 20, 30, 40, 50}
    
    // অ্যাক্সেস - O(1)
    fmt.Println(arr[0])           // Output: 10 (প্রথম এলিমেন্ট)
    fmt.Println(arr[len(arr)-1])  // Output: 50 (শেষ এলিমেন্ট)
    
    // দৈর্ঘ্য বের করা
    fmt.Println(len(arr))         // Output: 5
    
    // এলিমেন্ট যোগ করা
    arr = append(arr, 60)         // শেষে যোগ - O(1) amortized
    arr = append([]int{5}, arr...)  // শুরুতে যোগ - O(n)
    
    // এলিমেন্ট রিমুভ করা
    arr = arr[:len(arr)-1]        // শেষ থেকে রিমুভ - O(1)
    // নির্দিষ্ট এলিমেন্ট রিমুভ
    for i, v := range arr {
        if v == 20 {
            arr = append(arr[:i], arr[i+1:]...)
            break
        }
    }
}
```

</details>

### ২. অ্যারে ট্রাভার্সাল (Array Traversal)

<details>
<summary>🐍 Python</summary>

```python
arr = [10, 20, 30, 40, 50]

# Method 1: Direct iteration - সরাসরি লুপ
print("Method 1:")
for num in arr:
    print(num)

# Method 2: With index - ইনডেক্স সহ
print("\nMethod 2:")
for i, num in enumerate(arr):
    print(f"Index {i}: {num}")

# Method 3: Range দিয়ে
print("\nMethod 3:")
for i in range(len(arr)):
    print(f"Index {i}: {arr[i]}")
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
fn main() {
    let arr = vec![10, 20, 30, 40, 50];
    
    // Method 1: Direct iteration - সরাসরি লুপ
    println!("Method 1:");
    for num in &arr {
        println!("{}", num);
    }
    
    // Method 2: With index - ইনডেক্স সহ
    println!("\nMethod 2:");
    for (i, num) in arr.iter().enumerate() {
        println!("Index {}: {}", i, num);
    }
    
    // Method 3: Range দিয়ে
    println!("\nMethod 3:");
    for i in 0..arr.len() {
        println!("Index {}: {}", i, arr[i]);
    }
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
package main

import "fmt"

func main() {
    arr := []int{10, 20, 30, 40, 50}
    
    // Method 1: Direct iteration - সরাসরি লুপ
    fmt.Println("Method 1:")
    for _, num := range arr {
        fmt.Println(num)
    }
    
    // Method 2: With index - ইনডেক্স সহ
    fmt.Println("\nMethod 2:")
    for i, num := range arr {
        fmt.Printf("Index %d: %d\n", i, num)
    }
    
    // Method 3: Traditional loop
    fmt.Println("\nMethod 3:")
    for i := 0; i < len(arr); i++ {
        fmt.Printf("Index %d: %d\n", i, arr[i])
    }
}
```

</details>

### ৩. এলিমেন্ট খোঁজা (Linear Search)

<details>
<summary>🐍 Python</summary>

```python
def linear_search(arr, target):
    """লিনিয়ার সার্চ: একে একে সব এলিমেন্ট চেক করে
    Time: O(n), Space: O(1)"""
    for i in range(len(arr)):
        if arr[i] == target:
            return i  # ইনডেক্স রিটার্ন
    return -1  # না পাওয়া গেলে

numbers = [5, 2, 9, 1, 7]
print(linear_search(numbers, 9))   # Output: 2
print(linear_search(numbers, 10))  # Output: -1
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// লিনিয়ার সার্চ: একে একে সব এলিমেন্ট চেক করে
// Time: O(n), Space: O(1)
fn linear_search(arr: &[i32], target: i32) -> i32 {
    for i in 0..arr.len() {
        if arr[i] == target {
            return i as i32;  // ইনডেক্স রিটার্ন
        }
    }
    -1  // না পাওয়া গেলে
}

fn main() {
    let numbers = vec![5, 2, 9, 1, 7];
    println!("{}", linear_search(&numbers, 9));   // Output: 2
    println!("{}", linear_search(&numbers, 10));  // Output: -1
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// লিনিয়ার সার্চ: একে একে সব এলিমেন্ট চেক করে
// Time: O(n), Space: O(1)
func linearSearch(arr []int, target int) int {
    for i := 0; i < len(arr); i++ {
        if arr[i] == target {
            return i  // ইনডেক্স রিটার্ন
        }
    }
    return -1  // না পাওয়া গেলে
}

func main() {
    numbers := []int{5, 2, 9, 1, 7}
    fmt.Println(linearSearch(numbers, 9))   // Output: 2
    fmt.Println(linearSearch(numbers, 10))  // Output: -1
}
```

</details>

---

## 🔥 গুরুত্বপূর্ণ অ্যারে টেকনিক

### ৪. Two Pointer Technique

<details>
<summary>🐍 Python</summary>

```python
def two_sum_sorted(arr, target):
    """সর্টেড অ্যারেতে দুটি সংখ্যা খুঁজুন যাদের যোগফল target
    Time: O(n), Space: O(1)"""
    left, right = 0, len(arr) - 1
    
    while left < right:
        current_sum = arr[left] + arr[right]
        
        if current_sum == target:
            return [left, right]
        elif current_sum < target:
            left += 1   # বড় সংখ্যা দরকার
        else:
            right -= 1  # ছোট সংখ্যা দরকার
    
    return [-1, -1]

# উদাহরণ
arr = [1, 2, 3, 4, 6, 8, 9]
result = two_sum_sorted(arr, 10)
print(result)  # Output: [1, 6] → 2 + 8 = 10
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// সর্টেড অ্যারেতে দুটি সংখ্যা খুঁজুন যাদের যোগফল target
// Time: O(n), Space: O(1)
fn two_sum_sorted(arr: &[i32], target: i32) -> [i32; 2] {
    let mut left = 0i32;
    let mut right = arr.len() as i32 - 1;
    
    while left < right {
        let current_sum = arr[left as usize] + arr[right as usize];
        
        if current_sum == target {
            return [left, right];
        } else if current_sum < target {
            left += 1;   // বড় সংখ্যা দরকার
        } else {
            right -= 1;  // ছোট সংখ্যা দরকার
        }
    }
    
    [-1, -1]
}

fn main() {
    let arr = vec![1, 2, 3, 4, 6, 8, 9];
    let result = two_sum_sorted(&arr, 10);
    println!("{:?}", result);  // Output: [1, 6] → 2 + 8 = 10
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// সর্টেড অ্যারেতে দুটি সংখ্যা খুঁজুন যাদের যোগফল target
// Time: O(n), Space: O(1)
func twoSumSorted(arr []int, target int) []int {
    left, right := 0, len(arr)-1
    
    for left < right {
        currentSum := arr[left] + arr[right]
        
        if currentSum == target {
            return []int{left, right}
        } else if currentSum < target {
            left++   // বড় সংখ্যা দরকার
        } else {
            right--  // ছোট সংখ্যা দরকার
        }
    }
    
    return []int{-1, -1}
}

func main() {
    arr := []int{1, 2, 3, 4, 6, 8, 9}
    result := twoSumSorted(arr, 10)
    fmt.Println(result)  // Output: [1 6] → 2 + 8 = 10
}
```

</details>

### ৫. Sliding Window Technique

<details>
<summary>🐍 Python</summary>

```python
def max_sum_subarray(arr, k):
    """k সাইজের সাবঅ্যারের মধ্যে সর্বোচ্চ যোগফল খুঁজুন
    Time: O(n), Space: O(1)"""
    if len(arr) < k:
        return -1
    
    # প্রথম window এর যোগফল
    window_sum = sum(arr[:k])
    max_sum = window_sum
    
    # Window স্লাইড করা
    for i in range(k, len(arr)):
        # নতুন এলিমেন্ট যোগ, পুরাতন বাদ
        window_sum = window_sum + arr[i] - arr[i - k]
        max_sum = max(max_sum, window_sum)
    
    return max_sum

arr = [2, 1, 5, 1, 3, 2]
print(max_sum_subarray(arr, 3))  # Output: 9 (5+1+3)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// k সাইজের সাবঅ্যারের মধ্যে সর্বোচ্চ যোগফল খুঁজুন
// Time: O(n), Space: O(1)
fn max_sum_subarray(arr: &[i32], k: usize) -> i32 {
    if arr.len() < k {
        return -1;
    }
    
    // প্রথম window এর যোগফল
    let mut window_sum: i32 = arr[..k].iter().sum();
    let mut max_sum = window_sum;
    
    // Window স্লাইড করা
    for i in k..arr.len() {
        // নতুন এলিমেন্ট যোগ, পুরাতন বাদ
        window_sum = window_sum + arr[i] - arr[i - k];
        max_sum = max_sum.max(window_sum);
    }
    
    max_sum
}

fn main() {
    let arr = vec![2, 1, 5, 1, 3, 2];
    println!("{}", max_sum_subarray(&arr, 3));  // Output: 9 (5+1+3)
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// k সাইজের সাবঅ্যারের মধ্যে সর্বোচ্চ যোগফল খুঁজুন
// Time: O(n), Space: O(1)
func maxSumSubarray(arr []int, k int) int {
    if len(arr) < k {
        return -1
    }
    
    // প্রথম window এর যোগফল
    windowSum := 0
    for i := 0; i < k; i++ {
        windowSum += arr[i]
    }
    maxSum := windowSum
    
    // Window স্লাইড করা
    for i := k; i < len(arr); i++ {
        // নতুন এলিমেন্ট যোগ, পুরাতন বাদ
        windowSum = windowSum + arr[i] - arr[i-k]
        if windowSum > maxSum {
            maxSum = windowSum
        }
    }
    
    return maxSum
}

func main() {
    arr := []int{2, 1, 5, 1, 3, 2}
    fmt.Println(maxSumSubarray(arr, 3))  // Output: 9 (5+1+3)
}
```

</details>

### ৬. Prefix Sum

<details>
<summary>🐍 Python</summary>

```python
def prefix_sum(arr):
    """Prefix Sum Array তৈরি করা
    prefix[i] = arr[0] + arr[1] + ... + arr[i]"""
    n = len(arr)
    prefix = [0] * n
    prefix[0] = arr[0]
    
    for i in range(1, n):
        prefix[i] = prefix[i-1] + arr[i]
    
    return prefix

def range_sum(prefix, left, right):
    """L থেকে R পর্যন্ত যোগফল O(1) এ বের করা"""
    if left == 0:
        return prefix[right]
    return prefix[right] - prefix[left - 1]

arr = [3, 4, 2, 5, 1]
prefix = prefix_sum(arr)
print(f"Prefix: {prefix}")           # [3, 7, 9, 14, 15]
print(f"Sum(1,3): {range_sum(prefix, 1, 3)}")  # 4+2+5 = 11
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// Prefix Sum Array তৈরি করা
// prefix[i] = arr[0] + arr[1] + ... + arr[i]
fn prefix_sum(arr: &[i32]) -> Vec<i32> {
    let n = arr.len();
    let mut prefix = vec![0; n];
    prefix[0] = arr[0];
    
    for i in 1..n {
        prefix[i] = prefix[i-1] + arr[i];
    }
    
    prefix
}

// L থেকে R পর্যন্ত যোগফল O(1) এ বের করা
fn range_sum(prefix: &[i32], left: usize, right: usize) -> i32 {
    if left == 0 {
        return prefix[right];
    }
    prefix[right] - prefix[left - 1]
}

fn main() {
    let arr = vec![3, 4, 2, 5, 1];
    let prefix = prefix_sum(&arr);
    println!("Prefix: {:?}", prefix);           // [3, 7, 9, 14, 15]
    println!("Sum(1,3): {}", range_sum(&prefix, 1, 3));  // 4+2+5 = 11
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// Prefix Sum Array তৈরি করা
// prefix[i] = arr[0] + arr[1] + ... + arr[i]
func prefixSum(arr []int) []int {
    n := len(arr)
    prefix := make([]int, n)
    prefix[0] = arr[0]
    
    for i := 1; i < n; i++ {
        prefix[i] = prefix[i-1] + arr[i]
    }
    
    return prefix
}

// L থেকে R পর্যন্ত যোগফল O(1) এ বের করা
func rangeSum(prefix []int, left, right int) int {
    if left == 0 {
        return prefix[right]
    }
    return prefix[right] - prefix[left-1]
}

func main() {
    arr := []int{3, 4, 2, 5, 1}
    prefix := prefixSum(arr)
    fmt.Printf("Prefix: %v\n", prefix)           // [3 7 9 14 15]
    fmt.Printf("Sum(1,3): %d\n", rangeSum(prefix, 1, 3))  // 4+2+5 = 11
}
```

</details>

---

## 🔢 2D Array (Matrix)

### 2D অ্যারে তৈরি ও ট্রাভার্সাল

<details>
<summary>🐍 Python</summary>

```python
# 2D অ্যারে তৈরি (3x3 Matrix)
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

# অ্যাক্সেস
print(matrix[0][0])  # Output: 1 (প্রথম row, প্রথম column)
print(matrix[1][2])  # Output: 6 (দ্বিতীয় row, তৃতীয় column)

# Row-wise ট্রাভার্সাল
print("Row-wise:")
for row in matrix:
    for element in row:
        print(element, end=" ")
    print()

# Column-wise ট্রাভার্সাল
print("\nColumn-wise:")
rows = len(matrix)
cols = len(matrix[0])
for j in range(cols):
    for i in range(rows):
        print(matrix[i][j], end=" ")
    print()
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
fn main() {
    // 2D অ্যারে তৈরি (3x3 Matrix)
    let matrix = vec![
        vec![1, 2, 3],
        vec![4, 5, 6],
        vec![7, 8, 9],
    ];
    
    // অ্যাক্সেস
    println!("{}", matrix[0][0]);  // Output: 1 (প্রথম row, প্রথম column)
    println!("{}", matrix[1][2]);  // Output: 6 (দ্বিতীয় row, তৃতীয় column)
    
    // Row-wise ট্রাভার্সাল
    println!("Row-wise:");
    for row in &matrix {
        for element in row {
            print!("{} ", element);
        }
        println!();
    }
    
    // Column-wise ট্রাভার্সাল
    println!("\nColumn-wise:");
    let rows = matrix.len();
    let cols = matrix[0].len();
    for j in 0..cols {
        for i in 0..rows {
            print!("{} ", matrix[i][j]);
        }
        println!();
    }
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
package main

import "fmt"

func main() {
    // 2D অ্যারে তৈরি (3x3 Matrix)
    matrix := [][]int{
        {1, 2, 3},
        {4, 5, 6},
        {7, 8, 9},
    }
    
    // অ্যাক্সেস
    fmt.Println(matrix[0][0])  // Output: 1 (প্রথম row, প্রথম column)
    fmt.Println(matrix[1][2])  // Output: 6 (দ্বিতীয় row, তৃতীয় column)
    
    // Row-wise ট্রাভার্সাল
    fmt.Println("Row-wise:")
    for _, row := range matrix {
        for _, element := range row {
            fmt.Print(element, " ")
        }
        fmt.Println()
    }
    
    // Column-wise ট্রাভার্সাল
    fmt.Println("\nColumn-wise:")
    rows := len(matrix)
    cols := len(matrix[0])
    for j := 0; j < cols; j++ {
        for i := 0; i < rows; i++ {
            fmt.Print(matrix[i][j], " ")
        }
        fmt.Println()
    }
}
```

</details>

### Matrix Rotation (90° Clockwise)

<details>
<summary>🐍 Python</summary>

```python
def rotate_90_clockwise(matrix):
    """Matrix কে 90 ডিগ্রি ঘড়ির কাঁটার দিকে ঘোরানো
    Time: O(n²), Space: O(1) in-place"""
    n = len(matrix)
    
    # Step 1: Transpose (row ↔ column)
    for i in range(n):
        for j in range(i, n):
            matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]
    
    # Step 2: Reverse each row
    for i in range(n):
        matrix[i].reverse()
    
    return matrix

matrix = [[1,2,3], [4,5,6], [7,8,9]]
rotate_90_clockwise(matrix)
print(matrix)  # Output: [[7,4,1], [8,5,2], [9,6,3]]
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// Matrix কে 90 ডিগ্রি ঘড়ির কাঁটার দিকে ঘোরানো
// Time: O(n²), Space: O(1) in-place
fn rotate_90_clockwise(matrix: &mut Vec<Vec<i32>>) {
    let n = matrix.len();
    
    // Step 1: Transpose (row ↔ column)
    for i in 0..n {
        for j in i..n {
            let temp = matrix[i][j];
            matrix[i][j] = matrix[j][i];
            matrix[j][i] = temp;
        }
    }
    
    // Step 2: Reverse each row
    for i in 0..n {
        matrix[i].reverse();
    }
}

fn main() {
    let mut matrix = vec![vec![1,2,3], vec![4,5,6], vec![7,8,9]];
    rotate_90_clockwise(&mut matrix);
    println!("{:?}", matrix);  // Output: [[7,4,1], [8,5,2], [9,6,3]]
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// Matrix কে 90 ডিগ্রি ঘড়ির কাঁটার দিকে ঘোরানো
// Time: O(n²), Space: O(1) in-place
func rotate90Clockwise(matrix [][]int) {
    n := len(matrix)
    
    // Step 1: Transpose (row ↔ column)
    for i := 0; i < n; i++ {
        for j := i; j < n; j++ {
            matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]
        }
    }
    
    // Step 2: Reverse each row
    for i := 0; i < n; i++ {
        for left, right := 0, n-1; left < right; left, right = left+1, right-1 {
            matrix[i][left], matrix[i][right] = matrix[i][right], matrix[i][left]
        }
    }
}

func main() {
    matrix := [][]int{{1,2,3}, {4,5,6}, {7,8,9}}
    rotate90Clockwise(matrix)
    fmt.Println(matrix)  // Output: [[7 4 1] [8 5 2] [9 6 3]]
}
```

</details>

---

## 🌟 রিয়েল-লাইফ ব্যবহার
- 📊 Database এর Record সংরক্ষণ
- 🖼️ Image Pixel Data
- 📈 Time Series Data
- 🎮 Game Board (Chess, Tic-Tac-Toe)
- 📝 Buffer/Cache Implementation

---

## 📝 প্র্যাকটিস প্রবলেম

| # | প্রবলেম | ডিফিকাল্টি | টপিক |
|---|---------|-----------|------|
| 1 | [Two Sum](https://leetcode.com/problems/two-sum/) | Easy | Hash Map |
| 2 | [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) | Easy | Sliding Window |
| 3 | [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) | Easy | Hash Set |
| 4 | [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) | Medium | Prefix |
| 5 | [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) | Medium | Kadane's Algo |
| 6 | [Rotate Image](https://leetcode.com/problems/rotate-image/) | Medium | Matrix |
| 7 | [3Sum](https://leetcode.com/problems/3sum/) | Medium | Two Pointers |

---

## 🎯 ইন্টারভিউ টিপস
- 🔍 সবার আগে জিজ্ঞেস করুন অ্যারে সর্টেড কিনা
- 📏 Edge Cases চেক করুন: Empty array, Single element
- 🔄 In-place করতে বললে Two Pointers চিন্তা করুন
- 💡 Brute Force দিয়ে শুরু করুন, তারপর Optimize করুন
