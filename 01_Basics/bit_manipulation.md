# 🔢 বিট ম্যানিপুলেশন (Bit Manipulation)

## 🤔 এটা কি?
বিট ম্যানিপুলেশন হলো binary level এ সংখ্যা নিয়ে কাজ করা। এটি অত্যন্ত দ্রুত এবং memory efficient।

## 🔧 Bitwise Operators

| Operator | Name | Example | Result |
|----------|------|---------|--------|
| `&` | AND | `5 & 3` | 1 |
| `\|` | OR | `5 \| 3` | 7 |
| `^` | XOR | `5 ^ 3` | 6 |
| `~` | NOT | `~5` | -6 |
| `<<` | Left Shift | `5 << 1` | 10 |
| `>>` | Right Shift | `5 >> 1` | 2 |

```
5 = 0101
3 = 0011
---------
AND:  0101 & 0011 = 0001 = 1
OR:   0101 | 0011 = 0111 = 7
XOR:  0101 ^ 0011 = 0110 = 6
```

---

## 🔥 গুরুত্বপূর্ণ Bit Tricks

<details>
<summary>🐍 Python</summary>

```python
# ১. জোড়/বিজোড় চেক করা
def is_odd(n):
    return (n & 1) == 1  # শেষ বিট 1 হলে বিজোড়

# ২. ২ দিয়ে গুণ/ভাগ করা
def multiply_by_2(n):
    return n << 1  # বামে শিফট = গুণ

def divide_by_2(n):
    return n >> 1  # ডানে শিফট = ভাগ

# ৩. ২ এর পাওয়ার কিনা চেক করা
def is_power_of_2(n):
    return n > 0 and (n & (n - 1)) == 0

# ৪. সেট বিট (1) গণনা করা
def count_set_bits(n):
    count = 0
    while n:
        count += n & 1  # শেষ বিট চেক
        n >>= 1  # ডানে শিফট
    return count

# Brian Kernighan's Algorithm - O(সেট বিট সংখ্যা)
def count_set_bits_fast(n):
    count = 0
    while n:
        n = n & (n - 1)  # সবচেয়ে ডানের 1 মুছে ফেলা
        count += 1
    return count

# ৫. i তম বিট Get/Set/Clear/Toggle করা
def get_bit(n, i):
    return (n >> i) & 1  # i তম বিট রিটার্ন

def set_bit(n, i):
    return n | (1 << i)  # i তম বিট 1 করা

def clear_bit(n, i):
    return n & ~(1 << i)  # i তম বিট 0 করা

def toggle_bit(n, i):
    return n ^ (1 << i)  # i তম বিট উল্টানো

# ৬. XOR দিয়ে swap করা (temp ছাড়া)
def swap(a, b):
    a = a ^ b
    b = a ^ b
    a = a ^ b
    return a, b

# ৭. একমাত্র non-repeating element খুঁজে বের করা
def single_number(nums):
    result = 0
    for num in nums:
        result ^= num  # XOR - জোড়া বাতিল হয়ে যায়
    return result

# ৮. i তম বিট সেট আছে কিনা
def is_bit_set(n, i):
    return (n & (1 << i)) != 0
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// ১. জোড়/বিজোড় চেক করা
fn is_odd(n: i32) -> bool {
    (n & 1) == 1 // শেষ বিট 1 হলে বিজোড়
}

// ২. ২ দিয়ে গুণ/ভাগ করা
fn multiply_by_2(n: i32) -> i32 {
    n << 1 // বামে শিফট = গুণ
}

fn divide_by_2(n: i32) -> i32 {
    n >> 1 // ডানে শিফট = ভাগ
}

// ৩. ২ এর পাওয়ার কিনা চেক করা
fn is_power_of_2(n: i32) -> bool {
    n > 0 && (n & (n - 1)) == 0
}

// ৪. সেট বিট (1) গণনা করা
fn count_set_bits(mut n: i32) -> i32 {
    let mut count = 0;
    while n != 0 {
        count += n & 1; // শেষ বিট চেক
        n >>= 1; // ডানে শিফট
    }
    count
}

// Brian Kernighan's Algorithm - O(সেট বিট সংখ্যা)
fn count_set_bits_fast(mut n: i32) -> i32 {
    let mut count = 0;
    while n != 0 {
        n = n & (n - 1); // সবচেয়ে ডানের 1 মুছে ফেলা
        count += 1;
    }
    count
}

// ৫. i তম বিট Get/Set/Clear/Toggle করা
fn get_bit(n: i32, i: i32) -> i32 {
    (n >> i) & 1 // i তম বিট রিটার্ন
}

fn set_bit(n: i32, i: i32) -> i32 {
    n | (1 << i) // i তম বিট 1 করা
}

fn clear_bit(n: i32, i: i32) -> i32 {
    n & !(1 << i) // i তম বিট 0 করা
}

fn toggle_bit(n: i32, i: i32) -> i32 {
    n ^ (1 << i) // i তম বিট উল্টানো
}

// ৬. XOR দিয়ে swap করা (temp ছাড়া)
fn swap(a: &mut i32, b: &mut i32) {
    *a = *a ^ *b;
    *b = *a ^ *b;
    *a = *a ^ *b;
}

// ৭. একমাত্র non-repeating element খুঁজে বের করা
fn single_number(nums: Vec<i32>) -> i32 {
    let mut result = 0;
    for num in nums {
        result ^= num; // XOR - জোড়া বাতিল হয়ে যায়
    }
    result
}

// ৮. i তম বিট সেট আছে কিনা
fn is_bit_set(n: i32, i: i32) -> bool {
    (n & (1 << i)) != 0
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// ১. জোড়/বিজোড় চেক করা
func isOdd(n int) bool {
    return (n & 1) == 1 // শেষ বিট 1 হলে বিজোড়
}

// ২. ২ দিয়ে গুণ/ভাগ করা
func multiplyBy2(n int) int {
    return n << 1 // বামে শিফট = গুণ
}

func divideBy2(n int) int {
    return n >> 1 // ডানে শিফট = ভাগ
}

// ৩. ২ এর পাওয়ার কিনা চেক করা
func isPowerOf2(n int) bool {
    return n > 0 && (n & (n - 1)) == 0
}

// ৪. সেট বিট (1) গণনা করা
func countSetBits(n int) int {
    count := 0
    for n != 0 {
        count += n & 1 // শেষ বিট চেক
        n >>= 1        // ডানে শিফট
    }
    return count
}

// Brian Kernighan's Algorithm - O(সেট বিট সংখ্যা)
func countSetBitsFast(n int) int {
    count := 0
    for n != 0 {
        n = n & (n - 1) // সবচেয়ে ডানের 1 মুছে ফেলা
        count++
    }
    return count
}

// ৫. i তম বিট Get/Set/Clear/Toggle করা
func getBit(n, i int) int {
    return (n >> i) & 1 // i তম বিট রিটার্ন
}

func setBit(n, i int) int {
    return n | (1 << i) // i তম বিট 1 করা
}

func clearBit(n, i int) int {
    return n & ^(1 << i) // i তম বিট 0 করা
}

func toggleBit(n, i int) int {
    return n ^ (1 << i) // i তম বিট উল্টানো
}

// ৬. XOR দিয়ে swap করা (temp ছাড়া)
func swap(a, b *int) {
    *a = *a ^ *b
    *b = *a ^ *b
    *a = *a ^ *b
}

// ৭. একমাত্র non-repeating element খুঁজে বের করা
func singleNumber(nums []int) int {
    result := 0
    for _, num := range nums {
        result ^= num // XOR - জোড়া বাতিল হয়ে যায়
    }
    return result
}

// ৮. i তম বিট সেট আছে কিনা
func isBitSet(n, i int) bool {
    return (n & (1 << i)) != 0
}
```

</details>

---

## 📝 প্র্যাকটিস প্রবলেম

| # | প্রবলেম | ডিফিকাল্টি |
|---|---------|-----------|
| 1 | [Single Number](https://leetcode.com/problems/single-number/) | Easy |
| 2 | [Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/) | Easy |
| 3 | [Power of Two](https://leetcode.com/problems/power-of-two/) | Easy |
| 4 | [Missing Number](https://leetcode.com/problems/missing-number/) | Easy |
| 5 | [Counting Bits](https://leetcode.com/problems/counting-bits/) | Easy |
