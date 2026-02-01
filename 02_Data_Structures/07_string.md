# 📝 স্ট্রিং (String)

## 🤔 এটা কি?
String হলো characters এর sequence। Programming এ সবচেয়ে বেশি ব্যবহৃত data type গুলোর একটি।

---

## 💻 String Basics

<details>
<summary>🔷 C++</summary>

```cpp
// #include <string>
// #include <algorithm>
// #include <sstream>
// #include <vector>
// #include <iostream>

std::string s = "hello world";

// Access
std::cout << s[0] << std::endl;     // 'h'
std::cout << s[s.length()-1] << std::endl;    // 'd'
std::cout << s.substr(0, 5) << std::endl;   // "hello"

// Length
std::cout << s.length() << std::endl;   // 11

// Methods
std::string upper = s;
std::transform(upper.begin(), upper.end(), upper.begin(), ::toupper);
// "HELLO WORLD"

std::string lower = s;
std::transform(lower.begin(), lower.end(), lower.begin(), ::tolower);
// "hello world"

// Split (manual)
std::vector<std::string> split(const std::string& str) {
    std::vector<std::string> result;
    std::istringstream iss(str);
    std::string word;
    while (iss >> word) {
        result.push_back(word);
    }
    return result;
}

// Replace
std::string replaced = s;
std::replace(replaced.begin(), replaced.end(), 'l', 'L');
// "heLLo worLd"

// Find
size_t pos = s.find('o');  // 4

// Count
int count = std::count(s.begin(), s.end(), 'l');  // 3

// Check
bool is_alpha = std::all_of(s.begin(), s.end(), ::isalpha);  // false (has space)
bool is_digit = std::all_of(s.begin(), s.end(), ::isdigit);  // false
```

</details>

<details>
<summary>🐍 Python</summary>

```python
# স্ট্রিং বেসিক অপারেশন - অ্যাক্সেস, মেথড এবং ম্যানিপুলেশন

s = "hello world"

# অ্যাক্সেস - ইনডেক্স দিয়ে ক্যারেক্টার বের করা
print(s[0])       # 'h' - প্রথম ক্যারেক্টার
print(s[-1])      # 'd' - শেষ ক্যারেক্টার
print(s[0:5])     # "hello" - সাবস্ট্রিং (স্লাইসিং)

# দৈর্ঘ্য বের করা
print(len(s))     # 11

# বিল্ট-ইন মেথড
upper = s.upper()  # "HELLO WORLD" - বড় হাতের অক্ষরে
lower = s.lower()  # "hello world" - ছোট হাতের অক্ষরে

# স্প্লিট - স্পেস দিয়ে ভাগ করা
words = s.split()  # ["hello", "world"]

# রিপ্লেস - একটি ক্যারেক্টার অন্যটি দিয়ে বদলানো
replaced = s.replace('l', 'L')  # "heLLo worLd"

# খোঁজা - প্রথম অবস্থান
pos = s.find('o')  # 4

# গণনা - কতবার আছে
count = s.count('l')  # 3

# চেক করা
is_alpha = s.isalpha()  # False (স্পেস আছে)
is_digit = s.isdigit()  # False
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// স্ট্রিং বেসিক অপারেশন - Rust এ String এবং &str ব্যবহার

fn main() {
    let s = String::from("hello world");

    // অ্যাক্সেস - chars() দিয়ে ক্যারেক্টার বের করা
    println!("{}", s.chars().nth(0).unwrap());  // 'h'
    println!("{}", s.chars().last().unwrap());  // 'd'
    println!("{}", &s[0..5]);  // "hello" - সাবস্ট্রিং

    // দৈর্ঘ্য বের করা
    println!("{}", s.len());  // 11

    // বড় হাতের অক্ষরে রূপান্তর
    let upper = s.to_uppercase();  // "HELLO WORLD"

    // ছোট হাতের অক্ষরে রূপান্তর
    let lower = s.to_lowercase();  // "hello world"

    // স্প্লিট - স্পেস দিয়ে ভাগ করা
    let words: Vec<&str> = s.split_whitespace().collect();

    // রিপ্লেস - একটি ক্যারেক্টার অন্যটি দিয়ে বদলানো
    let replaced = s.replace('l', "L");  // "heLLo worLd"

    // খোঁজা - প্রথম অবস্থান
    let pos = s.find('o');  // Some(4)

    // গণনা - কতবার আছে
    let count = s.matches('l').count();  // 3

    // চেক করা
    let is_alpha = s.chars().all(|c| c.is_alphabetic());  // false
    let is_digit = s.chars().all(|c| c.is_numeric());     // false
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// স্ট্রিং বেসিক অপারেশন - Go তে strings প্যাকেজ ব্যবহার

package main

import (
    "fmt"
    "strings"
    "unicode"
)

func main() {
    s := "hello world"

    // অ্যাক্সেস - ইনডেক্স দিয়ে বাইট/রুন বের করা
    fmt.Println(string(s[0]))           // "h" - প্রথম ক্যারেক্টার
    fmt.Println(string(s[len(s)-1]))    // "d" - শেষ ক্যারেক্টার
    fmt.Println(s[0:5])                 // "hello" - সাবস্ট্রিং

    // দৈর্ঘ্য বের করা
    fmt.Println(len(s))  // 11

    // বড় হাতের অক্ষরে রূপান্তর
    upper := strings.ToUpper(s)  // "HELLO WORLD"

    // ছোট হাতের অক্ষরে রূপান্তর
    lower := strings.ToLower(s)  // "hello world"

    // স্প্লিট - স্পেস দিয়ে ভাগ করা
    words := strings.Fields(s)  // ["hello", "world"]

    // রিপ্লেস - একটি ক্যারেক্টার অন্যটি দিয়ে বদলানো
    replaced := strings.ReplaceAll(s, "l", "L")  // "heLLo worLd"

    // খোঁজা - প্রথম অবস্থান
    pos := strings.Index(s, "o")  // 4

    // গণনা - কতবার আছে
    count := strings.Count(s, "l")  // 3

    // চেক করা - সব অক্ষর letter কিনা
    isAlpha := true
    for _, r := range s {
        if !unicode.IsLetter(r) {
            isAlpha = false
            break
        }
    }
    // isAlpha = false (স্পেস আছে)

    fmt.Println(upper, lower, words, replaced, pos, count, isAlpha)
}
```

</details>

---

## 🔥 String Problems

### ১. Reverse String

<details>
<summary>🔷 C++</summary>

```cpp
// #include <string>
// #include <algorithm>

std::string reverse_string(std::string s) {
    // Method 1: Using reverse
    std::reverse(s.begin(), s.end());
    return s;
    
    // Method 2: Two pointers (in-place)
    // int left = 0, right = s.length() - 1;
    // while (left < right) {
    //     std::swap(s[left], s[right]);
    //     left++;
    //     right--;
    // }
    // return s;
}
```

</details>

<details>
<summary>🐍 Python</summary>

```python
# স্ট্রিং উল্টানো - দুইটি পদ্ধতি দেখানো হলো

def reverse_string(s: str) -> str:
    # পদ্ধতি ১: স্লাইসিং দিয়ে উল্টানো (সবচেয়ে সহজ)
    return s[::-1]
    
    # পদ্ধতি ২: টু পয়েন্টার দিয়ে উল্টানো (in-place)
    # chars = list(s)
    # left, right = 0, len(chars) - 1
    # while left < right:
    #     chars[left], chars[right] = chars[right], chars[left]
    #     left += 1
    #     right -= 1
    # return ''.join(chars)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// স্ট্রিং উল্টানো - chars কে collect করে reverse করা

fn reverse_string(s: &str) -> String {
    // পদ্ধতি ১: chars().rev() ব্যবহার করে
    s.chars().rev().collect()
    
    // পদ্ধতি ২: টু পয়েন্টার দিয়ে (in-place)
    // let mut chars: Vec<char> = s.chars().collect();
    // let (mut left, mut right) = (0, chars.len() - 1);
    // while left < right {
    //     chars.swap(left, right);
    //     left += 1;
    //     right -= 1;
    // }
    // chars.into_iter().collect()
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// স্ট্রিং উল্টানো - রুন স্লাইস দিয়ে কাজ করা

func reverseString(s string) string {
    // রুন স্লাইসে রূপান্তর (Unicode সাপোর্ট)
    runes := []rune(s)
    
    // টু পয়েন্টার দিয়ে উল্টানো
    left, right := 0, len(runes)-1
    for left < right {
        runes[left], runes[right] = runes[right], runes[left]
        left++
        right--
    }
    
    return string(runes)
}
```

</details>

### ২. Valid Palindrome

<details>
<summary>🔷 C++</summary>

```cpp
// #include <string>
// #include <algorithm>

bool is_palindrome(std::string s) {
    // Only alphanumeric, case insensitive
    std::string cleaned;
    for (char c : s) {
        if (std::isalnum(c)) {
            cleaned += std::tolower(c);
        }
    }
    
    std::string reversed = cleaned;
    std::reverse(reversed.begin(), reversed.end());
    return cleaned == reversed;
}

// is_palindrome("A man, a plan, a canal: Panama")  // true
```

</details>

<details>
<summary>🐍 Python</summary>

```python
# প্যালিনড্রোম চেক - শুধু অক্ষর ও সংখ্যা, case insensitive

def is_palindrome(s: str) -> bool:
    # শুধু alphanumeric ক্যারেক্টার রেখে ছোট হাতে নিয়ে আসা
    cleaned = ''.join(c.lower() for c in s if c.isalnum())
    
    # উল্টানো স্ট্রিং এর সাথে তুলনা
    return cleaned == cleaned[::-1]

# is_palindrome("A man, a plan, a canal: Panama")  # True
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// প্যালিনড্রোম চেক - শুধু alphanumeric ক্যারেক্টার বিবেচনা করা

fn is_palindrome(s: &str) -> bool {
    // শুধু alphanumeric রেখে lowercase এ নিয়ে আসা
    let cleaned: String = s
        .chars()
        .filter(|c| c.is_alphanumeric())
        .map(|c| c.to_ascii_lowercase())
        .collect();
    
    // উল্টানো স্ট্রিং এর সাথে তুলনা
    let reversed: String = cleaned.chars().rev().collect();
    cleaned == reversed
}

// is_palindrome("A man, a plan, a canal: Panama")  // true
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// প্যালিনড্রোম চেক - শুধু অক্ষর ও সংখ্যা বিবেচনা করা

import (
    "strings"
    "unicode"
)

func isPalindrome(s string) bool {
    // শুধু alphanumeric রেখে lowercase এ নিয়ে আসা
    var cleaned strings.Builder
    for _, r := range s {
        if unicode.IsLetter(r) || unicode.IsDigit(r) {
            cleaned.WriteRune(unicode.ToLower(r))
        }
    }
    
    // উল্টানো স্ট্রিং তৈরি করা
    str := cleaned.String()
    runes := []rune(str)
    for i, j := 0, len(runes)-1; i < j; i, j = i+1, j-1 {
        runes[i], runes[j] = runes[j], runes[i]
    }
    
    return str == string(runes)
}

// isPalindrome("A man, a plan, a canal: Panama")  // true
```

</details>

### ৩. Valid Anagram

<details>
<summary>🔷 C++</summary>

```cpp
// #include <string>
// #include <algorithm>

bool is_anagram(std::string s, std::string t) {
    // Two strings are anagrams if same chars with same frequency
    if (s.length() != t.length()) return false;
    
    std::sort(s.begin(), s.end());
    std::sort(t.begin(), t.end());
    return s == t;
}

// is_anagram("anagram", "nagaram")  // true
```

</details>

<details>
<summary>🐍 Python</summary>

```python
# অ্যানাগ্রাম চেক - একই অক্ষর একই সংখ্যায় থাকলে অ্যানাগ্রাম

def is_anagram(s: str, t: str) -> bool:
    # দৈর্ঘ্য আলাদা হলে অ্যানাগ্রাম না
    if len(s) != len(t):
        return False
    
    # সর্ট করে তুলনা করা (সহজ পদ্ধতি)
    return sorted(s) == sorted(t)
    
    # অথবা Counter ব্যবহার করে (বেশি efficient)
    # from collections import Counter
    # return Counter(s) == Counter(t)

# is_anagram("anagram", "nagaram")  # True
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// অ্যানাগ্রাম চেক - সর্ট করে তুলনা করা

fn is_anagram(s: &str, t: &str) -> bool {
    // দৈর্ঘ্য আলাদা হলে অ্যানাগ্রাম না
    if s.len() != t.len() {
        return false;
    }
    
    // দুইটি স্ট্রিং সর্ট করে তুলনা
    let mut s_chars: Vec<char> = s.chars().collect();
    let mut t_chars: Vec<char> = t.chars().collect();
    
    s_chars.sort();
    t_chars.sort();
    
    s_chars == t_chars
}

// is_anagram("anagram", "nagaram")  // true
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// অ্যানাগ্রাম চেক - রুন স্লাইস সর্ট করে তুলনা

import "sort"

func isAnagram(s string, t string) bool {
    // দৈর্ঘ্য আলাদা হলে অ্যানাগ্রাম না
    if len(s) != len(t) {
        return false
    }
    
    // রুন স্লাইসে রূপান্তর করে সর্ট করা
    sRunes := []rune(s)
    tRunes := []rune(t)
    
    sort.Slice(sRunes, func(i, j int) bool { return sRunes[i] < sRunes[j] })
    sort.Slice(tRunes, func(i, j int) bool { return tRunes[i] < tRunes[j] })
    
    return string(sRunes) == string(tRunes)
}

// isAnagram("anagram", "nagaram")  // true
```

</details>

### ৪. Longest Substring Without Repeating Characters

<details>
<summary>🔷 C++</summary>

```cpp
// #include <string>
// #include <unordered_map>
// #include <algorithm>

int length_of_longest_substring(std::string s) {
    // Sliding Window - O(n)
    std::unordered_map<char, int> char_index;
    int max_len = 0;
    int start = 0;
    
    for (int end = 0; end < s.length(); end++) {
        char c = s[end];
        if (char_index.find(c) != char_index.end() && char_index[c] >= start) {
            start = char_index[c] + 1;
        }
        
        char_index[c] = end;
        max_len = std::max(max_len, end - start + 1);
    }
    
    return max_len;
}

// length_of_longest_substring("abcabcbb")  // 3 ("abc")
```

</details>

<details>
<summary>🐍 Python</summary>

```python
# রিপিটিং ক্যারেক্টার ছাড়া সবচেয়ে লম্বা সাবস্ট্রিং - স্লাইডিং উইন্ডো

def length_of_longest_substring(s: str) -> int:
    # স্লাইডিং উইন্ডো টেকনিক - O(n) টাইম
    char_index = {}  # প্রতিটি ক্যারেক্টারের শেষ পজিশন
    max_len = 0
    start = 0  # উইন্ডোর শুরু
    
    for end, c in enumerate(s):
        # যদি ক্যারেক্টার আগে দেখা থাকে এবং উইন্ডোর ভেতরে থাকে
        if c in char_index and char_index[c] >= start:
            start = char_index[c] + 1  # উইন্ডো সরিয়ে দাও
        
        char_index[c] = end  # বর্তমান পজিশন আপডেট
        max_len = max(max_len, end - start + 1)
    
    return max_len

# length_of_longest_substring("abcabcbb")  # 3 ("abc")
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// রিপিটিং ক্যারেক্টার ছাড়া সবচেয়ে লম্বা সাবস্ট্রিং - স্লাইডিং উইন্ডো

use std::collections::HashMap;

fn length_of_longest_substring(s: &str) -> i32 {
    // স্লাইডিং উইন্ডো টেকনিক - O(n) টাইম
    let mut char_index: HashMap<char, i32> = HashMap::new();
    let mut max_len = 0;
    let mut start = 0;
    
    for (end, c) in s.chars().enumerate() {
        let end = end as i32;
        
        // যদি ক্যারেক্টার আগে দেখা থাকে এবং উইন্ডোর ভেতরে থাকে
        if let Some(&idx) = char_index.get(&c) {
            if idx >= start {
                start = idx + 1;  // উইন্ডো সরিয়ে দাও
            }
        }
        
        char_index.insert(c, end);  // বর্তমান পজিশন আপডেট
        max_len = max_len.max(end - start + 1);
    }
    
    max_len
}

// length_of_longest_substring("abcabcbb")  // 3 ("abc")
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// রিপিটিং ক্যারেক্টার ছাড়া সবচেয়ে লম্বা সাবস্ট্রিং - স্লাইডিং উইন্ডো

func lengthOfLongestSubstring(s string) int {
    // স্লাইডিং উইন্ডো টেকনিক - O(n) টাইম
    charIndex := make(map[rune]int)  // প্রতিটি ক্যারেক্টারের শেষ পজিশন
    maxLen := 0
    start := 0  // উইন্ডোর শুরু
    
    for end, c := range s {
        // যদি ক্যারেক্টার আগে দেখা থাকে এবং উইন্ডোর ভেতরে থাকে
        if idx, found := charIndex[c]; found && idx >= start {
            start = idx + 1  // উইন্ডো সরিয়ে দাও
        }
        
        charIndex[c] = end  // বর্তমান পজিশন আপডেট
        if end-start+1 > maxLen {
            maxLen = end - start + 1
        }
    }
    
    return maxLen
}

// lengthOfLongestSubstring("abcabcbb")  // 3 ("abc")
```

</details>

### ৫. Longest Palindromic Substring

<details>
<summary>🔷 C++</summary>

```cpp
// #include <string>

std::string longest_palindrome(std::string s) {
    // Expand from center - O(n²)
    auto expand = [&](int left, int right) -> std::string {
        while (left >= 0 && right < s.length() && s[left] == s[right]) {
            left--;
            right++;
        }
        return s.substr(left + 1, right - left - 1);
    };
    
    std::string result = "";
    for (int i = 0; i < s.length(); i++) {
        // Odd length
        std::string odd = expand(i, i);
        if (odd.length() > result.length()) {
            result = odd;
        }
        
        // Even length
        std::string even = expand(i, i + 1);
        if (even.length() > result.length()) {
            result = even;
        }
    }
    
    return result;
}

// longest_palindrome("babad")  // "bab" or "aba"
```

</details>

<details>
<summary>🐍 Python</summary>

```python
# সবচেয়ে লম্বা প্যালিনড্রোম সাবস্ট্রিং - সেন্টার থেকে এক্সপান্ড

def longest_palindrome(s: str) -> str:
    # সেন্টার থেকে এক্সপান্ড করার হেল্পার ফাংশন
    def expand(left: int, right: int) -> str:
        # যতক্ষণ দুই পাশের ক্যারেক্টার মিলছে এক্সপান্ড করো
        while left >= 0 and right < len(s) and s[left] == s[right]:
            left -= 1
            right += 1
        return s[left + 1:right]
    
    result = ""
    for i in range(len(s)):
        # বিজোড় দৈর্ঘ্যের প্যালিনড্রোম (একটি সেন্টার)
        odd = expand(i, i)
        if len(odd) > len(result):
            result = odd
        
        # জোড় দৈর্ঘ্যের প্যালিনড্রোম (দুইটি সেন্টার)
        even = expand(i, i + 1)
        if len(even) > len(result):
            result = even
    
    return result

# longest_palindrome("babad")  # "bab" অথবা "aba"
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// সবচেয়ে লম্বা প্যালিনড্রোম সাবস্ট্রিং - সেন্টার থেকে এক্সপান্ড

fn longest_palindrome(s: &str) -> String {
    let chars: Vec<char> = s.chars().collect();
    
    // সেন্টার থেকে এক্সপান্ড করার হেল্পার ফাংশন
    let expand = |mut left: i32, mut right: i32| -> (i32, i32) {
        while left >= 0 && (right as usize) < chars.len() 
            && chars[left as usize] == chars[right as usize] {
            left -= 1;
            right += 1;
        }
        (left + 1, right)
    };
    
    let (mut start, mut end) = (0, 0);
    
    for i in 0..chars.len() {
        // বিজোড় দৈর্ঘ্যের প্যালিনড্রোম
        let (l1, r1) = expand(i as i32, i as i32);
        if r1 - l1 > end - start {
            start = l1;
            end = r1;
        }
        
        // জোড় দৈর্ঘ্যের প্যালিনড্রোম
        let (l2, r2) = expand(i as i32, (i + 1) as i32);
        if r2 - l2 > end - start {
            start = l2;
            end = r2;
        }
    }
    
    chars[start as usize..end as usize].iter().collect()
}

// longest_palindrome("babad")  // "bab" অথবা "aba"
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// সবচেয়ে লম্বা প্যালিনড্রোম সাবস্ট্রিং - সেন্টার থেকে এক্সপান্ড

func longestPalindrome(s string) string {
    runes := []rune(s)
    
    // সেন্টার থেকে এক্সপান্ড করার হেল্পার ফাংশন
    expand := func(left, right int) (int, int) {
        for left >= 0 && right < len(runes) && runes[left] == runes[right] {
            left--
            right++
        }
        return left + 1, right
    }
    
    start, end := 0, 0
    
    for i := range runes {
        // বিজোড় দৈর্ঘ্যের প্যালিনড্রোম
        l1, r1 := expand(i, i)
        if r1-l1 > end-start {
            start, end = l1, r1
        }
        
        // জোড় দৈর্ঘ্যের প্যালিনড্রোম
        l2, r2 := expand(i, i+1)
        if r2-l2 > end-start {
            start, end = l2, r2
        }
    }
    
    return string(runes[start:end])
}

// longestPalindrome("babad")  // "bab" অথবা "aba"
```

</details>

### ৬. String to Integer (atoi)

<details>
<summary>🔷 C++</summary>

```cpp
// #include <string>
// #include <climits>
// #include <algorithm>

int my_atoi(std::string s) {
    // Trim leading spaces
    int i = 0;
    while (i < s.length() && s[i] == ' ') i++;
    
    if (i >= s.length()) return 0;
    
    int sign = 1;
    
    if (s[i] == '-') {
        sign = -1;
        i++;
    } else if (s[i] == '+') {
        i++;
    }
    
    long result = 0;
    while (i < s.length() && std::isdigit(s[i])) {
        result = result * 10 + (s[i] - '0');
        i++;
        
        // Check overflow
        if (result * sign > INT_MAX) return INT_MAX;
        if (result * sign < INT_MIN) return INT_MIN;
    }
    
    return result * sign;
}
```

</details>

<details>
<summary>🐍 Python</summary>

```python
# স্ট্রিং থেকে ইন্টিজারে রূপান্তর - atoi ইমপ্লিমেন্টেশন

def my_atoi(s: str) -> int:
    INT_MAX = 2**31 - 1
    INT_MIN = -2**31
    
    # শুরুর স্পেস বাদ দেওয়া
    s = s.lstrip()
    
    if not s:
        return 0
    
    # সাইন চেক করা
    sign = 1
    i = 0
    
    if s[i] == '-':
        sign = -1
        i += 1
    elif s[i] == '+':
        i += 1
    
    # সংখ্যা পড়া
    result = 0
    while i < len(s) and s[i].isdigit():
        result = result * 10 + int(s[i])
        i += 1
        
        # ওভারফ্লো চেক
        if result * sign > INT_MAX:
            return INT_MAX
        if result * sign < INT_MIN:
            return INT_MIN
    
    return result * sign
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// স্ট্রিং থেকে ইন্টিজারে রূপান্তর - atoi ইমপ্লিমেন্টেশন

fn my_atoi(s: &str) -> i32 {
    let s = s.trim_start();  // শুরুর স্পেস বাদ দেওয়া
    
    if s.is_empty() {
        return 0;
    }
    
    let chars: Vec<char> = s.chars().collect();
    let mut i = 0;
    let mut sign: i64 = 1;
    
    // সাইন চেক করা
    if chars[i] == '-' {
        sign = -1;
        i += 1;
    } else if chars[i] == '+' {
        i += 1;
    }
    
    // সংখ্যা পড়া
    let mut result: i64 = 0;
    while i < chars.len() && chars[i].is_ascii_digit() {
        result = result * 10 + (chars[i] as i64 - '0' as i64);
        i += 1;
        
        // ওভারফ্লো চেক
        if result * sign > i32::MAX as i64 {
            return i32::MAX;
        }
        if result * sign < i32::MIN as i64 {
            return i32::MIN;
        }
    }
    
    (result * sign) as i32
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// স্ট্রিং থেকে ইন্টিজারে রূপান্তর - atoi ইমপ্লিমেন্টেশন

import (
    "math"
    "strings"
    "unicode"
)

func myAtoi(s string) int {
    // শুরুর স্পেস বাদ দেওয়া
    s = strings.TrimLeft(s, " ")
    
    if len(s) == 0 {
        return 0
    }
    
    runes := []rune(s)
    i := 0
    sign := 1
    
    // সাইন চেক করা
    if runes[i] == '-' {
        sign = -1
        i++
    } else if runes[i] == '+' {
        i++
    }
    
    // সংখ্যা পড়া
    result := 0
    for i < len(runes) && unicode.IsDigit(runes[i]) {
        digit := int(runes[i] - '0')
        result = result*10 + digit
        i++
        
        // ওভারফ্লো চেক
        if result*sign > math.MaxInt32 {
            return math.MaxInt32
        }
        if result*sign < math.MinInt32 {
            return math.MinInt32
        }
    }
    
    return result * sign
}
```

</details>

### ৭. Group Anagrams

<details>
<summary>🔷 C++</summary>

```cpp
// #include <vector>
// #include <string>
// #include <unordered_map>
// #include <algorithm>

std::vector<std::vector<std::string>> group_anagrams(std::vector<std::string>& strs) {
    std::unordered_map<std::string, std::vector<std::string>> groups;
    
    for (const std::string& s : strs) {
        std::string key = s;
        std::sort(key.begin(), key.end());
        groups[key].push_back(s);
    }
    
    std::vector<std::vector<std::string>> result;
    for (const auto& [key, group] : groups) {
        result.push_back(group);
    }
    return result;
}
```

</details>

<details>
<summary>🐍 Python</summary>

```python
# অ্যানাগ্রাম গ্রুপ করা - একই অক্ষরের শব্দগুলো একসাথে

from collections import defaultdict
from typing import List

def group_anagrams(strs: List[str]) -> List[List[str]]:
    # সর্ট করা স্ট্রিং কে key হিসেবে ব্যবহার
    groups = defaultdict(list)
    
    for s in strs:
        # সর্ট করা স্ট্রিং হলো এর অ্যানাগ্রাম গ্রুপের key
        key = ''.join(sorted(s))
        groups[key].append(s)
    
    return list(groups.values())

# group_anagrams(["eat","tea","tan","ate","nat","bat"])
# Output: [["eat","tea","ate"],["tan","nat"],["bat"]]
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// অ্যানাগ্রাম গ্রুপ করা - HashMap ব্যবহার করে

use std::collections::HashMap;

fn group_anagrams(strs: Vec<String>) -> Vec<Vec<String>> {
    // সর্ট করা স্ট্রিং কে key হিসেবে ব্যবহার
    let mut groups: HashMap<String, Vec<String>> = HashMap::new();
    
    for s in strs {
        // সর্ট করা স্ট্রিং তৈরি (key হিসেবে)
        let mut chars: Vec<char> = s.chars().collect();
        chars.sort();
        let key: String = chars.into_iter().collect();
        
        // গ্রুপে যোগ করা
        groups.entry(key).or_insert(Vec::new()).push(s);
    }
    
    groups.into_values().collect()
}

// group_anagrams(vec!["eat","tea","tan","ate","nat","bat"])
// Output: [["eat","tea","ate"],["tan","nat"],["bat"]]
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// অ্যানাগ্রাম গ্রুপ করা - map ব্যবহার করে

import "sort"

func groupAnagrams(strs []string) [][]string {
    // সর্ট করা স্ট্রিং কে key হিসেবে ব্যবহার
    groups := make(map[string][]string)
    
    for _, s := range strs {
        // সর্ট করা স্ট্রিং তৈরি (key হিসেবে)
        runes := []rune(s)
        sort.Slice(runes, func(i, j int) bool { return runes[i] < runes[j] })
        key := string(runes)
        
        // গ্রুপে যোগ করা
        groups[key] = append(groups[key], s)
    }
    
    // রেজাল্ট তৈরি
    result := make([][]string, 0, len(groups))
    for _, group := range groups {
        result = append(result, group)
    }
    return result
}

// groupAnagrams([]string{"eat","tea","tan","ate","nat","bat"})
// Output: [["eat","tea","ate"],["tan","nat"],["bat"]]
```

</details>

---

## 📝 প্র্যাকটিস প্রবলেম

| # | প্রবলেম | ডিফিকাল্টি |
|---|---------|-----------|
| 1 | [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) | Easy |
| 2 | [Valid Anagram](https://leetcode.com/problems/valid-anagram/) | Easy |
| 3 | [Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/) | Easy |
| 4 | [Longest Substring Without Repeating](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | Medium |
| 5 | [Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/) | Medium |
| 6 | [Group Anagrams](https://leetcode.com/problems/group-anagrams/) | Medium |
