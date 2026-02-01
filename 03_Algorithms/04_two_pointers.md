# 👆 Two Pointers Technique

## 🤔 এটা কি?
Two Pointers হলো একটি টেকনিক যেখানে দুইটি pointer ব্যবহার করে array/string traverse করা হয়। এটি O(n²) কে O(n) এ নিয়ে আসতে পারে।

---

## 🎯 কখন ব্যবহার করবো?
- Sorted array তে pair খোঁজা
- Palindrome check
- Remove duplicates
- Container with most water
- Three sum, Four sum

---

## 💻 Common Patterns

### ১. Opposite Direction (Two ends)
```cpp
// #include <vector>

std::vector<int> two_sum_sorted(const std::vector<int>& arr, int target) {
    // Sorted array তে two sum
    int left = 0, right = arr.size() - 1;
    
    while (left < right) {
        int curr_sum = arr[left] + arr[right];
        
        if (curr_sum == target) {
            return {left, right};
        } else if (curr_sum < target) {
            left++;
        } else {
            right--;
        }
    }
    
    return {-1, -1};
}

// two_sum_sorted({1, 2, 3, 4, 6}, 6)  // {1, 3}
```

<details>
<summary>🐍 Python</summary>

```python
# সর্টেড অ্যারেতে দুইটি সংখ্যার যোগফল খুঁজে বের করা
# দুই প্রান্ত থেকে পয়েন্টার শুরু করে মাঝখানে আসা
def two_sum_sorted(arr: list[int], target: int) -> list[int]:
    left, right = 0, len(arr) - 1
    
    while left < right:
        curr_sum = arr[left] + arr[right]
        
        if curr_sum == target:
            return [left, right]
        elif curr_sum < target:
            left += 1  # যোগফল কম হলে বাম পয়েন্টার ডানে সরাও
        else:
            right -= 1  # যোগফল বেশি হলে ডান পয়েন্টার বামে সরাও
    
    return [-1, -1]

# two_sum_sorted([1, 2, 3, 4, 6], 6)  # [1, 3]
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// সর্টেড অ্যারেতে দুইটি সংখ্যার যোগফল খুঁজে বের করা
// দুই প্রান্ত থেকে পয়েন্টার শুরু করে মাঝখানে আসা
fn two_sum_sorted(arr: &[i32], target: i32) -> Vec<i32> {
    let mut left: usize = 0;
    let mut right: usize = arr.len() - 1;
    
    while left < right {
        let curr_sum = arr[left] + arr[right];
        
        if curr_sum == target {
            return vec![left as i32, right as i32];
        } else if curr_sum < target {
            left += 1;  // যোগফল কম হলে বাম পয়েন্টার ডানে সরাও
        } else {
            right -= 1;  // যোগফল বেশি হলে ডান পয়েন্টার বামে সরাও
        }
    }
    
    vec![-1, -1]
}

// two_sum_sorted(&[1, 2, 3, 4, 6], 6)  // [1, 3]
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// সর্টেড অ্যারেতে দুইটি সংখ্যার যোগফল খুঁজে বের করা
// দুই প্রান্ত থেকে পয়েন্টার শুরু করে মাঝখানে আসা
func twoSumSorted(arr []int, target int) []int {
    left, right := 0, len(arr)-1
    
    for left < right {
        currSum := arr[left] + arr[right]
        
        if currSum == target {
            return []int{left, right}
        } else if currSum < target {
            left++  // যোগফল কম হলে বাম পয়েন্টার ডানে সরাও
        } else {
            right--  // যোগফল বেশি হলে ডান পয়েন্টার বামে সরাও
        }
    }
    
    return []int{-1, -1}
}

// twoSumSorted([]int{1, 2, 3, 4, 6}, 6)  // [1, 3]
```

</details>

### ২. Same Direction (Fast & Slow)
```cpp
int remove_duplicates(std::vector<int>& nums) {
    // Remove duplicates in-place
    if (nums.empty()) return 0;
    
    int slow = 0;
    for (int fast = 1; fast < nums.size(); fast++) {
        if (nums[fast] != nums[slow]) {
            slow++;
            nums[slow] = nums[fast];
        }
    }
    
    return slow + 1;
}

std::vector<int> nums = {1, 1, 2, 2, 3};
// remove_duplicates(nums)  // 3, nums = [1, 2, 3, ...]
```

<details>
<summary>🐍 Python</summary>

```python
# ডুপ্লিকেট এলিমেন্ট ইন-প্লেসে সরানো
# স্লো পয়েন্টার ইউনিক এলিমেন্ট ট্র্যাক করে, ফাস্ট পয়েন্টার সব এলিমেন্ট দেখে
def remove_duplicates(nums: list[int]) -> int:
    if not nums:
        return 0
    
    slow = 0
    for fast in range(1, len(nums)):
        if nums[fast] != nums[slow]:
            slow += 1
            nums[slow] = nums[fast]  # নতুন ইউনিক এলিমেন্ট কপি করা
    
    return slow + 1

nums = [1, 1, 2, 2, 3]
# remove_duplicates(nums)  # 3, nums = [1, 2, 3, ...]
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// ডুপ্লিকেট এলিমেন্ট ইন-প্লেসে সরানো
// স্লো পয়েন্টার ইউনিক এলিমেন্ট ট্র্যাক করে, ফাস্ট পয়েন্টার সব এলিমেন্ট দেখে
fn remove_duplicates(nums: &mut Vec<i32>) -> usize {
    if nums.is_empty() {
        return 0;
    }
    
    let mut slow = 0;
    for fast in 1..nums.len() {
        if nums[fast] != nums[slow] {
            slow += 1;
            nums[slow] = nums[fast];  // নতুন ইউনিক এলিমেন্ট কপি করা
        }
    }
    
    slow + 1
}

// let mut nums = vec![1, 1, 2, 2, 3];
// remove_duplicates(&mut nums)  // 3, nums = [1, 2, 3, ...]
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// ডুপ্লিকেট এলিমেন্ট ইন-প্লেসে সরানো
// স্লো পয়েন্টার ইউনিক এলিমেন্ট ট্র্যাক করে, ফাস্ট পয়েন্টার সব এলিমেন্ট দেখে
func removeDuplicates(nums []int) int {
    if len(nums) == 0 {
        return 0
    }
    
    slow := 0
    for fast := 1; fast < len(nums); fast++ {
        if nums[fast] != nums[slow] {
            slow++
            nums[slow] = nums[fast]  // নতুন ইউনিক এলিমেন্ট কপি করা
        }
    }
    
    return slow + 1
}

// nums := []int{1, 1, 2, 2, 3}
// removeDuplicates(nums)  // 3, nums = [1, 2, 3, ...]
```

</details>

### ৩. Three Sum
```cpp
// #include <vector>
// #include <algorithm>

std::vector<std::vector<int>> three_sum(std::vector<int>& nums) {
    // Find triplets that sum to zero
    std::sort(nums.begin(), nums.end());
    std::vector<std::vector<int>> result;
    
    for (int i = 0; i < nums.size() - 2; i++) {
        if (i > 0 && nums[i] == nums[i - 1]) {
            continue;  // Skip duplicates
        }
        
        int left = i + 1, right = nums.size() - 1;
        
        while (left < right) {
            int total = nums[i] + nums[left] + nums[right];
            
            if (total == 0) {
                result.push_back({nums[i], nums[left], nums[right]});
                
                while (left < right && nums[left] == nums[left + 1]) left++;
                while (left < right && nums[right] == nums[right - 1]) right--;
                
                left++;
                right--;
            } else if (total < 0) {
                left++;
            } else {
                right--;
            }
        }
    }
    
    return result;
}

// three_sum({-1, 0, 1, 2, -1, -4})  // {{-1, -1, 2}, {-1, 0, 1}}
```

<details>
<summary>🐍 Python</summary>

```python
# তিনটি সংখ্যার যোগফল শূন্য হয় এমন সব ট্রিপলেট খুঁজে বের করা
# প্রথমে সর্ট করে তারপর একটি সংখ্যা ফিক্স করে বাকি দুটির জন্য টু পয়েন্টার
def three_sum(nums: list[int]) -> list[list[int]]:
    nums.sort()  # সর্ট করা আবশ্যক
    result = []
    
    for i in range(len(nums) - 2):
        if i > 0 and nums[i] == nums[i - 1]:
            continue  # ডুপ্লিকেট স্কিপ করা
        
        left, right = i + 1, len(nums) - 1
        
        while left < right:
            total = nums[i] + nums[left] + nums[right]
            
            if total == 0:
                result.append([nums[i], nums[left], nums[right]])
                
                # ডুপ্লিকেট স্কিপ করা
                while left < right and nums[left] == nums[left + 1]:
                    left += 1
                while left < right and nums[right] == nums[right - 1]:
                    right -= 1
                
                left += 1
                right -= 1
            elif total < 0:
                left += 1  # যোগফল বাড়াতে হবে
            else:
                right -= 1  # যোগফল কমাতে হবে
    
    return result

# three_sum([-1, 0, 1, 2, -1, -4])  # [[-1, -1, 2], [-1, 0, 1]]
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// তিনটি সংখ্যার যোগফল শূন্য হয় এমন সব ট্রিপলেট খুঁজে বের করা
// প্রথমে সর্ট করে তারপর একটি সংখ্যা ফিক্স করে বাকি দুটির জন্য টু পয়েন্টার
fn three_sum(nums: &mut Vec<i32>) -> Vec<Vec<i32>> {
    nums.sort();  // সর্ট করা আবশ্যক
    let mut result: Vec<Vec<i32>> = Vec::new();
    let n = nums.len();
    
    for i in 0..n.saturating_sub(2) {
        if i > 0 && nums[i] == nums[i - 1] {
            continue;  // ডুপ্লিকেট স্কিপ করা
        }
        
        let mut left = i + 1;
        let mut right = n - 1;
        
        while left < right {
            let total = nums[i] + nums[left] + nums[right];
            
            if total == 0 {
                result.push(vec![nums[i], nums[left], nums[right]]);
                
                // ডুপ্লিকেট স্কিপ করা
                while left < right && nums[left] == nums[left + 1] {
                    left += 1;
                }
                while left < right && nums[right] == nums[right - 1] {
                    right -= 1;
                }
                
                left += 1;
                right -= 1;
            } else if total < 0 {
                left += 1;  // যোগফল বাড়াতে হবে
            } else {
                right -= 1;  // যোগফল কমাতে হবে
            }
        }
    }
    
    result
}

// three_sum(&mut vec![-1, 0, 1, 2, -1, -4])  // [[-1, -1, 2], [-1, 0, 1]]
```

</details>

<details>
<summary>🐹 Go</summary>

```go
import "sort"

// তিনটি সংখ্যার যোগফল শূন্য হয় এমন সব ট্রিপলেট খুঁজে বের করা
// প্রথমে সর্ট করে তারপর একটি সংখ্যা ফিক্স করে বাকি দুটির জন্য টু পয়েন্টার
func threeSum(nums []int) [][]int {
    sort.Ints(nums)  // সর্ট করা আবশ্যক
    var result [][]int
    
    for i := 0; i < len(nums)-2; i++ {
        if i > 0 && nums[i] == nums[i-1] {
            continue  // ডুপ্লিকেট স্কিপ করা
        }
        
        left, right := i+1, len(nums)-1
        
        for left < right {
            total := nums[i] + nums[left] + nums[right]
            
            if total == 0 {
                result = append(result, []int{nums[i], nums[left], nums[right]})
                
                // ডুপ্লিকেট স্কিপ করা
                for left < right && nums[left] == nums[left+1] {
                    left++
                }
                for left < right && nums[right] == nums[right-1] {
                    right--
                }
                
                left++
                right--
            } else if total < 0 {
                left++  // যোগফল বাড়াতে হবে
            } else {
                right--  // যোগফল কমাতে হবে
            }
        }
    }
    
    return result
}

// threeSum([]int{-1, 0, 1, 2, -1, -4})  // [[-1, -1, 2], [-1, 0, 1]]
```

</details>

### ৪. Container With Most Water
```cpp
int max_area(const std::vector<int>& height) {
    // Maximum water container
    int left = 0, right = height.size() - 1;
    int max_water = 0;
    
    while (left < right) {
        int width = right - left;
        int h = std::min(height[left], height[right]);
        max_water = std::max(max_water, width * h);
        
        if (height[left] < height[right]) {
            left++;
        } else {
            right--;
        }
    }
    
    return max_water;
}
```

<details>
<summary>🐍 Python</summary>

```python
# সর্বাধিক পানি ধারণ করতে পারে এমন কন্টেইনার খুঁজে বের করা
# দুই প্রান্ত থেকে শুরু করে ছোট উচ্চতার দিকে পয়েন্টার সরানো
def max_area(height: list[int]) -> int:
    left, right = 0, len(height) - 1
    max_water = 0
    
    while left < right:
        width = right - left
        h = min(height[left], height[right])
        max_water = max(max_water, width * h)  # এরিয়া = প্রস্থ × উচ্চতা
        
        # ছোট উচ্চতার দিকের পয়েন্টার সরাও
        if height[left] < height[right]:
            left += 1
        else:
            right -= 1
    
    return max_water
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// সর্বাধিক পানি ধারণ করতে পারে এমন কন্টেইনার খুঁজে বের করা
// দুই প্রান্ত থেকে শুরু করে ছোট উচ্চতার দিকে পয়েন্টার সরানো
fn max_area(height: &[i32]) -> i32 {
    let mut left: usize = 0;
    let mut right: usize = height.len() - 1;
    let mut max_water = 0;
    
    while left < right {
        let width = (right - left) as i32;
        let h = height[left].min(height[right]);
        max_water = max_water.max(width * h);  // এরিয়া = প্রস্থ × উচ্চতা
        
        // ছোট উচ্চতার দিকের পয়েন্টার সরাও
        if height[left] < height[right] {
            left += 1;
        } else {
            right -= 1;
        }
    }
    
    max_water
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// সর্বাধিক পানি ধারণ করতে পারে এমন কন্টেইনার খুঁজে বের করা
// দুই প্রান্ত থেকে শুরু করে ছোট উচ্চতার দিকে পয়েন্টার সরানো
func maxArea(height []int) int {
    left, right := 0, len(height)-1
    maxWater := 0
    
    for left < right {
        width := right - left
        h := min(height[left], height[right])
        maxWater = max(maxWater, width*h)  // এরিয়া = প্রস্থ × উচ্চতা
        
        // ছোট উচ্চতার দিকের পয়েন্টার সরাও
        if height[left] < height[right] {
            left++
        } else {
            right--
        }
    }
    
    return maxWater
}

func min(a, b int) int {
    if a < b {
        return a
    }
    return b
}

func max(a, b int) int {
    if a > b {
        return a
    }
    return b
}
```

</details>

### ৫. Trapping Rain Water
```cpp
int trap(const std::vector<int>& height) {
    // Total trapped rain water
    if (height.empty()) return 0;
    
    int left = 0, right = height.size() - 1;
    int left_max = 0, right_max = 0;
    int water = 0;
    
    while (left < right) {
        if (height[left] < height[right]) {
            if (height[left] >= left_max) {
                left_max = height[left];
            } else {
                water += left_max - height[left];
            }
            left++;
        } else {
            if (height[right] >= right_max) {
                right_max = height[right];
            } else {
                water += right_max - height[right];
            }
            right--;
        }
    }
    
    return water;
}
```

<details>
<summary>🐍 Python</summary>

```python
# বৃষ্টির পানি আটকে রাখার পরিমাণ বের করা
# বাম ও ডান দিকের সর্বোচ্চ উচ্চতা ট্র্যাক করে পানি হিসাব করা
def trap(height: list[int]) -> int:
    if not height:
        return 0
    
    left, right = 0, len(height) - 1
    left_max, right_max = 0, 0
    water = 0
    
    while left < right:
        if height[left] < height[right]:
            if height[left] >= left_max:
                left_max = height[left]  # নতুন সর্বোচ্চ আপডেট
            else:
                water += left_max - height[left]  # পানি জমা হবে
            left += 1
        else:
            if height[right] >= right_max:
                right_max = height[right]  # নতুন সর্বোচ্চ আপডেট
            else:
                water += right_max - height[right]  # পানি জমা হবে
            right -= 1
    
    return water
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// বৃষ্টির পানি আটকে রাখার পরিমাণ বের করা
// বাম ও ডান দিকের সর্বোচ্চ উচ্চতা ট্র্যাক করে পানি হিসাব করা
fn trap(height: &[i32]) -> i32 {
    if height.is_empty() {
        return 0;
    }
    
    let mut left: usize = 0;
    let mut right: usize = height.len() - 1;
    let mut left_max = 0;
    let mut right_max = 0;
    let mut water = 0;
    
    while left < right {
        if height[left] < height[right] {
            if height[left] >= left_max {
                left_max = height[left];  // নতুন সর্বোচ্চ আপডেট
            } else {
                water += left_max - height[left];  // পানি জমা হবে
            }
            left += 1;
        } else {
            if height[right] >= right_max {
                right_max = height[right];  // নতুন সর্বোচ্চ আপডেট
            } else {
                water += right_max - height[right];  // পানি জমা হবে
            }
            right -= 1;
        }
    }
    
    water
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// বৃষ্টির পানি আটকে রাখার পরিমাণ বের করা
// বাম ও ডান দিকের সর্বোচ্চ উচ্চতা ট্র্যাক করে পানি হিসাব করা
func trap(height []int) int {
    if len(height) == 0 {
        return 0
    }
    
    left, right := 0, len(height)-1
    leftMax, rightMax := 0, 0
    water := 0
    
    for left < right {
        if height[left] < height[right] {
            if height[left] >= leftMax {
                leftMax = height[left]  // নতুন সর্বোচ্চ আপডেট
            } else {
                water += leftMax - height[left]  // পানি জমা হবে
            }
            left++
        } else {
            if height[right] >= rightMax {
                rightMax = height[right]  // নতুন সর্বোচ্চ আপডেট
            } else {
                water += rightMax - height[right]  // পানি জমা হবে
            }
            right--
        }
    }
    
    return water
}
```

</details>

---

## 📝 প্র্যাকটিস প্রবলেম

| # | প্রবলেম | ডিফিকাল্টি |
|---|---------|-----------|
| 1 | [Two Sum II - Sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) | Medium |
| 2 | [3Sum](https://leetcode.com/problems/3sum/) | Medium |
| 3 | [Container With Most Water](https://leetcode.com/problems/container-with-most-water/) | Medium |
| 4 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) | Hard |
