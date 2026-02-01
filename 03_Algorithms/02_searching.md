# 🔎 সার্চিং অ্যালগরিদম (Searching Algorithms)

## ১. লিনিয়ার সার্চ (Linear Search)

একদম শুরু থেকে শেষ পর্যন্ত একে একে খুঁজে দেখা।

- **Time:** O(n)
- **Use case:** Unsorted data

```cpp
// #include <vector>

int linear_search(const std::vector<int>& arr, int target) {
    for (int i = 0; i < arr.size(); i++) {
        if (arr[i] == target) {
            return i;
        }
    }
    return -1;
}

std::vector<int> arr = {64, 34, 25, 12, 22};
// linear_search(arr, 25)  // 2
```

<details>
<summary>🐍 Python</summary>

```python
# লিনিয়ার সার্চ - শুরু থেকে শেষ পর্যন্ত একে একে খুঁজি
# টাইম কমপ্লেক্সিটি: O(n), স্পেস: O(1)

def linear_search(arr: list[int], target: int) -> int:
    # অ্যারের প্রতিটি উপাদান চেক করি
    for i in range(len(arr)):
        # যদি টার্গেট পাই, ইনডেক্স রিটার্ন করি
        if arr[i] == target:
            return i
    # না পেলে -1 রিটার্ন করি
    return -1

arr = [64, 34, 25, 12, 22]
# linear_search(arr, 25)  # 2
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// লিনিয়ার সার্চ - প্রতিটি উপাদান একে একে চেক করা হয়
// টাইম: O(n), স্পেস: O(1)

fn linear_search(arr: &[i32], target: i32) -> i32 {
    // অ্যারের প্রতিটি উপাদান ইটারেট করি
    for (i, &item) in arr.iter().enumerate() {
        // টার্গেট পেলে ইনডেক্স রিটার্ন করি
        if item == target {
            return i as i32;
        }
    }
    // না পেলে -1 রিটার্ন করি
    -1
}

fn main() {
    let arr = vec![64, 34, 25, 12, 22];
    // linear_search(&arr, 25)  // 2
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// লিনিয়ার সার্চ - সবচেয়ে সহজ সার্চিং পদ্ধতি
// টাইম কমপ্লেক্সিটি: O(n), স্পেস: O(1)

func linearSearch(arr []int, target int) int {
    // প্রতিটি উপাদান একে একে চেক করি
    for i := 0; i < len(arr); i++ {
        // টার্গেট মিললে ইনডেক্স রিটার্ন করি
        if arr[i] == target {
            return i
        }
    }
    // খুঁজে না পেলে -1 রিটার্ন করি
    return -1
}

// arr := []int{64, 34, 25, 12, 22}
// linearSearch(arr, 25)  // 2
```

</details>

---

## ২. বাইনারি সার্চ (Binary Search) ⭐

শুধুমাত্র **সর্টেড অ্যারেতে** কাজ করে। প্রতিবার search space অর্ধেক করে।

- **Time:** O(log n) - সুপার ফাস্ট!

```cpp
// #include <vector>

int binary_search(const std::vector<int>& arr, int target) {
    // Time: O(log n), Space: O(1)
    int left = 0, right = arr.size() - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (arr[mid] == target) {
            return mid;
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    
    return -1;
}

std::vector<int> arr = {2, 3, 4, 10, 40, 50, 60};
// binary_search(arr, 10)  // 3
```

<details>
<summary>🐍 Python</summary>

```python
# বাইনারি সার্চ - সর্টেড অ্যারেতে অর্ধেক করে করে খুঁজি
# টাইম: O(log n) - অনেক দ্রুত!, স্পেস: O(1)

def binary_search(arr: list[int], target: int) -> int:
    left, right = 0, len(arr) - 1
    
    # যতক্ষণ সার্চ স্পেস আছে ততক্ষণ চালিয়ে যাই
    while left <= right:
        # মাঝের ইনডেক্স বের করি (overflow এড়াতে এই ফর্মুলা)
        mid = left + (right - left) // 2
        
        if arr[mid] == target:
            # টার্গেট পেয়ে গেছি!
            return mid
        elif arr[mid] < target:
            # টার্গেট ডান দিকে আছে
            left = mid + 1
        else:
            # টার্গেট বাম দিকে আছে
            right = mid - 1
    
    # খুঁজে পাইনি
    return -1

arr = [2, 3, 4, 10, 40, 50, 60]
# binary_search(arr, 10)  # 3
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// বাইনারি সার্চ - প্রতিবার সার্চ স্পেস অর্ধেক করি
// টাইম: O(log n), স্পেস: O(1)

fn binary_search(arr: &[i32], target: i32) -> i32 {
    let mut left: i32 = 0;
    let mut right: i32 = arr.len() as i32 - 1;
    
    // সার্চ স্পেস শেষ না হওয়া পর্যন্ত চলবে
    while left <= right {
        // মাঝের ইনডেক্স নিরাপদভাবে বের করি
        let mid = left + (right - left) / 2;
        
        if arr[mid as usize] == target {
            // টার্গেট পাওয়া গেছে
            return mid;
        } else if arr[mid as usize] < target {
            // ডান অংশে খুঁজতে হবে
            left = mid + 1;
        } else {
            // বাম অংশে খুঁজতে হবে
            right = mid - 1;
        }
    }
    
    // টার্গেট নেই
    -1
}

fn main() {
    let arr = vec![2, 3, 4, 10, 40, 50, 60];
    // binary_search(&arr, 10)  // 3
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// বাইনারি সার্চ - সর্টেড অ্যারেতে দ্রুত খোঁজার পদ্ধতি
// টাইম: O(log n), স্পেস: O(1)

func binarySearch(arr []int, target int) int {
    left, right := 0, len(arr)-1
    
    // যতক্ষণ সার্চ রেঞ্জ থাকবে
    for left <= right {
        // মাঝের ইনডেক্স বের করি
        mid := left + (right-left)/2
        
        if arr[mid] == target {
            // টার্গেট পেয়ে গেছি
            return mid
        } else if arr[mid] < target {
            // ডান দিকে খুঁজব
            left = mid + 1
        } else {
            // বাম দিকে খুঁজব
            right = mid - 1
        }
    }
    
    // পাওয়া যায়নি
    return -1
}

// arr := []int{2, 3, 4, 10, 40, 50, 60}
// binarySearch(arr, 10)  // 3
```

</details>

---

## ৩. Lower Bound / Upper Bound

```cpp
int lower_bound(const std::vector<int>& arr, int target) {
    // target এর প্রথম occurrence
    int left = 0, right = arr.size();
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid;
        }
    }
    return left;
}

int upper_bound(const std::vector<int>& arr, int target) {
    // target এর চেয়ে বড় প্রথম element
    int left = 0, right = arr.size();
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (arr[mid] <= target) {
            left = mid + 1;
        } else {
            right = mid;
        }
    }
    return left;
}
```

<details>
<summary>🐍 Python</summary>

```python
# Lower Bound - target এর সমান বা বড় প্রথম উপাদানের ইনডেক্স
# Upper Bound - target এর চেয়ে বড় প্রথম উপাদানের ইনডেক্স

def lower_bound(arr: list[int], target: int) -> int:
    # target এর প্রথম occurrence বা insert position খুঁজি
    left, right = 0, len(arr)
    
    while left < right:
        mid = left + (right - left) // 2
        # arr[mid] যদি target এর ছোট হয়, বামে দরকার নেই
        if arr[mid] < target:
            left = mid + 1
        else:
            # arr[mid] >= target, এটা উত্তর হতে পারে
            right = mid
    
    return left

def upper_bound(arr: list[int], target: int) -> int:
    # target এর চেয়ে বড় প্রথম উপাদান খুঁজি
    left, right = 0, len(arr)
    
    while left < right:
        mid = left + (right - left) // 2
        # arr[mid] যদি target এর সমান বা ছোট হয়
        if arr[mid] <= target:
            left = mid + 1
        else:
            # arr[mid] > target, এটা উত্তর হতে পারে
            right = mid
    
    return left

# উদাহরণ: arr = [1, 2, 2, 2, 3, 4]
# lower_bound(arr, 2)  # 1 (প্রথম 2 এর ইনডেক্স)
# upper_bound(arr, 2)  # 4 (2 এর পরের উপাদানের ইনডেক্স)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// Lower Bound - target এর সমান বা বড় প্রথম উপাদান
// Upper Bound - target এর চেয়ে strictly বড় প্রথম উপাদান

fn lower_bound(arr: &[i32], target: i32) -> usize {
    // target এর প্রথম occurrence খুঁজি
    let mut left = 0;
    let mut right = arr.len();
    
    while left < right {
        let mid = left + (right - left) / 2;
        if arr[mid] < target {
            // বাম দিক বাদ দিই
            left = mid + 1;
        } else {
            // এটা সম্ভাব্য উত্তর
            right = mid;
        }
    }
    
    left
}

fn upper_bound(arr: &[i32], target: i32) -> usize {
    // target এর চেয়ে বড় প্রথম উপাদান খুঁজি
    let mut left = 0;
    let mut right = arr.len();
    
    while left < right {
        let mid = left + (right - left) / 2;
        if arr[mid] <= target {
            // সমান বা ছোট, ডানে যাই
            left = mid + 1;
        } else {
            // বড় পেয়েছি, এটা উত্তর হতে পারে
            right = mid;
        }
    }
    
    left
}

// উদাহরণ: arr = [1, 2, 2, 2, 3, 4]
// lower_bound(&arr, 2)  // 1
// upper_bound(&arr, 2)  // 4
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// Lower Bound - target এর সমান বা বড় প্রথম উপাদানের পজিশন
// Upper Bound - target এর চেয়ে বড় প্রথম উপাদানের পজিশন

func lowerBound(arr []int, target int) int {
    // target এর প্রথম occurrence বা insert position
    left, right := 0, len(arr)
    
    for left < right {
        mid := left + (right-left)/2
        if arr[mid] < target {
            // target বড়, ডানে যাই
            left = mid + 1
        } else {
            // সম্ভাব্য উত্তর পেয়েছি
            right = mid
        }
    }
    
    return left
}

func upperBound(arr []int, target int) int {
    // target এর চেয়ে strictly বড় প্রথম উপাদান
    left, right := 0, len(arr)
    
    for left < right {
        mid := left + (right-left)/2
        if arr[mid] <= target {
            // সমান বা ছোট, আরও ডানে যাই
            left = mid + 1
        } else {
            // বড় পেয়েছি
            right = mid
        }
    }
    
    return left
}

// উদাহরণ: arr := []int{1, 2, 2, 2, 3, 4}
// lowerBound(arr, 2)  // 1
// upperBound(arr, 2)  // 4
```

</details>

---

## ৪. Rotated Sorted Array Search

```cpp
int search_rotated(const std::vector<int>& arr, int target) {
    // [4, 5, 6, 7, 0, 1, 2] তে search
    int left = 0, right = arr.size() - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (arr[mid] == target) {
            return mid;
        }
        
        if (arr[left] <= arr[mid]) {
            if (arr[left] <= target && target < arr[mid]) {
                right = mid - 1;
            } else {
                left = mid + 1;
            }
        } else {
            if (arr[mid] < target && target <= arr[right]) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
    }
    
    return -1;
}
```

<details>
<summary>🐍 Python</summary>

```python
# রোটেটেড সর্টেড অ্যারেতে সার্চ
# যেমন: [4, 5, 6, 7, 0, 1, 2] - সর্টেড অ্যারে ঘুরিয়ে দেওয়া হয়েছে

def search_rotated(arr: list[int], target: int) -> int:
    left, right = 0, len(arr) - 1
    
    while left <= right:
        mid = left + (right - left) // 2
        
        # টার্গেট পেয়ে গেছি
        if arr[mid] == target:
            return mid
        
        # বাম অংশ সর্টেড কিনা চেক করি
        if arr[left] <= arr[mid]:
            # বাম অংশ সর্টেড
            if arr[left] <= target < arr[mid]:
                # টার্গেট বাম অংশে আছে
                right = mid - 1
            else:
                # টার্গেট ডান অংশে আছে
                left = mid + 1
        else:
            # ডান অংশ সর্টেড
            if arr[mid] < target <= arr[right]:
                # টার্গেট ডান অংশে আছে
                left = mid + 1
            else:
                # টার্গেট বাম অংশে আছে
                right = mid - 1
    
    return -1

# উদাহরণ: arr = [4, 5, 6, 7, 0, 1, 2]
# search_rotated(arr, 0)  # 4
# search_rotated(arr, 3)  # -1
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// রোটেটেড সর্টেড অ্যারেতে বাইনারি সার্চ
// অ্যারে কোথাও থেকে ঘোরানো হয়েছে, যেমন: [4, 5, 6, 7, 0, 1, 2]

fn search_rotated(arr: &[i32], target: i32) -> i32 {
    let mut left: i32 = 0;
    let mut right: i32 = arr.len() as i32 - 1;
    
    while left <= right {
        let mid = left + (right - left) / 2;
        let mid_idx = mid as usize;
        
        // টার্গেট পাওয়া গেছে
        if arr[mid_idx] == target {
            return mid;
        }
        
        // কোন অংশ সর্টেড সেটা বের করি
        if arr[left as usize] <= arr[mid_idx] {
            // বাম অংশ সর্টেড
            if arr[left as usize] <= target && target < arr[mid_idx] {
                // বামে খুঁজব
                right = mid - 1;
            } else {
                // ডানে খুঁজব
                left = mid + 1;
            }
        } else {
            // ডান অংশ সর্টেড
            if arr[mid_idx] < target && target <= arr[right as usize] {
                // ডানে খুঁজব
                left = mid + 1;
            } else {
                // বামে খুঁজব
                right = mid - 1;
            }
        }
    }
    
    -1
}

// উদাহরণ: arr = [4, 5, 6, 7, 0, 1, 2]
// search_rotated(&arr, 0)  // 4
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// রোটেটেড সর্টেড অ্যারেতে সার্চ
// সর্টেড অ্যারে যেকোনো পয়েন্ট থেকে rotate করা হয়েছে

func searchRotated(arr []int, target int) int {
    left, right := 0, len(arr)-1
    
    for left <= right {
        mid := left + (right-left)/2
        
        // টার্গেট পাওয়া গেলে রিটার্ন করি
        if arr[mid] == target {
            return mid
        }
        
        // বাম অংশ সর্টেড কিনা দেখি
        if arr[left] <= arr[mid] {
            // বাম অংশ সর্টেড
            if arr[left] <= target && target < arr[mid] {
                // টার্গেট বাম অংশে
                right = mid - 1
            } else {
                // টার্গেট ডান অংশে
                left = mid + 1
            }
        } else {
            // ডান অংশ সর্টেড
            if arr[mid] < target && target <= arr[right] {
                // টার্গেট ডান অংশে
                left = mid + 1
            } else {
                // টার্গেট বাম অংশে
                right = mid - 1
            }
        }
    }
    
    return -1
}

// উদাহরণ: arr := []int{4, 5, 6, 7, 0, 1, 2}
// searchRotated(arr, 0)  // 4
// searchRotated(arr, 3)  // -1
```

</details>

---

## 📝 প্র্যাকটিস প্রবলেম

| # | প্রবলেম | ডিফিকাল্টি |
|---|---------|-----------|
| 1 | [Binary Search](https://leetcode.com/problems/binary-search/) | Easy |
| 2 | [Search Insert Position](https://leetcode.com/problems/search-insert-position/) | Easy |
| 3 | [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) | Medium |
| 4 | [Find Peak Element](https://leetcode.com/problems/find-peak-element/) | Medium |
