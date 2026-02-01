# 🔍 সর্টিং অ্যালগরিদম (Sorting Algorithms)

ডাটা ছোট থেকে বড় (Ascending) বা বড় থেকে ছোট (Descending) সাজানোই হলো সর্টিং। এটি প্রোগ্রামিং এর সবচেয়ে মৌলিক এবং গুরুত্বপূর্ণ অপারেশনগুলোর একটি।

## 📊 সর্টিং অ্যালগরিদম তুলনা

| Algorithm | Best Case | Average | Worst Case | Space | Stable | Method |
|-----------|-----------|---------|------------|-------|--------|--------|
| **Bubble Sort** | O(n) | O(n²) | O(n²) | O(1) | ✅ | Comparison |
| **Selection Sort** | O(n²) | O(n²) | O(n²) | O(1) | ❌ | Selection |
| **Insertion Sort** | O(n) | O(n²) | O(n²) | O(1) | ✅ | Insertion |
| **Merge Sort** | O(n log n) | O(n log n) | O(n log n) | O(n) | ✅ | Divide & Conquer |
| **Quick Sort** | O(n log n) | O(n log n) | O(n²) | O(log n) | ❌ | Divide & Conquer |
| **Heap Sort** | O(n log n) | O(n log n) | O(n log n) | O(1) | ❌ | Selection |
| **Counting Sort** | O(n+k) | O(n+k) | O(n+k) | O(k) | ✅ | Non-comparison |

> 💡 **Stable Sort:** সমান মানের elements এর আসল ক্রম বজায় রাখে।

---

## ১. বাবল সর্ট (Bubble Sort)

পাশাপাশি দুটি উপাদানের তুলনা করে এবং ভুল অর্ডারে থাকলে অদলবদল (swap) করে।

- **Time:** O(n²), **Space:** O(1)
- **Best for:** শেখার জন্য, প্রায় সর্টেড array

```cpp
// #include <vector>
// #include <algorithm>

std::vector<int> bubble_sort(std::vector<int> arr) {
    int n = arr.size();
    for (int i = 0; i < n; i++) {
        bool swapped = false;
        for (int j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                std::swap(arr[j], arr[j + 1]);
                swapped = true;
            }
        }
        if (!swapped) break;
    }
    return arr;
}

std::vector<int> nums = {64, 34, 25, 12, 22, 11, 90};
// Sorted: bubble_sort(nums)
```

<details>
<summary>🐍 Python</summary>

```python
# বাবল সর্ট - পাশাপাশি দুটি উপাদান তুলনা করে বড়টাকে ডানে সরায়
# প্রতিটি পাসে সবচেয়ে বড় উপাদান শেষে চলে যায় (বুদবুদের মতো ভেসে ওঠে)
def bubble_sort(arr):
    n = len(arr)
    arr = arr.copy()  # মূল অ্যারে পরিবর্তন না করার জন্য কপি
    for i in range(n):
        swapped = False  # অপ্টিমাইজেশন: কোনো swap না হলে ইতিমধ্যে সর্টেড
        for j in range(n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j + 1] = arr[j + 1], arr[j]  # অদলবদল
                swapped = True
        if not swapped:
            break  # আর কোনো swap প্রয়োজন নেই
    return arr

nums = [64, 34, 25, 12, 22, 11, 90]
# সর্টেড: bubble_sort(nums)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// বাবল সর্ট - পাশাপাশি উপাদান তুলনা করে সোয়াপ করে
// প্রতি পাসে সবচেয়ে বড় উপাদান শেষে যায়
fn bubble_sort(arr: &[i32]) -> Vec<i32> {
    let mut arr = arr.to_vec(); // মূল অ্যারে অপরিবর্তিত রাখতে কপি
    let n = arr.len();
    for i in 0..n {
        let mut swapped = false; // অপ্টিমাইজেশন ফ্ল্যাগ
        for j in 0..n - i - 1 {
            if arr[j] > arr[j + 1] {
                arr.swap(j, j + 1); // দুটি উপাদান অদলবদল
                swapped = true;
            }
        }
        if !swapped {
            break; // ইতিমধ্যে সর্টেড হলে থামো
        }
    }
    arr
}

fn main() {
    let nums = vec![64, 34, 25, 12, 22, 11, 90];
    let sorted = bubble_sort(&nums);
    // সর্টেড রেজাল্ট: sorted
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// বাবল সর্ট - পাশাপাশি উপাদান তুলনা ও সোয়াপ
// প্রতি পাসে সবচেয়ে বড় উপাদান ডান দিকে সরে যায়
func bubbleSort(arr []int) []int {
    // মূল স্লাইস পরিবর্তন না করতে কপি তৈরি
    result := make([]int, len(arr))
    copy(result, arr)
    n := len(result)
    
    for i := 0; i < n; i++ {
        swapped := false // অপ্টিমাইজেশন: swap না হলে সর্টেড
        for j := 0; j < n-i-1; j++ {
            if result[j] > result[j+1] {
                result[j], result[j+1] = result[j+1], result[j] // অদলবদল
                swapped = true
            }
        }
        if !swapped {
            break // আর সর্ট করার দরকার নেই
        }
    }
    return result
}

// ব্যবহার:
// nums := []int{64, 34, 25, 12, 22, 11, 90}
// sorted := bubbleSort(nums)
```

</details>

---

## ২. সিলেকশন সর্ট (Selection Sort)

প্রতি iteration এ সবচেয়ে ছোট element খুঁজে সামনে বসায়।

```cpp
std::vector<int> selection_sort(std::vector<int> arr) {
    int n = arr.size();
    for (int i = 0; i < n; i++) {
        int min_idx = i;
        for (int j = i + 1; j < n; j++) {
            if (arr[j] < arr[min_idx]) {
                min_idx = j;
            }
        }
        std::swap(arr[i], arr[min_idx]);
    }
    return arr;
}
```

<details>
<summary>🐍 Python</summary>

```python
# সিলেকশন সর্ট - প্রতি ধাপে সবচেয়ে ছোট উপাদান খুঁজে সামনে আনে
# অ্যারেকে দুই ভাগে ভাবুন: সর্টেড (বামে) এবং আনসর্টেড (ডানে)
def selection_sort(arr):
    arr = arr.copy()  # মূল অ্যারে অপরিবর্তিত রাখতে
    n = len(arr)
    for i in range(n):
        min_idx = i  # ধরে নিচ্ছি বর্তমান পজিশনই মিনিমাম
        for j in range(i + 1, n):
            if arr[j] < arr[min_idx]:
                min_idx = j  # নতুন মিনিমাম পেলাম
        arr[i], arr[min_idx] = arr[min_idx], arr[i]  # মিনিমামকে সামনে আনো
    return arr

# ব্যবহার:
# nums = [64, 25, 12, 22, 11]
# sorted_nums = selection_sort(nums)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// সিলেকশন সর্ট - প্রতি ইটারেশনে মিনিমাম খুঁজে সামনে বসায়
// O(n²) সময় লাগে, তবে swap সংখ্যা কম (সর্বোচ্চ n-1)
fn selection_sort(arr: &[i32]) -> Vec<i32> {
    let mut arr = arr.to_vec(); // কপি তৈরি
    let n = arr.len();
    for i in 0..n {
        let mut min_idx = i; // বর্তমান ইনডেক্স মিনিমাম ধরি
        for j in (i + 1)..n {
            if arr[j] < arr[min_idx] {
                min_idx = j; // ছোট উপাদান পেলে ইনডেক্স আপডেট
            }
        }
        arr.swap(i, min_idx); // মিনিমামকে সঠিক জায়গায় বসাও
    }
    arr
}

fn main() {
    let nums = vec![64, 25, 12, 22, 11];
    let sorted = selection_sort(&nums);
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// সিলেকশন সর্ট - আনসর্টেড অংশ থেকে মিনিমাম বের করে সামনে রাখে
// সুবিধা: swap কম হয়, অসুবিধা: সময় O(n²)
func selectionSort(arr []int) []int {
    result := make([]int, len(arr))
    copy(result, arr) // মূল স্লাইস অপরিবর্তিত রাখি
    n := len(result)
    
    for i := 0; i < n; i++ {
        minIdx := i // ধরে নিই i-তম পজিশনই মিনিমাম
        for j := i + 1; j < n; j++ {
            if result[j] < result[minIdx] {
                minIdx = j // নতুন মিনিমাম পেলাম
            }
        }
        result[i], result[minIdx] = result[minIdx], result[i] // swap
    }
    return result
}

// ব্যবহার:
// nums := []int{64, 25, 12, 22, 11}
// sorted := selectionSort(nums)
```

</details>

---

## ৩. ইনসার্শন সর্ট (Insertion Sort)

প্রতিটি element কে তার সঠিক জায়গায় insert করা।

```cpp
std::vector<int> insertion_sort(std::vector<int> arr) {
    for (int i = 1; i < arr.size(); i++) {
        int key = arr[i];
        int j = i - 1;
        while (j >= 0 && arr[j] > key) {
            arr[j + 1] = arr[j];
            j--;
        }
        arr[j + 1] = key;
    }
    return arr;
}
```

<details>
<summary>🐍 Python</summary>

```python
# ইনসার্শন সর্ট - তাসের মতো, প্রতিটি কার্ড সঠিক জায়গায় ঢোকাও
# বাম দিক সর্টেড থাকে, নতুন উপাদান সঠিক জায়গায় insert হয়
def insertion_sort(arr):
    arr = arr.copy()  # মূল অ্যারে পরিবর্তন না করতে
    for i in range(1, len(arr)):
        key = arr[i]  # যে উপাদানটি insert করতে হবে
        j = i - 1
        # key এর চেয়ে বড় উপাদানগুলো ডানে সরাও
        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1
        arr[j + 1] = key  # সঠিক জায়গায় বসাও
    return arr

# ব্যবহার:
# nums = [12, 11, 13, 5, 6]
# sorted_nums = insertion_sort(nums)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// ইনসার্শন সর্ট - তাসের ডেকের মতো কাজ করে
// প্রতিটি উপাদানকে সর্টেড অংশে সঠিক জায়গায় ঢোকায়
fn insertion_sort(arr: &[i32]) -> Vec<i32> {
    let mut arr = arr.to_vec();
    for i in 1..arr.len() {
        let key = arr[i]; // বর্তমান উপাদান
        let mut j = i as i32 - 1;
        // key এর চেয়ে বড় উপাদান ডানে সরাও
        while j >= 0 && arr[j as usize] > key {
            arr[(j + 1) as usize] = arr[j as usize];
            j -= 1;
        }
        arr[(j + 1) as usize] = key; // সঠিক স্থানে বসাও
    }
    arr
}

fn main() {
    let nums = vec![12, 11, 13, 5, 6];
    let sorted = insertion_sort(&nums);
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// ইনসার্শন সর্ট - হাতে তাস সাজানোর মতো কৌশল
// ছোট বা প্রায় সর্টেড অ্যারের জন্য খুবই কার্যকর
func insertionSort(arr []int) []int {
    result := make([]int, len(arr))
    copy(result, arr)
    
    for i := 1; i < len(result); i++ {
        key := result[i] // যে উপাদান insert করব
        j := i - 1
        // key এর চেয়ে বড় উপাদান এক ঘর ডানে সরাও
        for j >= 0 && result[j] > key {
            result[j+1] = result[j]
            j--
        }
        result[j+1] = key // সঠিক জায়গায় বসাও
    }
    return result
}

// ব্যবহার:
// nums := []int{12, 11, 13, 5, 6}
// sorted := insertionSort(nums)
```

</details>

---

## ৪. মার্জ সর্ট (Merge Sort) ⭐

**Divide and Conquer** মেথড। O(n log n) guaranteed।

```cpp
// #include <vector>

std::vector<int> merge(const std::vector<int>& left, const std::vector<int>& right) {
    std::vector<int> result;
    int i = 0, j = 0;
    
    while (i < left.size() && j < right.size()) {
        if (left[i] <= right[j]) {
            result.push_back(left[i]);
            i++;
        } else {
            result.push_back(right[j]);
            j++;
        }
    }
    
    while (i < left.size()) {
        result.push_back(left[i]);
        i++;
    }
    while (j < right.size()) {
        result.push_back(right[j]);
        j++;
    }
    return result;
}

std::vector<int> merge_sort(std::vector<int> arr) {
    if (arr.size() <= 1) return arr;
    
    int mid = arr.size() / 2;
    std::vector<int> left(arr.begin(), arr.begin() + mid);
    std::vector<int> right(arr.begin() + mid, arr.end());
    
    left = merge_sort(left);
    right = merge_sort(right);
    return merge(left, right);
}

std::vector<int> nums = {38, 27, 43, 3, 9, 82, 10};
// Sorted: merge_sort(nums)
```

<details>
<summary>🐍 Python</summary>

```python
# মার্জ সর্ট - Divide and Conquer কৌশল
# অ্যারেকে ভাগ করো, আলাদা সর্ট করো, তারপর মিলাও

def merge(left, right):
    """দুটি সর্টেড অ্যারে মিলিয়ে একটি সর্টেড অ্যারে তৈরি করে"""
    result = []
    i = j = 0
    
    # দুই অ্যারে থেকে ছোটটা নাও
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    
    # বাকি উপাদান যোগ করো
    result.extend(left[i:])
    result.extend(right[j:])
    return result

def merge_sort(arr):
    """মার্জ সর্ট - O(n log n) গ্যারান্টিড পারফরম্যান্স"""
    if len(arr) <= 1:
        return arr  # বেস কেস: ১ বা ০ উপাদান ইতিমধ্যে সর্টেড
    
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])   # বাম অর্ধেক সর্ট
    right = merge_sort(arr[mid:])  # ডান অর্ধেক সর্ট
    return merge(left, right)      # দুই ভাগ মিলাও

nums = [38, 27, 43, 3, 9, 82, 10]
# সর্টেড: merge_sort(nums)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// মার্জ সর্ট - Divide and Conquer অ্যালগরিদম
// O(n log n) সময়, O(n) অতিরিক্ত মেমরি প্রয়োজন

// দুটি সর্টেড ভেক্টর মিলিয়ে একটি সর্টেড ভেক্টর তৈরি
fn merge(left: Vec<i32>, right: Vec<i32>) -> Vec<i32> {
    let mut result = Vec::new();
    let (mut i, mut j) = (0, 0);
    
    // দুই ভেক্টর থেকে ছোট উপাদান নাও
    while i < left.len() && j < right.len() {
        if left[i] <= right[j] {
            result.push(left[i]);
            i += 1;
        } else {
            result.push(right[j]);
            j += 1;
        }
    }
    
    // অবশিষ্ট উপাদান যোগ করো
    result.extend_from_slice(&left[i..]);
    result.extend_from_slice(&right[j..]);
    result
}

fn merge_sort(arr: &[i32]) -> Vec<i32> {
    if arr.len() <= 1 {
        return arr.to_vec(); // বেস কেস
    }
    
    let mid = arr.len() / 2;
    let left = merge_sort(&arr[..mid]);  // বাম অংশ সর্ট
    let right = merge_sort(&arr[mid..]); // ডান অংশ সর্ট
    merge(left, right) // মিলাও
}

fn main() {
    let nums = vec![38, 27, 43, 3, 9, 82, 10];
    let sorted = merge_sort(&nums);
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// মার্জ সর্ট - Divide and Conquer পদ্ধতি
// স্থিতিশীল (stable) সর্ট, বড় ডাটাসেটের জন্য উপযুক্ত

// দুটি সর্টেড স্লাইস মিলিয়ে একটি সর্টেড স্লাইস তৈরি
func merge(left, right []int) []int {
    result := make([]int, 0, len(left)+len(right))
    i, j := 0, 0
    
    // দুই স্লাইস থেকে ছোট উপাদান বাছাই
    for i < len(left) && j < len(right) {
        if left[i] <= right[j] {
            result = append(result, left[i])
            i++
        } else {
            result = append(result, right[j])
            j++
        }
    }
    
    // বাকি উপাদান যোগ করো
    result = append(result, left[i:]...)
    result = append(result, right[j:]...)
    return result
}

func mergeSort(arr []int) []int {
    if len(arr) <= 1 {
        return arr // বেস কেস: ইতিমধ্যে সর্টেড
    }
    
    mid := len(arr) / 2
    left := mergeSort(arr[:mid])  // বাম অর্ধেক সর্ট
    right := mergeSort(arr[mid:]) // ডান অর্ধেক সর্ট
    return merge(left, right)     // দুই ভাগ মিলাও
}

// ব্যবহার:
// nums := []int{38, 27, 43, 3, 9, 82, 10}
// sorted := mergeSort(nums)
```

</details>

---

## ৫. কুইক সর্ট (Quick Sort) ⭐

Pivot বেছে partition করা।

```cpp
std::vector<int> quick_sort(std::vector<int> arr) {
    if (arr.size() <= 1) return arr;
    
    int pivot = arr[arr.size() / 2];
    std::vector<int> left, middle, right;
    
    for (int x : arr) {
        if (x < pivot) left.push_back(x);
        else if (x == pivot) middle.push_back(x);
        else right.push_back(x);
    }
    
    std::vector<int> sorted_left = quick_sort(left);
    std::vector<int> sorted_right = quick_sort(right);
    
    sorted_left.insert(sorted_left.end(), middle.begin(), middle.end());
    sorted_left.insert(sorted_left.end(), sorted_right.begin(), sorted_right.end());
    return sorted_left;
}
```

<details>
<summary>🐍 Python</summary>

```python
# কুইক সর্ট - Divide and Conquer, pivot ভিত্তিক পার্টিশন
# গড়ে O(n log n), তবে worst case O(n²) হতে পারে
def quick_sort(arr):
    if len(arr) <= 1:
        return arr  # বেস কেস: খালি বা একটি উপাদান
    
    pivot = arr[len(arr) // 2]  # মাঝের উপাদান pivot হিসেবে
    
    # তিন ভাগে ভাগ করো: ছোট, সমান, বড়
    left = [x for x in arr if x < pivot]    # pivot এর চেয়ে ছোট
    middle = [x for x in arr if x == pivot] # pivot এর সমান
    right = [x for x in arr if x > pivot]   # pivot এর চেয়ে বড়
    
    # রিকার্সিভলি সর্ট করে জোড়া লাগাও
    return quick_sort(left) + middle + quick_sort(right)

# ব্যবহার:
# nums = [3, 6, 8, 10, 1, 2, 1]
# sorted_nums = quick_sort(nums)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// কুইক সর্ট - pivot নির্বাচন করে partition করে
// গড়ে দ্রুততম সর্টিং অ্যালগরিদমগুলোর একটি
fn quick_sort(arr: &[i32]) -> Vec<i32> {
    if arr.len() <= 1 {
        return arr.to_vec(); // বেস কেস
    }
    
    let pivot = arr[arr.len() / 2]; // মাঝের উপাদান pivot
    
    // তিন ভাগে বিভক্ত: ছোট, সমান, বড়
    let left: Vec<i32> = arr.iter().filter(|&&x| x < pivot).copied().collect();
    let middle: Vec<i32> = arr.iter().filter(|&&x| x == pivot).copied().collect();
    let right: Vec<i32> = arr.iter().filter(|&&x| x > pivot).copied().collect();
    
    // রিকার্সিভ কল ও মিলন
    let mut result = quick_sort(&left);
    result.extend(middle);
    result.extend(quick_sort(&right));
    result
}

fn main() {
    let nums = vec![3, 6, 8, 10, 1, 2, 1];
    let sorted = quick_sort(&nums);
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// কুইক সর্ট - pivot বেছে দুই ভাগে ভাগ করে সর্ট
// বাস্তবে সবচেয়ে বেশি ব্যবহৃত সর্টিং অ্যালগরিদম
func quickSort(arr []int) []int {
    if len(arr) <= 1 {
        return arr // বেস কেস
    }
    
    pivot := arr[len(arr)/2] // মাঝের উপাদান pivot
    
    // তিন ভাগে ভাগ করো
    var left, middle, right []int
    for _, x := range arr {
        if x < pivot {
            left = append(left, x)    // pivot এর চেয়ে ছোট
        } else if x == pivot {
            middle = append(middle, x) // pivot এর সমান
        } else {
            right = append(right, x)   // pivot এর চেয়ে বড়
        }
    }
    
    // রিকার্সিভলি সর্ট করে জোড়া লাগাও
    result := quickSort(left)
    result = append(result, middle...)
    result = append(result, quickSort(right)...)
    return result
}

// ব্যবহার:
// nums := []int{3, 6, 8, 10, 1, 2, 1}
// sorted := quickSort(nums)
```

</details>

---

## ৬. হিপ সর্ট (Heap Sort)

```cpp
void heapify(std::vector<int>& arr, int n, int i) {
    int largest = i;
    int left = 2 * i + 1;
    int right = 2 * i + 2;
    
    if (left < n && arr[left] > arr[largest]) {
        largest = left;
    }
    if (right < n && arr[right] > arr[largest]) {
        largest = right;
    }
    
    if (largest != i) {
        std::swap(arr[i], arr[largest]);
        heapify(arr, n, largest);
    }
}

std::vector<int> heap_sort(std::vector<int> arr) {
    int n = arr.size();
    
    for (int i = n / 2 - 1; i >= 0; i--) {
        heapify(arr, n, i);
    }
    
    for (int i = n - 1; i > 0; i--) {
        std::swap(arr[0], arr[i]);
        heapify(arr, i, 0);
    }
    return arr;
}
```

<details>
<summary>🐍 Python</summary>

```python
# হিপ সর্ট - Binary Heap ডাটা স্ট্রাকচার ব্যবহার করে
# O(n log n) সময়, O(1) অতিরিক্ত স্থান (in-place)

def heapify(arr, n, i):
    """Max Heap প্রপার্টি বজায় রাখে
    প্যারেন্ট সবসময় চাইল্ডের চেয়ে বড় হবে
    """
    largest = i        # রুট সবচেয়ে বড় ধরি
    left = 2 * i + 1   # বাম চাইল্ড
    right = 2 * i + 2  # ডান চাইল্ড
    
    # বাম চাইল্ড বড় হলে
    if left < n and arr[left] > arr[largest]:
        largest = left
    
    # ডান চাইল্ড বড় হলে
    if right < n and arr[right] > arr[largest]:
        largest = right
    
    # রুট সবচেয়ে বড় না হলে swap করে heapify
    if largest != i:
        arr[i], arr[largest] = arr[largest], arr[i]
        heapify(arr, n, largest)

def heap_sort(arr):
    """হিপ সর্ট মেইন ফাংশন"""
    arr = arr.copy()
    n = len(arr)
    
    # Max Heap তৈরি করো (Build Heap)
    for i in range(n // 2 - 1, -1, -1):
        heapify(arr, n, i)
    
    # একে একে উপাদান বের করো
    for i in range(n - 1, 0, -1):
        arr[0], arr[i] = arr[i], arr[0]  # সবচেয়ে বড় শেষে
        heapify(arr, i, 0)  # বাকি অংশ heapify
    
    return arr

# ব্যবহার:
# nums = [12, 11, 13, 5, 6, 7]
# sorted_nums = heap_sort(nums)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// হিপ সর্ট - Max Heap ব্যবহার করে সর্ট
// In-place সর্ট, O(1) অতিরিক্ত মেমরি

// Max Heap প্রপার্টি বজায় রাখার ফাংশন
fn heapify(arr: &mut Vec<i32>, n: usize, i: usize) {
    let mut largest = i;    // রুট সবচেয়ে বড় ধরি
    let left = 2 * i + 1;   // বাম চাইল্ড ইনডেক্স
    let right = 2 * i + 2;  // ডান চাইল্ড ইনডেক্স
    
    // বাম চাইল্ড বড় কিনা চেক
    if left < n && arr[left] > arr[largest] {
        largest = left;
    }
    
    // ডান চাইল্ড বড় কিনা চেক
    if right < n && arr[right] > arr[largest] {
        largest = right;
    }
    
    // সবচেয়ে বড় রুট না হলে swap ও রিকার্সিভ heapify
    if largest != i {
        arr.swap(i, largest);
        heapify(arr, n, largest);
    }
}

fn heap_sort(arr: &[i32]) -> Vec<i32> {
    let mut arr = arr.to_vec();
    let n = arr.len();
    
    // Max Heap তৈরি (Build Heap)
    for i in (0..n / 2).rev() {
        heapify(&mut arr, n, i);
    }
    
    // একে একে সবচেয়ে বড় উপাদান শেষে নিয়ে যাও
    for i in (1..n).rev() {
        arr.swap(0, i);      // সবচেয়ে বড় শেষে
        heapify(&mut arr, i, 0); // বাকি অংশ heapify
    }
    arr
}

fn main() {
    let nums = vec![12, 11, 13, 5, 6, 7];
    let sorted = heap_sort(&nums);
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// হিপ সর্ট - Binary Max Heap ভিত্তিক সর্টিং
// মেমরি দক্ষ: O(1) অতিরিক্ত স্থান

// Max Heap প্রপার্টি বজায় রাখে
func heapify(arr []int, n, i int) {
    largest := i       // রুট সবচেয়ে বড় ধরি
    left := 2*i + 1    // বাম চাইল্ড
    right := 2*i + 2   // ডান চাইল্ড
    
    // বাম চাইল্ড বড় কিনা
    if left < n && arr[left] > arr[largest] {
        largest = left
    }
    
    // ডান চাইল্ড বড় কিনা
    if right < n && arr[right] > arr[largest] {
        largest = right
    }
    
    // রুট সবচেয়ে বড় না হলে swap ও heapify
    if largest != i {
        arr[i], arr[largest] = arr[largest], arr[i]
        heapify(arr, n, largest)
    }
}

func heapSort(arr []int) []int {
    result := make([]int, len(arr))
    copy(result, arr)
    n := len(result)
    
    // Max Heap তৈরি করো
    for i := n/2 - 1; i >= 0; i-- {
        heapify(result, n, i)
    }
    
    // একে একে বড় উপাদান শেষে নাও
    for i := n - 1; i > 0; i-- {
        result[0], result[i] = result[i], result[0] // সবচেয়ে বড় শেষে
        heapify(result, i, 0) // বাকি অংশ heapify
    }
    return result
}

// ব্যবহার:
// nums := []int{12, 11, 13, 5, 6, 7}
// sorted := heapSort(nums)
```

</details>

---

## 🎯 কোন সর্টিং কখন?

| Situation | Best Algorithm |
|-----------|----------------|
| ছোট array | Insertion Sort |
| Guaranteed O(n log n) | Merge Sort |
| Average fast | Quick Sort |
| Memory limited | Heap Sort |

---

## 📝 প্র্যাকটিস প্রবলেম

| # | প্রবলেম | ডিফিকাল্টি |
|---|---------|-----------|
| 1 | [Sort an Array](https://leetcode.com/problems/sort-an-array/) | Medium |
| 2 | [Sort Colors](https://leetcode.com/problems/sort-colors/) | Medium |
| 3 | [Kth Largest Element](https://leetcode.com/problems/kth-largest-element-in-an-array/) | Medium |
