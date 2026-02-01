# 🗃️ হ্যাশ টেবিল (Hash Table)

## 🤔 এটা কি?
Hash Table হলো key-value pair সংরক্ষণের জন্য একটি ডাটা স্ট্রাকচার যেখানে **average O(1)** এ insert, delete, এবং search করা যায়।

## 🎯 কিভাবে কাজ করে?
1. **Hash Function:** Key কে index এ convert করে
2. **Collision Handling:** একই index এ একাধিক key আসলে handle করা

---

## ✅ Operations ও Complexity

| Operation | Average | Worst Case |
|-----------|---------|------------|
| Insert | O(1) | O(n) |
| Delete | O(1) | O(n) |
| Search | O(1) | O(n) |

---

## 💻 Built-in Hash Table

<details>
<summary>🐍 Python</summary>

```python
# হ্যাশ ম্যাপ (ডিকশনারি) তৈরি
hash_map = {"a": 1, "b": 2}

# ইনসার্ট - নতুন key-value যোগ করা
hash_map["c"] = 3

# এক্সেস - ভ্যালু পড়া
print(hash_map["a"])  # 1

# নিরাপদ এক্সেস - get() মেথড ব্যবহার করে
print(hash_map.get("d", "Not found"))

# ডিলিট - key মুছে ফেলা
del hash_map["a"]

# অস্তিত্ব যাচাই - key আছে কিনা দেখা
if "c" in hash_map:
    print("Found")

# ইটারেট - সব key-value দেখা
for key, value in hash_map.items():
    print(f"{key}: {value}")

# সেট - ইউনিক এলিমেন্ট রাখার জন্য
my_set = {1, 2}
my_set.add(3)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::{HashMap, HashSet};

fn main() {
    // হ্যাশ ম্যাপ তৈরি
    let mut hash_map: HashMap<&str, i32> = HashMap::new();
    hash_map.insert("a", 1);
    hash_map.insert("b", 2);

    // ইনসার্ট - নতুন key-value যোগ করা
    hash_map.insert("c", 3);

    // এক্সেস - ভ্যালু পড়া
    if let Some(value) = hash_map.get("a") {
        println!("{}", value);  // 1
    }

    // নিরাপদ এক্সেস - unwrap_or ব্যবহার করে
    println!("{}", hash_map.get("d").unwrap_or(&-1));

    // ডিলিট - key মুছে ফেলা
    hash_map.remove("a");

    // অস্তিত্ব যাচাই - key আছে কিনা দেখা
    if hash_map.contains_key("c") {
        println!("Found");
    }

    // ইটারেট - সব key-value দেখা
    for (key, value) in &hash_map {
        println!("{}: {}", key, value);
    }

    // সেট - ইউনিক এলিমেন্ট রাখার জন্য
    let mut my_set: HashSet<i32> = HashSet::new();
    my_set.insert(1);
    my_set.insert(2);
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
package main

import "fmt"

func main() {
    // হ্যাশ ম্যাপ তৈরি
    hashMap := map[string]int{"a": 1, "b": 2}

    // ইনসার্ট - নতুন key-value যোগ করা
    hashMap["c"] = 3

    // এক্সেস - ভ্যালু পড়া
    fmt.Println(hashMap["a"])  // 1

    // নিরাপদ এক্সেস - ok প্যাটার্ন ব্যবহার করে
    if value, ok := hashMap["d"]; ok {
        fmt.Println(value)
    } else {
        fmt.Println("Not found")
    }

    // ডিলিট - key মুছে ফেলা
    delete(hashMap, "a")

    // অস্তিত্ব যাচাই - key আছে কিনা দেখা
    if _, ok := hashMap["c"]; ok {
        fmt.Println("Found")
    }

    // ইটারেট - সব key-value দেখা
    for key, value := range hashMap {
        fmt.Printf("%s: %d\n", key, value)
    }

    // সেট - Go তে map[T]struct{} দিয়ে সেট তৈরি করা হয়
    mySet := make(map[int]struct{})
    mySet[1] = struct{}{}
    mySet[2] = struct{}{}
}
```

</details>

---

## 🔥 Hash Table Applications

### ১. Two Sum

<details>
<summary>🐍 Python</summary>

```python
def two_sum(nums: list[int], target: int) -> list[int]:
    # O(n) সময়, O(n) স্পেস - হ্যাশ ম্যাপে দেখা সংখ্যা রাখি
    seen = {}
    
    for i, num in enumerate(nums):
        complement = target - num  # টার্গেট থেকে বর্তমান সংখ্যা বাদ দিয়ে পরিপূরক বের করি
        if complement in seen:
            return [seen[complement], i]  # পরিপূরক পাওয়া গেলে ইনডেক্স রিটার্ন
        seen[num] = i  # সংখ্যা ও তার ইনডেক্স সেভ করি
    return []

# two_sum([2, 7, 11, 15], 9)  # [0, 1]
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::HashMap;

fn two_sum(nums: Vec<i32>, target: i32) -> Vec<i32> {
    // O(n) সময়, O(n) স্পেস - হ্যাশ ম্যাপে দেখা সংখ্যা রাখি
    let mut seen: HashMap<i32, i32> = HashMap::new();
    
    for (i, &num) in nums.iter().enumerate() {
        let complement = target - num;  // টার্গেট থেকে বর্তমান সংখ্যা বাদ দিয়ে পরিপূরক বের করি
        if let Some(&idx) = seen.get(&complement) {
            return vec![idx, i as i32];  // পরিপূরক পাওয়া গেলে ইনডেক্স রিটার্ন
        }
        seen.insert(num, i as i32);  // সংখ্যা ও তার ইনডেক্স সেভ করি
    }
    vec![]
}

// two_sum(vec![2, 7, 11, 15], 9)  // [0, 1]
```

</details>

<details>
<summary>🐹 Go</summary>

```go
func twoSum(nums []int, target int) []int {
    // O(n) সময়, O(n) স্পেস - হ্যাশ ম্যাপে দেখা সংখ্যা রাখি
    seen := make(map[int]int)
    
    for i, num := range nums {
        complement := target - num  // টার্গেট থেকে বর্তমান সংখ্যা বাদ দিয়ে পরিপূরক বের করি
        if idx, ok := seen[complement]; ok {
            return []int{idx, i}  // পরিপূরক পাওয়া গেলে ইনডেক্স রিটার্ন
        }
        seen[num] = i  // সংখ্যা ও তার ইনডেক্স সেভ করি
    }
    return []int{}
}

// twoSum([]int{2, 7, 11, 15}, 9)  // [0, 1]
```

</details>

### ২. Group Anagrams

<details>
<summary>🐍 Python</summary>

```python
from collections import defaultdict

def group_anagrams(strs: list[str]) -> list[list[str]]:
    # O(n × k log k) - প্রতিটি স্ট্রিং সর্ট করে গ্রুপ করি
    groups = defaultdict(list)
    
    for s in strs:
        key = ''.join(sorted(s))  # স্ট্রিং সর্ট করে key বানাই
        groups[key].append(s)  # একই key এর স্ট্রিং একসাথে রাখি
    
    return list(groups.values())

# group_anagrams(["eat", "tea", "tan", "ate", "nat", "bat"])
# [["eat", "tea", "ate"], ["tan", "nat"], ["bat"]]
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::HashMap;

fn group_anagrams(strs: Vec<String>) -> Vec<Vec<String>> {
    // O(n × k log k) - প্রতিটি স্ট্রিং সর্ট করে গ্রুপ করি
    let mut groups: HashMap<String, Vec<String>> = HashMap::new();
    
    for s in strs {
        let mut chars: Vec<char> = s.chars().collect();
        chars.sort();  // স্ট্রিং সর্ট করে key বানাই
        let key: String = chars.into_iter().collect();
        groups.entry(key).or_insert(vec![]).push(s);  // একই key এর স্ট্রিং একসাথে রাখি
    }
    
    groups.into_values().collect()
}

// group_anagrams(vec!["eat", "tea", "tan", "ate", "nat", "bat"])
// [["eat", "tea", "ate"], ["tan", "nat"], ["bat"]]
```

</details>

<details>
<summary>🐹 Go</summary>

```go
import "sort"

func groupAnagrams(strs []string) [][]string {
    // O(n × k log k) - প্রতিটি স্ট্রিং সর্ট করে গ্রুপ করি
    groups := make(map[string][]string)
    
    for _, s := range strs {
        // স্ট্রিং সর্ট করে key বানাই
        runes := []rune(s)
        sort.Slice(runes, func(i, j int) bool { return runes[i] < runes[j] })
        key := string(runes)
        groups[key] = append(groups[key], s)  // একই key এর স্ট্রিং একসাথে রাখি
    }
    
    result := make([][]string, 0, len(groups))
    for _, group := range groups {
        result = append(result, group)
    }
    return result
}

// groupAnagrams([]string{"eat", "tea", "tan", "ate", "nat", "bat"})
// [["eat", "tea", "ate"], ["tan", "nat"], ["bat"]]
```

</details>

### ৩. First Unique Character

<details>
<summary>🐍 Python</summary>

```python
def first_unique_char(s: str) -> int:
    # O(n) - প্রথমে সব ক্যারেক্টার গুনি, তারপর প্রথম ইউনিক খুঁজি
    count = {}
    
    # প্রতিটি ক্যারেক্টার কতবার আছে গুনি
    for c in s:
        count[c] = count.get(c, 0) + 1
    
    # প্রথম ইউনিক ক্যারেক্টার খুঁজি (যার কাউন্ট ১)
    for i, c in enumerate(s):
        if count[c] == 1:
            return i
    return -1
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::HashMap;

fn first_unique_char(s: String) -> i32 {
    // O(n) - প্রথমে সব ক্যারেক্টার গুনি, তারপর প্রথম ইউনিক খুঁজি
    let mut count: HashMap<char, i32> = HashMap::new();
    
    // প্রতিটি ক্যারেক্টার কতবার আছে গুনি
    for c in s.chars() {
        *count.entry(c).or_insert(0) += 1;
    }
    
    // প্রথম ইউনিক ক্যারেক্টার খুঁজি (যার কাউন্ট ১)
    for (i, c) in s.chars().enumerate() {
        if count.get(&c) == Some(&1) {
            return i as i32;
        }
    }
    -1
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
func firstUniqueChar(s string) int {
    // O(n) - প্রথমে সব ক্যারেক্টার গুনি, তারপর প্রথম ইউনিক খুঁজি
    count := make(map[rune]int)
    
    // প্রতিটি ক্যারেক্টার কতবার আছে গুনি
    for _, c := range s {
        count[c]++
    }
    
    // প্রথম ইউনিক ক্যারেক্টার খুঁজি (যার কাউন্ট ১)
    for i, c := range s {
        if count[c] == 1 {
            return i
        }
    }
    return -1
}
```

</details>

### ৪. Subarray Sum Equals K

<details>
<summary>🐍 Python</summary>

```python
def subarray_sum(nums: list[int], k: int) -> int:
    # O(n) - প্রিফিক্স সাম ও হ্যাশ ম্যাপ ব্যবহার করে সাবঅ্যারে গুনি
    count = 0
    prefix_sum = 0
    prefix_count = {0: 1}  # প্রিফিক্স সাম ০ এর কাউন্ট ১ দিয়ে শুরু
    
    for num in nums:
        prefix_sum += num
        # যদি (prefix_sum - k) আগে দেখা থাকে, তাহলে সেই সংখ্যক সাবঅ্যারে পাওয়া গেছে
        if prefix_sum - k in prefix_count:
            count += prefix_count[prefix_sum - k]
        # বর্তমান প্রিফিক্স সাম সেভ করি
        prefix_count[prefix_sum] = prefix_count.get(prefix_sum, 0) + 1
    
    return count
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::HashMap;

fn subarray_sum(nums: Vec<i32>, k: i32) -> i32 {
    // O(n) - প্রিফিক্স সাম ও হ্যাশ ম্যাপ ব্যবহার করে সাবঅ্যারে গুনি
    let mut count = 0;
    let mut prefix_sum = 0;
    let mut prefix_count: HashMap<i32, i32> = HashMap::new();
    prefix_count.insert(0, 1);  // প্রিফিক্স সাম ০ এর কাউন্ট ১ দিয়ে শুরু
    
    for num in nums {
        prefix_sum += num;
        // যদি (prefix_sum - k) আগে দেখা থাকে, তাহলে সেই সংখ্যক সাবঅ্যারে পাওয়া গেছে
        if let Some(&c) = prefix_count.get(&(prefix_sum - k)) {
            count += c;
        }
        // বর্তমান প্রিফিক্স সাম সেভ করি
        *prefix_count.entry(prefix_sum).or_insert(0) += 1;
    }
    
    count
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
func subarraySum(nums []int, k int) int {
    // O(n) - প্রিফিক্স সাম ও হ্যাশ ম্যাপ ব্যবহার করে সাবঅ্যারে গুনি
    count := 0
    prefixSum := 0
    prefixCount := map[int]int{0: 1}  // প্রিফিক্স সাম ০ এর কাউন্ট ১ দিয়ে শুরু
    
    for _, num := range nums {
        prefixSum += num
        // যদি (prefixSum - k) আগে দেখা থাকে, তাহলে সেই সংখ্যক সাবঅ্যারে পাওয়া গেছে
        if c, ok := prefixCount[prefixSum-k]; ok {
            count += c
        }
        // বর্তমান প্রিফিক্স সাম সেভ করি
        prefixCount[prefixSum]++
    }
    
    return count
}
```

</details>

---

## 🔧 HashSet (Unique Elements)

<details>
<summary>🐍 Python</summary>

```python
# সেট তৈরি - ইউনিক এলিমেন্ট রাখার জন্য
hash_set = set()
hash_set2 = {1, 2, 3}

# যোগ করা - নতুন এলিমেন্ট ইনসার্ট
hash_set2.add(4)

# মুছে ফেলা - discard() এরর দেয় না যদি না থাকে
hash_set2.discard(1)

# অস্তিত্ব যাচাই - O(1) এ চেক করা
if 2 in hash_set2:
    print("Found")

# সেট অপারেশন - ইউনিয়ন, ইন্টারসেকশন, ডিফারেন্স
a = {1, 2, 3}
b = {2, 3, 4}
print(a | b)  # Union: {1, 2, 3, 4}
print(a & b)  # Intersection: {2, 3}
print(a - b)  # Difference: {1}
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::HashSet;

fn main() {
    // সেট তৈরি - ইউনিক এলিমেন্ট রাখার জন্য
    let mut hash_set: HashSet<i32> = HashSet::new();
    let mut hash_set2: HashSet<i32> = [1, 2, 3].iter().cloned().collect();

    // যোগ করা - নতুন এলিমেন্ট ইনসার্ট
    hash_set2.insert(4);

    // মুছে ফেলা - remove() false রিটার্ন করে যদি না থাকে
    hash_set2.remove(&1);

    // অস্তিত্ব যাচাই - O(1) এ চেক করা
    if hash_set2.contains(&2) {
        println!("Found");
    }

    // সেট অপারেশন - ইউনিয়ন, ইন্টারসেকশন, ডিফারেন্স
    let a: HashSet<i32> = [1, 2, 3].iter().cloned().collect();
    let b: HashSet<i32> = [2, 3, 4].iter().cloned().collect();
    let union: HashSet<_> = a.union(&b).cloned().collect();
    let intersection: HashSet<_> = a.intersection(&b).cloned().collect();
    let difference: HashSet<_> = a.difference(&b).cloned().collect();
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
package main

import "fmt"

func main() {
    // সেট তৈরি - Go তে map[T]struct{} দিয়ে সেট বানানো হয়
    hashSet := make(map[int]struct{})
    hashSet2 := map[int]struct{}{1: {}, 2: {}, 3: {}}

    // যোগ করা - নতুন এলিমেন্ট ইনসার্ট
    hashSet2[4] = struct{}{}

    // মুছে ফেলা - delete() এরর দেয় না যদি না থাকে
    delete(hashSet2, 1)

    // অস্তিত্ব যাচাই - O(1) এ চেক করা
    if _, ok := hashSet2[2]; ok {
        fmt.Println("Found")
    }

    // সেট অপারেশন - ম্যানুয়ালি করতে হয়
    a := map[int]struct{}{1: {}, 2: {}, 3: {}}
    b := map[int]struct{}{2: {}, 3: {}, 4: {}}
    
    // Union - ইউনিয়ন
    union := make(map[int]struct{})
    for k := range a { union[k] = struct{}{} }
    for k := range b { union[k] = struct{}{} }
    
    // Intersection - ইন্টারসেকশন
    intersection := make(map[int]struct{})
    for k := range a {
        if _, ok := b[k]; ok { intersection[k] = struct{}{} }
    }
}
```

</details>

### Contains Duplicate

<details>
<summary>🐍 Python</summary>

```python
def contains_duplicate(nums: list[int]) -> bool:
    # O(n) - সেটে রেখে ডুপ্লিকেট চেক করি
    seen = set()
    for num in nums:
        if num in seen:  # আগে দেখা থাকলে ডুপ্লিকেট
            return True
        seen.add(num)
    return False
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::HashSet;

fn contains_duplicate(nums: Vec<i32>) -> bool {
    // O(n) - সেটে রেখে ডুপ্লিকেট চেক করি
    let mut seen: HashSet<i32> = HashSet::new();
    for num in nums {
        if seen.contains(&num) {  // আগে দেখা থাকলে ডুপ্লিকেট
            return true;
        }
        seen.insert(num);
    }
    false
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
func containsDuplicate(nums []int) bool {
    // O(n) - সেটে রেখে ডুপ্লিকেট চেক করি
    seen := make(map[int]struct{})
    for _, num := range nums {
        if _, ok := seen[num]; ok {  // আগে দেখা থাকলে ডুপ্লিকেট
            return true
        }
        seen[num] = struct{}{}
    }
    return false
}
```

</details>

### Intersection of Two Arrays

<details>
<summary>🐍 Python</summary>

```python
def intersection(nums1: list[int], nums2: list[int]) -> list[int]:
    # O(n + m) - দুটি অ্যারের কমন এলিমেন্ট বের করি
    set1 = set(nums1)  # প্রথম অ্যারেকে সেটে রূপান্তর
    return list(set1 & set(nums2))  # ইন্টারসেকশন বের করি
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::HashSet;

fn intersection(nums1: Vec<i32>, nums2: Vec<i32>) -> Vec<i32> {
    // O(n + m) - দুটি অ্যারের কমন এলিমেন্ট বের করি
    let set1: HashSet<i32> = nums1.into_iter().collect();  // প্রথম অ্যারেকে সেটে রূপান্তর
    let set2: HashSet<i32> = nums2.into_iter().collect();
    set1.intersection(&set2).cloned().collect()  // ইন্টারসেকশন বের করি
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
func intersection(nums1 []int, nums2 []int) []int {
    // O(n + m) - দুটি অ্যারের কমন এলিমেন্ট বের করি
    set1 := make(map[int]struct{})
    for _, num := range nums1 {  // প্রথম অ্যারেকে সেটে রূপান্তর
        set1[num] = struct{}{}
    }
    
    resultSet := make(map[int]struct{})
    for _, num := range nums2 {
        if _, ok := set1[num]; ok {  // কমন এলিমেন্ট খুঁজি
            resultSet[num] = struct{}{}
        }
    }
    
    result := make([]int, 0, len(resultSet))
    for num := range resultSet {
        result = append(result, num)
    }
    return result
}
```

</details>

---

## 📝 প্র্যাকটিস প্রবলেম

| # | প্রবলেম | ডিফিকাল্টি |
|---|---------|-----------|
| 1 | [Two Sum](https://leetcode.com/problems/two-sum/) | Easy |
| 2 | [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) | Easy |
| 3 | [Valid Anagram](https://leetcode.com/problems/valid-anagram/) | Easy |
| 4 | [Group Anagrams](https://leetcode.com/problems/group-anagrams/) | Medium |
| 5 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) | Medium |
| 6 | [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) | Medium |
