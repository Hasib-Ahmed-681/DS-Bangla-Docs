# ➗ Divide and Conquer

## 🤔 এটা কি?
সমস্যাকে ছোট ছোট subproblem এ ভাগ করা, solve করা, তারপর combine করা।

## 🎯 Three Steps
1. **Divide:** Problem কে smaller subproblems এ ভাগ করা
2. **Conquer:** Subproblems recursively solve করা
3. **Combine:** Solutions merge করা

---

## 💻 Classic Examples

### ১. Merge Sort
```cpp
// #include <vector>

std::vector<int> merge(const std::vector<int>& left, const std::vector<int>& right) {
    std::vector<int> result;
    int i = 0, j = 0;
    
    while (i < left.size() && j < right.size()) {
        if (left[i] <= right[j]) {
            result.push_back(left[i++]);
        } else {
            result.push_back(right[j++]);
        }
    }
    
    while (i < left.size()) result.push_back(left[i++]);
    while (j < right.size()) result.push_back(right[j++]);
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
```

<details>
<summary>🐍 Python</summary>

```python
# মার্জ সর্ট - ডিভাইড অ্যান্ড কনকার এর ক্লাসিক উদাহরণ
# অ্যারেকে ভাগ করে সর্ট করে আবার মার্জ করা হয়
def merge(left, right):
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

def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    
    return merge(left, right)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// মার্জ সর্ট - ডিভাইড অ্যান্ড কনকার এর ক্লাসিক উদাহরণ
// অ্যারেকে ভাগ করে সর্ট করে আবার মার্জ করা হয়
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

fn merge_sort(arr: &[i32]) -> Vec<i32> {
    if arr.len() <= 1 {
        return arr.to_vec();
    }
    
    let mid = arr.len() / 2;
    let left = merge_sort(&arr[..mid]);
    let right = merge_sort(&arr[mid..]);
    
    merge(&left, &right)
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// মার্জ সর্ট - ডিভাইড অ্যান্ড কনকার এর ক্লাসিক উদাহরণ
// অ্যারেকে ভাগ করে সর্ট করে আবার মার্জ করা হয়
func merge(left, right []int) []int {
    result := make([]int, 0, len(left)+len(right))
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

func mergeSort(arr []int) []int {
    if len(arr) <= 1 {
        return arr
    }
    
    mid := len(arr) / 2
    left := mergeSort(arr[:mid])
    right := mergeSort(arr[mid:])
    
    return merge(left, right)
}
```

</details>

### ২. Quick Sort
```cpp
int partition(std::vector<int>& arr, int low, int high) {
    int pivot = arr[high];
    int i = low - 1;
    
    for (int j = low; j < high; j++) {
        if (arr[j] <= pivot) {
            i++;
            std::swap(arr[i], arr[j]);
        }
    }
    
    std::swap(arr[i + 1], arr[high]);
    return i + 1;
}

void quick_sort(std::vector<int>& arr, int low, int high) {
    if (low < high) {
        int pivot_idx = partition(arr, low, high);
        quick_sort(arr, low, pivot_idx - 1);
        quick_sort(arr, pivot_idx + 1, high);
    }
}
```

<details>
<summary>🐍 Python</summary>

```python
# কুইক সর্ট - পিভট ব্যবহার করে পার্টিশন করা হয়
# ছোট এলিমেন্টগুলো বামে, বড়গুলো ডানে রাখা হয়
def partition(arr, low, high):
    pivot = arr[high]
    i = low - 1
    
    for j in range(low, high):
        if arr[j] <= pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]
    
    arr[i + 1], arr[high] = arr[high], arr[i + 1]
    return i + 1

def quick_sort(arr, low, high):
    if low < high:
        pivot_idx = partition(arr, low, high)
        quick_sort(arr, low, pivot_idx - 1)
        quick_sort(arr, pivot_idx + 1, high)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// কুইক সর্ট - পিভট ব্যবহার করে পার্টিশন করা হয়
// ছোট এলিমেন্টগুলো বামে, বড়গুলো ডানে রাখা হয়
fn partition(arr: &mut [i32], low: usize, high: usize) -> usize {
    let pivot = arr[high];
    let mut i = low as i32 - 1;
    
    for j in low..high {
        if arr[j] <= pivot {
            i += 1;
            arr.swap(i as usize, j);
        }
    }
    
    arr.swap((i + 1) as usize, high);
    (i + 1) as usize
}

fn quick_sort(arr: &mut [i32], low: i32, high: i32) {
    if low < high {
        let pivot_idx = partition(arr, low as usize, high as usize);
        quick_sort(arr, low, pivot_idx as i32 - 1);
        quick_sort(arr, pivot_idx as i32 + 1, high);
    }
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// কুইক সর্ট - পিভট ব্যবহার করে পার্টিশন করা হয়
// ছোট এলিমেন্টগুলো বামে, বড়গুলো ডানে রাখা হয়
func partition(arr []int, low, high int) int {
    pivot := arr[high]
    i := low - 1
    
    for j := low; j < high; j++ {
        if arr[j] <= pivot {
            i++
            arr[i], arr[j] = arr[j], arr[i]
        }
    }
    
    arr[i+1], arr[high] = arr[high], arr[i+1]
    return i + 1
}

func quickSort(arr []int, low, high int) {
    if low < high {
        pivotIdx := partition(arr, low, high)
        quickSort(arr, low, pivotIdx-1)
        quickSort(arr, pivotIdx+1, high)
    }
}
```

</details>

### ৩. Binary Search
```cpp
int binary_search(const std::vector<int>& arr, int target, int left, int right) {
    if (left > right) return -1;
    
    int mid = left + (right - left) / 2;
    
    if (arr[mid] == target) {
        return mid;
    } else if (arr[mid] < target) {
        return binary_search(arr, target, mid + 1, right);
    } else {
        return binary_search(arr, target, left, mid - 1);
    }
}
```

<details>
<summary>🐍 Python</summary>

```python
# বাইনারি সার্চ - সর্টেড অ্যারেতে O(log n) এ খোঁজা
# প্রতিবার সার্চ স্পেস অর্ধেক করা হয়
def binary_search(arr, target, left, right):
    if left > right:
        return -1
    
    mid = left + (right - left) // 2
    
    if arr[mid] == target:
        return mid
    elif arr[mid] < target:
        return binary_search(arr, target, mid + 1, right)
    else:
        return binary_search(arr, target, left, mid - 1)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// বাইনারি সার্চ - সর্টেড অ্যারেতে O(log n) এ খোঁজা
// প্রতিবার সার্চ স্পেস অর্ধেক করা হয়
fn binary_search(arr: &[i32], target: i32, left: i32, right: i32) -> i32 {
    if left > right {
        return -1;
    }
    
    let mid = left + (right - left) / 2;
    
    if arr[mid as usize] == target {
        mid
    } else if arr[mid as usize] < target {
        binary_search(arr, target, mid + 1, right)
    } else {
        binary_search(arr, target, left, mid - 1)
    }
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// বাইনারি সার্চ - সর্টেড অ্যারেতে O(log n) এ খোঁজা
// প্রতিবার সার্চ স্পেস অর্ধেক করা হয়
func binarySearch(arr []int, target, left, right int) int {
    if left > right {
        return -1
    }
    
    mid := left + (right-left)/2
    
    if arr[mid] == target {
        return mid
    } else if arr[mid] < target {
        return binarySearch(arr, target, mid+1, right)
    } else {
        return binarySearch(arr, target, left, mid-1)
    }
}
```

</details>

### ৪. Maximum Subarray (Divide & Conquer)
```cpp
// #include <vector>
// #include <algorithm>
// #include <climits>

int max_crossing(const std::vector<int>& nums, int left, int mid, int right) {
    int left_sum = INT_MIN;
    int total = 0;
    for (int i = mid; i >= left; i--) {
        total += nums[i];
        left_sum = std::max(left_sum, total);
    }
    
    int right_sum = INT_MIN;
    total = 0;
    for (int i = mid + 1; i <= right; i++) {
        total += nums[i];
        right_sum = std::max(right_sum, total);
    }
    
    return left_sum + right_sum;
}

int max_subarray(const std::vector<int>& nums, int left, int right) {
    // O(n log n) solution
    if (left == right) return nums[left];
    
    int mid = left + (right - left) / 2;
    
    // Max in left half
    int left_max = max_subarray(nums, left, mid);
    
    // Max in right half
    int right_max = max_subarray(nums, mid + 1, right);
    
    // Max crossing mid
    int cross_max = max_crossing(nums, left, mid, right);
    
    return std::max({left_max, right_max, cross_max});
}
```

<details>
<summary>🐍 Python</summary>

```python
# সর্বোচ্চ সাবঅ্যারে - ডিভাইড অ্যান্ড কনকার পদ্ধতি
# বাম, ডান এবং মাঝামাঝি ক্রসিং সাবঅ্যারে চেক করা হয়
def max_crossing(nums, left, mid, right):
    # বাম দিক থেকে সর্বোচ্চ যোগফল বের করা
    left_sum = float('-inf')
    total = 0
    for i in range(mid, left - 1, -1):
        total += nums[i]
        left_sum = max(left_sum, total)
    
    # ডান দিক থেকে সর্বোচ্চ যোগফল বের করা
    right_sum = float('-inf')
    total = 0
    for i in range(mid + 1, right + 1):
        total += nums[i]
        right_sum = max(right_sum, total)
    
    return left_sum + right_sum

def max_subarray(nums, left, right):
    # O(n log n) সলিউশন - অ্যারেকে ভাগ করে সর্বোচ্চ সাবঅ্যারে খোঁজা
    if left == right:
        return nums[left]
    
    mid = left + (right - left) // 2
    
    # বাম অর্ধে সর্বোচ্চ
    left_max = max_subarray(nums, left, mid)
    
    # ডান অর্ধে সর্বোচ্চ
    right_max = max_subarray(nums, mid + 1, right)
    
    # মাঝামাঝি ক্রসিং সর্বোচ্চ
    cross_max = max_crossing(nums, left, mid, right)
    
    return max(left_max, right_max, cross_max)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// সর্বোচ্চ সাবঅ্যারে - ডিভাইড অ্যান্ড কনকার পদ্ধতি
// বাম, ডান এবং মাঝামাঝি ক্রসিং সাবঅ্যারে চেক করা হয়
fn max_crossing(nums: &[i32], left: usize, mid: usize, right: usize) -> i32 {
    // বাম দিক থেকে সর্বোচ্চ যোগফল বের করা
    let mut left_sum = i32::MIN;
    let mut total = 0;
    for i in (left..=mid).rev() {
        total += nums[i];
        left_sum = left_sum.max(total);
    }
    
    // ডান দিক থেকে সর্বোচ্চ যোগফল বের করা
    let mut right_sum = i32::MIN;
    total = 0;
    for i in (mid + 1)..=right {
        total += nums[i];
        right_sum = right_sum.max(total);
    }
    
    left_sum + right_sum
}

fn max_subarray(nums: &[i32], left: usize, right: usize) -> i32 {
    // O(n log n) সলিউশন - অ্যারেকে ভাগ করে সর্বোচ্চ সাবঅ্যারে খোঁজা
    if left == right {
        return nums[left];
    }
    
    let mid = left + (right - left) / 2;
    
    // বাম অর্ধে সর্বোচ্চ
    let left_max = max_subarray(nums, left, mid);
    
    // ডান অর্ধে সর্বোচ্চ
    let right_max = max_subarray(nums, mid + 1, right);
    
    // মাঝামাঝি ক্রসিং সর্বোচ্চ
    let cross_max = max_crossing(nums, left, mid, right);
    
    left_max.max(right_max).max(cross_max)
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// সর্বোচ্চ সাবঅ্যারে - ডিভাইড অ্যান্ড কনকার পদ্ধতি
// বাম, ডান এবং মাঝামাঝি ক্রসিং সাবঅ্যারে চেক করা হয়
import "math"

func maxCrossing(nums []int, left, mid, right int) int {
    // বাম দিক থেকে সর্বোচ্চ যোগফল বের করা
    leftSum := math.MinInt32
    total := 0
    for i := mid; i >= left; i-- {
        total += nums[i]
        if total > leftSum {
            leftSum = total
        }
    }
    
    // ডান দিক থেকে সর্বোচ্চ যোগফল বের করা
    rightSum := math.MinInt32
    total = 0
    for i := mid + 1; i <= right; i++ {
        total += nums[i]
        if total > rightSum {
            rightSum = total
        }
    }
    
    return leftSum + rightSum
}

func maxSubarray(nums []int, left, right int) int {
    // O(n log n) সলিউশন - অ্যারেকে ভাগ করে সর্বোচ্চ সাবঅ্যারে খোঁজা
    if left == right {
        return nums[left]
    }
    
    mid := left + (right-left)/2
    
    // বাম অর্ধে সর্বোচ্চ
    leftMax := maxSubarray(nums, left, mid)
    
    // ডান অর্ধে সর্বোচ্চ
    rightMax := maxSubarray(nums, mid+1, right)
    
    // মাঝামাঝি ক্রসিং সর্বোচ্চ
    crossMax := maxCrossing(nums, left, mid, right)
    
    return max(leftMax, max(rightMax, crossMax))
}
```

</details>

### ৫. Count Inversions
```cpp
int merge_count(std::vector<int>& arr, int left, int mid, int right) {
    std::vector<int> left_arr(arr.begin() + left, arr.begin() + mid + 1);
    std::vector<int> right_arr(arr.begin() + mid + 1, arr.begin() + right + 1);
    
    int i = 0, j = 0, k = left;
    int inversions = 0;
    
    while (i < left_arr.size() && j < right_arr.size()) {
        if (left_arr[i] <= right_arr[j]) {
            arr[k++] = left_arr[i++];
        } else {
            arr[k++] = right_arr[j++];
            inversions += left_arr.size() - i;
        }
    }
    
    while (i < left_arr.size()) arr[k++] = left_arr[i++];
    while (j < right_arr.size()) arr[k++] = right_arr[j++];
    
    return inversions;
}

int sort_count(std::vector<int>& arr, int left, int right) {
    int count = 0;
    if (left < right) {
        int mid = left + (right - left) / 2;
        count += sort_count(arr, left, mid);
        count += sort_count(arr, mid + 1, right);
        count += merge_count(arr, left, mid, right);
    }
    return count;
}

int count_inversions(std::vector<int> arr) {
    // Count pairs (i, j) where i < j but arr[i] > arr[j]
    return sort_count(arr, 0, arr.size() - 1);
}
```

<details>
<summary>🐍 Python</summary>

```python
# ইনভার্সন গণনা - (i, j) জোড়া যেখানে i < j কিন্তু arr[i] > arr[j]
# মার্জ সর্ট মডিফাই করে ইনভার্সন গণনা করা হয়
def merge_count(arr, left, mid, right):
    # বাম ও ডান সাবঅ্যারে তৈরি করা
    left_arr = arr[left:mid + 1]
    right_arr = arr[mid + 1:right + 1]
    
    i = j = 0
    k = left
    inversions = 0
    
    # দুই সাবঅ্যারে মার্জ করা এবং ইনভার্সন গণনা
    while i < len(left_arr) and j < len(right_arr):
        if left_arr[i] <= right_arr[j]:
            arr[k] = left_arr[i]
            i += 1
        else:
            arr[k] = right_arr[j]
            j += 1
            # বাম অ্যারের বাকি সব এলিমেন্ট ইনভার্সন তৈরি করে
            inversions += len(left_arr) - i
        k += 1
    
    # বাকি এলিমেন্ট কপি করা
    while i < len(left_arr):
        arr[k] = left_arr[i]
        i += 1
        k += 1
    
    while j < len(right_arr):
        arr[k] = right_arr[j]
        j += 1
        k += 1
    
    return inversions

def sort_count(arr, left, right):
    count = 0
    if left < right:
        mid = left + (right - left) // 2
        count += sort_count(arr, left, mid)
        count += sort_count(arr, mid + 1, right)
        count += merge_count(arr, left, mid, right)
    return count

def count_inversions(arr):
    # (i, j) জোড়া গণনা যেখানে i < j কিন্তু arr[i] > arr[j]
    return sort_count(arr.copy(), 0, len(arr) - 1)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// ইনভার্সন গণনা - (i, j) জোড়া যেখানে i < j কিন্তু arr[i] > arr[j]
// মার্জ সর্ট মডিফাই করে ইনভার্সন গণনা করা হয়
fn merge_count(arr: &mut [i32], left: usize, mid: usize, right: usize) -> i32 {
    // বাম ও ডান সাবঅ্যারে তৈরি করা
    let left_arr: Vec<i32> = arr[left..=mid].to_vec();
    let right_arr: Vec<i32> = arr[mid + 1..=right].to_vec();
    
    let (mut i, mut j, mut k) = (0, 0, left);
    let mut inversions = 0;
    
    // দুই সাবঅ্যারে মার্জ করা এবং ইনভার্সন গণনা
    while i < left_arr.len() && j < right_arr.len() {
        if left_arr[i] <= right_arr[j] {
            arr[k] = left_arr[i];
            i += 1;
        } else {
            arr[k] = right_arr[j];
            j += 1;
            // বাম অ্যারের বাকি সব এলিমেন্ট ইনভার্সন তৈরি করে
            inversions += (left_arr.len() - i) as i32;
        }
        k += 1;
    }
    
    // বাকি এলিমেন্ট কপি করা
    while i < left_arr.len() {
        arr[k] = left_arr[i];
        i += 1;
        k += 1;
    }
    
    while j < right_arr.len() {
        arr[k] = right_arr[j];
        j += 1;
        k += 1;
    }
    
    inversions
}

fn sort_count(arr: &mut [i32], left: usize, right: usize) -> i32 {
    let mut count = 0;
    if left < right {
        let mid = left + (right - left) / 2;
        count += sort_count(arr, left, mid);
        count += sort_count(arr, mid + 1, right);
        count += merge_count(arr, left, mid, right);
    }
    count
}

fn count_inversions(arr: &[i32]) -> i32 {
    // (i, j) জোড়া গণনা যেখানে i < j কিন্তু arr[i] > arr[j]
    let mut arr_copy = arr.to_vec();
    sort_count(&mut arr_copy, 0, arr.len() - 1)
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// ইনভার্সন গণনা - (i, j) জোড়া যেখানে i < j কিন্তু arr[i] > arr[j]
// মার্জ সর্ট মডিফাই করে ইনভার্সন গণনা করা হয়
func mergeCount(arr []int, left, mid, right int) int {
    // বাম ও ডান সাবঅ্যারে তৈরি করা
    leftArr := make([]int, mid-left+1)
    rightArr := make([]int, right-mid)
    copy(leftArr, arr[left:mid+1])
    copy(rightArr, arr[mid+1:right+1])
    
    i, j, k := 0, 0, left
    inversions := 0
    
    // দুই সাবঅ্যারে মার্জ করা এবং ইনভার্সন গণনা
    for i < len(leftArr) && j < len(rightArr) {
        if leftArr[i] <= rightArr[j] {
            arr[k] = leftArr[i]
            i++
        } else {
            arr[k] = rightArr[j]
            j++
            // বাম অ্যারের বাকি সব এলিমেন্ট ইনভার্সন তৈরি করে
            inversions += len(leftArr) - i
        }
        k++
    }
    
    // বাকি এলিমেন্ট কপি করা
    for i < len(leftArr) {
        arr[k] = leftArr[i]
        i++
        k++
    }
    
    for j < len(rightArr) {
        arr[k] = rightArr[j]
        j++
        k++
    }
    
    return inversions
}

func sortCount(arr []int, left, right int) int {
    count := 0
    if left < right {
        mid := left + (right-left)/2
        count += sortCount(arr, left, mid)
        count += sortCount(arr, mid+1, right)
        count += mergeCount(arr, left, mid, right)
    }
    return count
}

func countInversions(arr []int) int {
    // (i, j) জোড়া গণনা যেখানে i < j কিন্তু arr[i] > arr[j]
    arrCopy := make([]int, len(arr))
    copy(arrCopy, arr)
    return sortCount(arrCopy, 0, len(arr)-1)
}
```

</details>

---

## 📝 প্র্যাকটিস প্রবলেম

| # | প্রবলেম | ডিফিকাল্টি |
|---|---------|-----------|
| 1 | [Sort an Array](https://leetcode.com/problems/sort-an-array/) | Medium |
| 2 | [Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) | Medium |
| 3 | [Search a 2D Matrix II](https://leetcode.com/problems/search-a-2d-matrix-ii/) | Medium |
