# 🔢 DSA এর জন্য গণিত (Mathematics for DSA)

## ১. GCD ও LCM

<details>
<summary>🐍 Python</summary>

```python
# GCD - Greatest Common Divisor (গরিষ্ঠ সাধারণ গুণনীয়ক)
def gcd(a, b):
    """Euclidean Algorithm - O(log(min(a,b)))"""
    while b:
        a, b = b, a % b  # বাকি দিয়ে ভাগ
    return a

# LCM - Least Common Multiple (লঘিষ্ঠ সাধারণ গুণিতক)
def lcm(a, b):
    return (a * b) // gcd(a, b)

# Python বিল্ট-ইন
import math
print(math.gcd(12, 8))  # 4
print(math.lcm(12, 8))  # 24
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// GCD - Greatest Common Divisor (গরিষ্ঠ সাধারণ গুণনীয়ক)
fn gcd(mut a: i64, mut b: i64) -> i64 {
    // Euclidean Algorithm - O(log(min(a,b)))
    while b != 0 {
        let temp = b;
        b = a % b; // বাকি দিয়ে ভাগ
        a = temp;
    }
    a
}

// LCM - Least Common Multiple (লঘিষ্ঠ সাধারণ গুণিতক)
fn lcm(a: i64, b: i64) -> i64 {
    (a * b) / gcd(a, b)
}

fn main() {
    println!("{}", gcd(12, 8));  // 4
    println!("{}", lcm(12, 8));  // 24
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// GCD - Greatest Common Divisor (গরিষ্ঠ সাধারণ গুণনীয়ক)
func gcd(a, b int) int {
    // Euclidean Algorithm - O(log(min(a,b)))
    for b != 0 {
        a, b = b, a%b // বাকি দিয়ে ভাগ
    }
    return a
}

// LCM - Least Common Multiple (লঘিষ্ঠ সাধারণ গুণিতক)
func lcm(a, b int) int {
    return (a * b) / gcd(a, b)
}

func main() {
    fmt.Println(gcd(12, 8))  // 4
    fmt.Println(lcm(12, 8))  // 24
}
```

</details>

---

## ২. Prime Numbers

<details>
<summary>🐍 Python</summary>

```python
def is_prime(n):
    """প্রাইম কিনা চেক - O(√n)"""
    if n < 2:
        return False
    if n == 2:
        return True
    if n % 2 == 0:
        return False  # জোড় সংখ্যা প্রাইম না (২ ছাড়া)
    for i in range(3, int(n**0.5) + 1, 2):
        if n % i == 0:
            return False
    return True

def sieve_of_eratosthenes(n):
    """n পর্যন্ত সব প্রাইম খুঁজে বের করা - O(n log log n)"""
    is_prime = [True] * (n + 1)
    is_prime[0] = is_prime[1] = False
    
    for i in range(2, int(n**0.5) + 1):
        if is_prime[i]:
            # i এর সব গুণিতক মুছে দাও
            for j in range(i*i, n + 1, i):
                is_prime[j] = False
    
    return [i for i in range(n + 1) if is_prime[i]]

print(sieve_of_eratosthenes(30))
# [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// প্রাইম কিনা চেক - O(√n)
fn is_prime(n: u64) -> bool {
    if n < 2 { return false; }
    if n == 2 { return true; }
    if n % 2 == 0 { return false; } // জোড় সংখ্যা প্রাইম না (২ ছাড়া)
    
    let sqrt_n = (n as f64).sqrt() as u64;
    for i in (3..=sqrt_n).step_by(2) {
        if n % i == 0 {
            return false;
        }
    }
    true
}

// n পর্যন্ত সব প্রাইম খুঁজে বের করা - O(n log log n)
fn sieve_of_eratosthenes(n: usize) -> Vec<usize> {
    let mut is_prime = vec![true; n + 1];
    is_prime[0] = false;
    if n > 0 { is_prime[1] = false; }
    
    let sqrt_n = (n as f64).sqrt() as usize;
    for i in 2..=sqrt_n {
        if is_prime[i] {
            // i এর সব গুণিতক মুছে দাও
            for j in (i*i..=n).step_by(i) {
                is_prime[j] = false;
            }
        }
    }
    
    (0..=n).filter(|&i| is_prime[i]).collect()
}

fn main() {
    println!("{:?}", sieve_of_eratosthenes(30));
    // [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
import "math"

// প্রাইম কিনা চেক - O(√n)
func isPrime(n int) bool {
    if n < 2 { return false }
    if n == 2 { return true }
    if n%2 == 0 { return false } // জোড় সংখ্যা প্রাইম না (২ ছাড়া)
    
    sqrtN := int(math.Sqrt(float64(n)))
    for i := 3; i <= sqrtN; i += 2 {
        if n%i == 0 {
            return false
        }
    }
    return true
}

// n পর্যন্ত সব প্রাইম খুঁজে বের করা - O(n log log n)
func sieveOfEratosthenes(n int) []int {
    isPrime := make([]bool, n+1)
    for i := range isPrime {
        isPrime[i] = true
    }
    isPrime[0], isPrime[1] = false, false
    
    sqrtN := int(math.Sqrt(float64(n)))
    for i := 2; i <= sqrtN; i++ {
        if isPrime[i] {
            // i এর সব গুণিতক মুছে দাও
            for j := i * i; j <= n; j += i {
                isPrime[j] = false
            }
        }
    }
    
    result := []int{}
    for i := 0; i <= n; i++ {
        if isPrime[i] {
            result = append(result, i)
        }
    }
    return result
}

// sieveOfEratosthenes(30)
// [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
```

</details>

---

## ৩. Prime Factorization

<details>
<summary>🐍 Python</summary>

```python
def prime_factors(n):
    """প্রাইম গুণনীয়ক বের করা - O(√n)"""
    factors = []
    d = 2
    while d * d <= n:
        while n % d == 0:
            factors.append(d)  # গুণনীয়ক যোগ
            n //= d
        d += 1
    if n > 1:
        factors.append(n)  # বাকি সংখ্যাটাও প্রাইম
    return factors

print(prime_factors(60))  # [2, 2, 3, 5]
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// প্রাইম গুণনীয়ক বের করা - O(√n)
fn prime_factors(mut n: i64) -> Vec<i64> {
    let mut factors = Vec::new();
    let mut d = 2;
    while d * d <= n {
        while n % d == 0 {
            factors.push(d); // গুণনীয়ক যোগ
            n /= d;
        }
        d += 1;
    }
    if n > 1 {
        factors.push(n); // বাকি সংখ্যাটাও প্রাইম
    }
    factors
}

fn main() {
    println!("{:?}", prime_factors(60)); // [2, 2, 3, 5]
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// প্রাইম গুণনীয়ক বের করা - O(√n)
func primeFactors(n int) []int {
    factors := []int{}
    d := 2
    for d*d <= n {
        for n%d == 0 {
            factors = append(factors, d) // গুণনীয়ক যোগ
            n /= d
        }
        d++
    }
    if n > 1 {
        factors = append(factors, n) // বাকি সংখ্যাটাও প্রাইম
    }
    return factors
}

// primeFactors(60) -> [2, 2, 3, 5]
```

</details>

---

## ৪. Modular Arithmetic

<details>
<summary>🐍 Python</summary>

```python
MOD = 10**9 + 7

# মডুলার অ্যারিথমেটিক নিয়ম:
# (a + b) % m = ((a % m) + (b % m)) % m
# (a * b) % m = ((a % m) * (b % m)) % m
# (a - b) % m = ((a % m) - (b % m) + m) % m

def mod_pow(base, exp, mod):
    """দ্রুত মডুলার এক্সপোনেন্সিয়েশন - O(log exp)"""
    result = 1
    base %= mod
    while exp > 0:
        if exp & 1:  # exp বিজোড় হলে
            result = (result * base) % mod
        exp >>= 1  # exp কে ২ দিয়ে ভাগ
        base = (base * base) % mod
    return result

# মডুলার ইনভার্স (যখন mod প্রাইম)
def mod_inverse(a, mod):
    """Fermat's little theorem: a^(-1) = a^(p-2) mod p"""
    return mod_pow(a, mod - 2, mod)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
const MOD: i64 = 1_000_000_007;

// মডুলার অ্যারিথমেটিক নিয়ম:
// (a + b) % m = ((a % m) + (b % m)) % m
// (a * b) % m = ((a % m) * (b % m)) % m
// (a - b) % m = ((a % m) - (b % m) + m) % m

// দ্রুত মডুলার এক্সপোনেন্সিয়েশন - O(log exp)
fn mod_pow(mut base: i64, mut exp: i64, m: i64) -> i64 {
    let mut result = 1;
    base %= m;
    while exp > 0 {
        if exp & 1 == 1 { // exp বিজোড় হলে
            result = (result * base) % m;
        }
        exp >>= 1; // exp কে ২ দিয়ে ভাগ
        base = (base * base) % m;
    }
    result
}

// মডুলার ইনভার্স (যখন mod প্রাইম)
fn mod_inverse(a: i64, m: i64) -> i64 {
    // Fermat's little theorem: a^(-1) = a^(p-2) mod p
    mod_pow(a, m - 2, m)
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
const MOD = 1000000007

// মডুলার অ্যারিথমেটিক নিয়ম:
// (a + b) % m = ((a % m) + (b % m)) % m
// (a * b) % m = ((a % m) * (b % m)) % m
// (a - b) % m = ((a % m) - (b % m) + m) % m

// দ্রুত মডুলার এক্সপোনেন্সিয়েশন - O(log exp)
func modPow(base, exp, mod int64) int64 {
    result := int64(1)
    base %= mod
    for exp > 0 {
        if exp&1 == 1 { // exp বিজোড় হলে
            result = (result * base) % mod
        }
        exp >>= 1 // exp কে ২ দিয়ে ভাগ
        base = (base * base) % mod
    }
    return result
}

// মডুলার ইনভার্স (যখন mod প্রাইম)
func modInverse(a, mod int64) int64 {
    // Fermat's little theorem: a^(-1) = a^(p-2) mod p
    return modPow(a, mod-2, mod)
}
```

</details>

---

## ৫. Factorial ও nCr

<details>
<summary>🐍 Python</summary>

```python
def factorial(n):
    """n! বের করা"""
    result = 1
    for i in range(2, n + 1):
        result *= i
    return result

def ncr(n, r):
    """nCr = n! / (r! × (n-r)!) - কম্বিনেশন"""
    if r > n:
        return 0
    if r == 0 or r == n:
        return 1
    return factorial(n) // (factorial(r) * factorial(n - r))

# nCr with mod (বড় সংখ্যার জন্য)
def ncr_mod(n, r, mod):
    if r > n:
        return 0
    
    # Factorial precompute করি
    fact = [1] * (n + 1)
    for i in range(1, n + 1):
        fact[i] = (fact[i-1] * i) % mod
    
    # nCr = n! × (r!)^(-1) × ((n-r)!)^(-1)
    return (fact[n] * mod_inverse(fact[r], mod) % mod * 
            mod_inverse(fact[n-r], mod) % mod)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// n! বের করা
fn factorial(n: u64) -> u64 {
    let mut result = 1;
    for i in 2..=n {
        result *= i;
    }
    result
}

// nCr = n! / (r! × (n-r)!) - কম্বিনেশন
fn ncr(n: u64, r: u64) -> u64 {
    if r > n { return 0; }
    if r == 0 || r == n { return 1; }
    factorial(n) / (factorial(r) * factorial(n - r))
}

// nCr with mod (বড় সংখ্যার জন্য)
fn ncr_mod(n: usize, r: usize, m: i64) -> i64 {
    if r > n { return 0; }
    
    // Factorial precompute করি
    let mut fact = vec![1i64; n + 1];
    for i in 1..=n {
        fact[i] = (fact[i-1] * i as i64) % m;
    }
    
    // nCr = n! × (r!)^(-1) × ((n-r)!)^(-1)
    let numerator = fact[n];
    let denominator = (mod_inverse(fact[r], m) * mod_inverse(fact[n-r], m)) % m;
    (numerator * denominator) % m
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// n! বের করা
func factorial(n int) int {
    result := 1
    for i := 2; i <= n; i++ {
        result *= i
    }
    return result
}

// nCr = n! / (r! × (n-r)!) - কম্বিনেশন
func ncr(n, r int) int {
    if r > n { return 0 }
    if r == 0 || r == n { return 1 }
    return factorial(n) / (factorial(r) * factorial(n-r))
}

// nCr with mod (বড় সংখ্যার জন্য)
func ncrMod(n, r int, mod int64) int64 {
    if r > n { return 0 }
    
    // Factorial precompute করি
    fact := make([]int64, n+1)
    fact[0] = 1
    for i := 1; i <= n; i++ {
        fact[i] = (fact[i-1] * int64(i)) % mod
    }
    
    // nCr = n! × (r!)^(-1) × ((n-r)!)^(-1)
    numerator := fact[n]
    denominator := (modInverse(fact[r], mod) * modInverse(fact[n-r], mod)) % mod
    return (numerator * denominator) % mod
}
```

</details>

---

## 📝 প্র্যাকটিস প্রবলেম

| # | প্রবলেম | ডিফিকাল্টি |
|---|---------|-----------|
| 1 | [Count Primes](https://leetcode.com/problems/count-primes/) | Medium |
| 2 | [Pow(x, n)](https://leetcode.com/problems/powx-n/) | Medium |
| 3 | [Unique Paths](https://leetcode.com/problems/unique-paths/) | Medium |
