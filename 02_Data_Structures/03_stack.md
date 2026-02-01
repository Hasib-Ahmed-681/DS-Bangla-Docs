# 📚 স্ট্যাক (Stack)

## 🤔 এটা কি?
স্ট্যাক হলো **LIFO (Last In First Out)** ডাটা স্ট্রাকচার। অর্থাৎ, **যেটা সবার শেষে ঢুকবে, সেটা সবার আগে বের হবে।**

### 📦 বাস্তব উদাহরণ:
- 🍽️ **প্লেটের স্তূপ** - উপরের প্লেট আগে নিতে হয়
- ↩️ **Undo Button** - সর্বশেষ action আগে undo হয়
- 📚 **বইয়ের স্তূপ** - উপরের বই আগে তুলতে হয়
- 🔙 **Browser Back Button** - সর্বশেষ visited page আগে যায়

---

## ✅ প্রধান অপারেশন ও কমপ্লেক্সিটি

| অপারেশন | বিবরণ | Time Complexity |
|---------|-------|-----------------|
| **Push** | উপরে ডাটা রাখা | O(1) |
| **Pop** | উপর থেকে ডাটা বের করা | O(1) |
| **Peek/Top** | উপরের ডাটা দেখা (বের না করে) | O(1) |
| **isEmpty** | স্ট্যাক খালি কিনা চেক | O(1) |
| **Size** | কতগুলো এলিমেন্ট আছে | O(1) |

---

## 💻 Stack Implementation

### ১. Basic Stack Implementation (সহজ পদ্ধতি)

<details>
<summary>🐍 Python</summary>

```python
# Stack using list - Python এর সবচেয়ে সহজ পদ্ধতি
stack = []

# Push - উপরে যোগ করা
stack.append('A')
stack.append('B')
stack.append('C')
print(f"Stack: {stack}")  # ['A', 'B', 'C']

# Pop - উপর থেকে বের করা
top = stack.pop()
print(f"Popped: {top}")     # C (LIFO)
print(f"Stack now: {stack}") # ['A', 'B']

# Peek - শুধু দেখা
print(f"Top Element: {stack[-1]}")  # B

# isEmpty Check
print(f"Is Empty: {len(stack) == 0}")  # False
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
fn main() {
    // Stack using Vec
    let mut stack: Vec<char> = Vec::new();
    
    // Push - উপরে যোগ করা
    stack.push('A');
    stack.push('B');
    stack.push('C');
    println!("Stack: {:?}", stack); // ['A', 'B', 'C']
    
    // Pop - উপর থেকে বের করা
    if let Some(top) = stack.pop() {
        println!("Popped: {}", top); // C (LIFO)
    }
    println!("Stack now: {:?}", stack); // ['A', 'B']
    
    // Peek - শুধু দেখা
    if let Some(top) = stack.last() {
        println!("Top Element: {}", top); // B
    }
    
    // isEmpty Check
    println!("Is Empty: {}", stack.is_empty()); // false
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
package main

import "fmt"

func main() {
    // Stack using slice
    stack := []byte{}
    
    // Push - উপরে যোগ করা
    stack = append(stack, 'A')
    stack = append(stack, 'B')
    stack = append(stack, 'C')
    fmt.Printf("Stack: %c\n", stack) // [A B C]
    
    // Pop - উপর থেকে বের করা
    top := stack[len(stack)-1]
    stack = stack[:len(stack)-1]
    fmt.Printf("Popped: %c\n", top)     // C (LIFO)
    fmt.Printf("Stack now: %c\n", stack) // [A B]
    
    // Peek - শুধু দেখা
    fmt.Printf("Top Element: %c\n", stack[len(stack)-1]) // B
    
    // isEmpty Check
    fmt.Printf("Is Empty: %v\n", len(stack) == 0) // false
}
```

</details>

### ২. Class দিয়ে Complete Implementation

<details>
<summary>🐍 Python</summary>

```python
class Stack:
    def __init__(self, max_size=-1):
        self.items = []
        self.max_size = max_size  # Optional: Maximum capacity
    
    def push(self, item):
        """উপরে আইটেম যোগ করা - O(1)"""
        if self.is_full():
            raise OverflowError("Stack is full!")
        self.items.append(item)
    
    def pop(self):
        """উপর থেকে আইটেম বের করা - O(1)"""
        if self.is_empty():
            raise IndexError("Stack is empty!")
        return self.items.pop()
    
    def peek(self):
        """উপরের আইটেম দেখা (বের না করে) - O(1)"""
        if self.is_empty():
            raise IndexError("Stack is empty!")
        return self.items[-1]
    
    def is_empty(self):
        """স্ট্যাক খালি কিনা - O(1)"""
        return len(self.items) == 0
    
    def is_full(self):
        """স্ট্যাক পূর্ণ কিনা - O(1)"""
        if self.max_size == -1:
            return False
        return len(self.items) >= self.max_size
    
    def size(self):
        """স্ট্যাকে কয়টি আইটেম আছে - O(1)"""
        return len(self.items)

# ব্যবহার
s = Stack()
s.push(10)
s.push(20)
s.push(30)
print(f"Stack: {s.items}")  # [10, 20, 30]

print(f"Pop: {s.pop()}")    # 30
print(f"Peek: {s.peek()}")  # 20
print(f"Size: {s.size()}")  # 2
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
struct Stack {
    items: Vec<i32>,
    max_size: Option<usize>, // Optional: Maximum capacity
}

impl Stack {
    fn new(max_size: Option<usize>) -> Self {
        Stack { items: Vec::new(), max_size }
    }
    
    // উপরে আইটেম যোগ করা - O(1)
    fn push(&mut self, item: i32) -> Result<(), &'static str> {
        if self.is_full() {
            return Err("Stack is full!");
        }
        self.items.push(item);
        Ok(())
    }
    
    // উপর থেকে আইটেম বের করা - O(1)
    fn pop(&mut self) -> Result<i32, &'static str> {
        self.items.pop().ok_or("Stack is empty!")
    }
    
    // উপরের আইটেম দেখা (বের না করে) - O(1)
    fn peek(&self) -> Result<&i32, &'static str> {
        self.items.last().ok_or("Stack is empty!")
    }
    
    fn is_empty(&self) -> bool { self.items.is_empty() }
    
    fn is_full(&self) -> bool {
        match self.max_size {
            None => false,
            Some(max) => self.items.len() >= max,
        }
    }
    
    fn size(&self) -> usize { self.items.len() }
}

fn main() {
    let mut s = Stack::new(None);
    s.push(10).unwrap();
    s.push(20).unwrap();
    s.push(30).unwrap();
    println!("Stack: {:?}", s.items); // [10, 20, 30]
    
    println!("Pop: {}", s.pop().unwrap());   // 30
    println!("Peek: {}", s.peek().unwrap()); // 20
    println!("Size: {}", s.size());           // 2
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
type Stack struct {
    items   []int
    maxSize int // -1 means unlimited
}

func NewStack(maxSize int) *Stack {
    return &Stack{items: []int{}, maxSize: maxSize}
}

// উপরে আইটেম যোগ করা - O(1)
func (s *Stack) Push(item int) error {
    if s.IsFull() {
        return fmt.Errorf("Stack is full!")
    }
    s.items = append(s.items, item)
    return nil
}

// উপর থেকে আইটেম বের করা - O(1)
func (s *Stack) Pop() (int, error) {
    if s.IsEmpty() {
        return 0, fmt.Errorf("Stack is empty!")
    }
    top := s.items[len(s.items)-1]
    s.items = s.items[:len(s.items)-1]
    return top, nil
}

// উপরের আইটেম দেখা (বের না করে) - O(1)
func (s *Stack) Peek() (int, error) {
    if s.IsEmpty() {
        return 0, fmt.Errorf("Stack is empty!")
    }
    return s.items[len(s.items)-1], nil
}

func (s *Stack) IsEmpty() bool { return len(s.items) == 0 }

func (s *Stack) IsFull() bool {
    if s.maxSize == -1 { return false }
    return len(s.items) >= s.maxSize
}

func (s *Stack) Size() int { return len(s.items) }

func main() {
    s := NewStack(-1)
    s.Push(10)
    s.Push(20)
    s.Push(30)
    fmt.Printf("Stack: %v\n", s.items) // [10 20 30]
    
    val, _ := s.Pop()
    fmt.Printf("Pop: %d\n", val)        // 30
    val, _ = s.Peek()
    fmt.Printf("Peek: %d\n", val)       // 20
    fmt.Printf("Size: %d\n", s.Size())  // 2
}
```

</details>

### ৩. Linked List দিয়ে Implementation

<details>
<summary>🐍 Python</summary>

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

class LinkedStack:
    def __init__(self):
        self.top = None
        self._size = 0
    
    def push(self, data):
        """O(1) - নতুন node top এ যোগ হবে"""
        new_node = Node(data)
        new_node.next = self.top
        self.top = new_node
        self._size += 1
    
    def pop(self):
        """O(1) - top node রিমুভ"""
        if self.is_empty():
            raise IndexError("Stack is empty!")
        
        popped_data = self.top.data
        self.top = self.top.next
        self._size -= 1
        return popped_data
    
    def peek(self):
        if self.is_empty():
            raise IndexError("Stack is empty!")
        return self.top.data
    
    def is_empty(self):
        return self.top is None
    
    def size(self):
        return self._size
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
type Link = Option<Box<Node>>;

struct Node {
    data: i32,
    next: Link,
}

struct LinkedStack {
    top: Link,
    size: usize,
}

impl LinkedStack {
    fn new() -> Self {
        LinkedStack { top: None, size: 0 }
    }
    
    // O(1) - নতুন node top এ যোগ হবে
    fn push(&mut self, data: i32) {
        let new_node = Box::new(Node {
            data,
            next: self.top.take(),
        });
        self.top = Some(new_node);
        self.size += 1;
    }
    
    // O(1) - top node রিমুভ
    fn pop(&mut self) -> Result<i32, &'static str> {
        match self.top.take() {
            None => Err("Stack is empty!"),
            Some(node) => {
                self.top = node.next;
                self.size -= 1;
                Ok(node.data)
            }
        }
    }
    
    fn peek(&self) -> Result<i32, &'static str> {
        self.top.as_ref().map(|n| n.data).ok_or("Stack is empty!")
    }
    
    fn is_empty(&self) -> bool { self.top.is_none() }
    fn size(&self) -> usize { self.size }
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
type Node struct {
    data int
    next *Node
}

type LinkedStack struct {
    top  *Node
    size int
}

// O(1) - নতুন node top এ যোগ হবে
func (s *LinkedStack) Push(data int) {
    newNode := &Node{data: data, next: s.top}
    s.top = newNode
    s.size++
}

// O(1) - top node রিমুভ
func (s *LinkedStack) Pop() (int, error) {
    if s.IsEmpty() {
        return 0, fmt.Errorf("Stack is empty!")
    }
    poppedData := s.top.data
    s.top = s.top.next
    s.size--
    return poppedData, nil
}

func (s *LinkedStack) Peek() (int, error) {
    if s.IsEmpty() {
        return 0, fmt.Errorf("Stack is empty!")
    }
    return s.top.data, nil
}

func (s *LinkedStack) IsEmpty() bool { return s.top == nil }
func (s *LinkedStack) Size() int     { return s.size }
```

</details>

---

## 🔥 স্ট্যাকের গুরুত্বপূর্ণ অ্যাপ্লিকেশন

### ১. Balanced Parentheses Check

<details>
<summary>🐍 Python</summary>

```python
def is_balanced(expression):
    """Expression এর brackets balanced কিনা চেক করা
    Time: O(n), Space: O(n)
    Example: "{[()]}" → True, "{[(])}" → False"""
    stack = []
    bracket_map = {')': '(', '}': '{', ']': '['}
    
    for c in expression:
        if c in '({[':
            # Opening bracket - push
            stack.append(c)
        elif c in ')}]':
            # Closing bracket - match করছে কিনা চেক
            if not stack:
                return False
            if stack[-1] != bracket_map[c]:
                return False
            stack.pop()
    
    return len(stack) == 0  # সব match হলে stack খালি থাকবে

# Test
print(is_balanced("{[()]}"))  # True
print(is_balanced("{[(])}"))  # False
print(is_balanced("((()))"))  # True
print(is_balanced("((()"))    # False
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::HashMap;

// Expression এর brackets balanced কিনা চেক করা
// Time: O(n), Space: O(n)
fn is_balanced(expression: &str) -> bool {
    let mut stack = Vec::new();
    let bracket_map: HashMap<char, char> = 
        [(')', '('), ('}', '{'), (']', '[')].iter().cloned().collect();
    
    for c in expression.chars() {
        if c == '(' || c == '{' || c == '[' {
            stack.push(c); // Opening bracket - push
        } else if c == ')' || c == '}' || c == ']' {
            // Closing bracket - match করছে কিনা চেক
            if stack.is_empty() {
                return false;
            }
            if stack.last() != bracket_map.get(&c) {
                return false;
            }
            stack.pop();
        }
    }
    
    stack.is_empty() // সব match হলে stack খালি থাকবে
}

fn main() {
    println!("{}", is_balanced("{[()]}")); // true
    println!("{}", is_balanced("{[(])}")); // false
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// Expression এর brackets balanced কিনা চেক করা
// Time: O(n), Space: O(n)
func isBalanced(expression string) bool {
    stack := []rune{}
    bracketMap := map[rune]rune{')': '(', '}': '{', ']': '['}
    
    for _, c := range expression {
        if c == '(' || c == '{' || c == '[' {
            stack = append(stack, c) // Opening bracket - push
        } else if c == ')' || c == '}' || c == ']' {
            // Closing bracket - match করছে কিনা চেক
            if len(stack) == 0 {
                return false
            }
            if stack[len(stack)-1] != bracketMap[c] {
                return false
            }
            stack = stack[:len(stack)-1]
        }
    }
    
    return len(stack) == 0 // সব match হলে stack খালি থাকবে
}

func main() {
    fmt.Println(isBalanced("{[()]}")) // true
    fmt.Println(isBalanced("{[(])}")) // false
}
```

</details>

### ২. Infix to Postfix Conversion

<details>
<summary>🐍 Python</summary>

```python
# Infix থেকে Postfix এ রূপান্তর করা
# Infix: A + B, Postfix: A B +
# Time: O(n), Space: O(n)
def infix_to_postfix(expression):
    # অপারেটরের precedence নির্ধারণ
    precedence = {'+': 1, '-': 1, '*': 2, '/': 2, '^': 3}
    
    output = ""
    operator_stack = []
    
    for c in expression:
        # Operand হলে সরাসরি output এ যোগ
        if c.isalnum():
            output += c
        # Opening bracket স্ট্যাকে push
        elif c == '(':
            operator_stack.append(c)
        # Closing bracket - '(' পর্যন্ত সব pop
        elif c == ')':
            while operator_stack and operator_stack[-1] != '(':
                output += operator_stack.pop()
            operator_stack.pop()  # '(' বাদ দিচ্ছি
        # Operator - precedence অনুযায়ী pop করা
        else:
            while (operator_stack and 
                   operator_stack[-1] != '(' and
                   operator_stack[-1] in precedence and
                   precedence[operator_stack[-1]] >= precedence[c]):
                output += operator_stack.pop()
            operator_stack.append(c)
    
    # বাকি সব operators output এ যোগ
    while operator_stack:
        output += operator_stack.pop()
    
    return output

# Test
print(infix_to_postfix("A+B*C"))      # ABC*+
print(infix_to_postfix("(A+B)*C"))    # AB+C*
print(infix_to_postfix("A+B*C-D/E"))  # ABC*+DE/-
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::collections::HashMap;

// Infix থেকে Postfix এ রূপান্তর করা
// Infix: A + B, Postfix: A B +
// Time: O(n), Space: O(n)
fn infix_to_postfix(expression: &str) -> String {
    // অপারেটরের precedence নির্ধারণ
    let precedence: HashMap<char, i32> = 
        [('+', 1), ('-', 1), ('*', 2), ('/', 2), ('^', 3)]
        .iter().cloned().collect();
    
    let mut output = String::new();
    let mut operator_stack: Vec<char> = Vec::new();
    
    for c in expression.chars() {
        // Operand হলে সরাসরি output এ যোগ
        if c.is_alphanumeric() {
            output.push(c);
        }
        // Opening bracket স্ট্যাকে push
        else if c == '(' {
            operator_stack.push(c);
        }
        // Closing bracket - '(' পর্যন্ত সব pop
        else if c == ')' {
            while let Some(&top) = operator_stack.last() {
                if top == '(' { break; }
                output.push(operator_stack.pop().unwrap());
            }
            operator_stack.pop(); // '(' বাদ দিচ্ছি
        }
        // Operator - precedence অনুযায়ী pop করা
        else {
            while let Some(&top) = operator_stack.last() {
                if top == '(' { break; }
                if let Some(&top_prec) = precedence.get(&top) {
                    if let Some(&curr_prec) = precedence.get(&c) {
                        if top_prec >= curr_prec {
                            output.push(operator_stack.pop().unwrap());
                            continue;
                        }
                    }
                }
                break;
            }
            operator_stack.push(c);
        }
    }
    
    // বাকি সব operators output এ যোগ
    while let Some(op) = operator_stack.pop() {
        output.push(op);
    }
    
    output
}

fn main() {
    println!("{}", infix_to_postfix("A+B*C"));      // ABC*+
    println!("{}", infix_to_postfix("(A+B)*C"));    // AB+C*
    println!("{}", infix_to_postfix("A+B*C-D/E"));  // ABC*+DE/-
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
package main

import (
    "fmt"
    "unicode"
)

// Infix থেকে Postfix এ রূপান্তর করা
// Infix: A + B, Postfix: A B +
// Time: O(n), Space: O(n)
func infixToPostfix(expression string) string {
    // অপারেটরের precedence নির্ধারণ
    precedence := map[rune]int{'+': 1, '-': 1, '*': 2, '/': 2, '^': 3}
    
    output := ""
    operatorStack := []rune{}
    
    for _, c := range expression {
        // Operand হলে সরাসরি output এ যোগ
        if unicode.IsLetter(c) || unicode.IsDigit(c) {
            output += string(c)
        } else if c == '(' {
            // Opening bracket স্ট্যাকে push
            operatorStack = append(operatorStack, c)
        } else if c == ')' {
            // Closing bracket - '(' পর্যন্ত সব pop
            for len(operatorStack) > 0 && operatorStack[len(operatorStack)-1] != '(' {
                output += string(operatorStack[len(operatorStack)-1])
                operatorStack = operatorStack[:len(operatorStack)-1]
            }
            operatorStack = operatorStack[:len(operatorStack)-1] // '(' বাদ দিচ্ছি
        } else {
            // Operator - precedence অনুযায়ী pop করা
            for len(operatorStack) > 0 {
                top := operatorStack[len(operatorStack)-1]
                if top == '(' {
                    break
                }
                topPrec, topOk := precedence[top]
                currPrec, currOk := precedence[c]
                if topOk && currOk && topPrec >= currPrec {
                    output += string(top)
                    operatorStack = operatorStack[:len(operatorStack)-1]
                } else {
                    break
                }
            }
            operatorStack = append(operatorStack, c)
        }
    }
    
    // বাকি সব operators output এ যোগ
    for len(operatorStack) > 0 {
        output += string(operatorStack[len(operatorStack)-1])
        operatorStack = operatorStack[:len(operatorStack)-1]
    }
    
    return output
}

func main() {
    fmt.Println(infixToPostfix("A+B*C"))      // ABC*+
    fmt.Println(infixToPostfix("(A+B)*C"))    // AB+C*
    fmt.Println(infixToPostfix("A+B*C-D/E"))  // ABC*+DE/-
}
```

</details>

### ৩. Postfix Expression Evaluation

<details>
<summary>🐍 Python</summary>

```python
# Postfix expression এর মান বের করা
# Example: "23*5+" = (2*3)+5 = 11
# Time: O(n), Space: O(n)
def evaluate_postfix(expression):
    stack = []
    
    for c in expression:
        # সংখ্যা হলে স্ট্যাকে push
        if c.isdigit():
            stack.append(int(c))
        else:
            # Operator পেলে দুটি operand pop করবো
            b = stack.pop()  # দ্বিতীয় operand
            a = stack.pop()  # প্রথম operand
            
            # অপারেশন করে ফলাফল আবার push
            if c == '+':
                stack.append(a + b)
            elif c == '-':
                stack.append(a - b)
            elif c == '*':
                stack.append(a * b)
            elif c == '/':
                stack.append(int(a / b))  # integer division
            elif c == '^':
                stack.append(a ** b)
    
    return stack[-1]  # ফাইনাল রেজাল্ট

# Test
print(evaluate_postfix("23*5+"))   # 11 = (2*3)+5
print(evaluate_postfix("234*+"))   # 14 = 2+(3*4)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// Postfix expression এর মান বের করা
// Example: "23*5+" = (2*3)+5 = 11
// Time: O(n), Space: O(n)
fn evaluate_postfix(expression: &str) -> i32 {
    let mut stack: Vec<i32> = Vec::new();
    
    for c in expression.chars() {
        // সংখ্যা হলে স্ট্যাকে push
        if c.is_digit(10) {
            stack.push(c.to_digit(10).unwrap() as i32);
        } else {
            // Operator পেলে দুটি operand pop করবো
            let b = stack.pop().unwrap();  // দ্বিতীয় operand
            let a = stack.pop().unwrap();  // প্রথম operand
            
            // অপারেশন করে ফলাফল আবার push
            let result = match c {
                '+' => a + b,
                '-' => a - b,
                '*' => a * b,
                '/' => a / b,
                '^' => a.pow(b as u32),
                _ => panic!("Unknown operator"),
            };
            stack.push(result);
        }
    }
    
    *stack.last().unwrap()  // ফাইনাল রেজাল্ট
}

fn main() {
    println!("{}", evaluate_postfix("23*5+"));   // 11 = (2*3)+5
    println!("{}", evaluate_postfix("234*+"));   // 14 = 2+(3*4)
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
package main

import (
    "fmt"
    "math"
    "unicode"
)

// Postfix expression এর মান বের করা
// Example: "23*5+" = (2*3)+5 = 11
// Time: O(n), Space: O(n)
func evaluatePostfix(expression string) int {
    stack := []int{}
    
    for _, c := range expression {
        // সংখ্যা হলে স্ট্যাকে push
        if unicode.IsDigit(c) {
            stack = append(stack, int(c-'0'))
        } else {
            // Operator পেলে দুটি operand pop করবো
            b := stack[len(stack)-1]  // দ্বিতীয় operand
            stack = stack[:len(stack)-1]
            a := stack[len(stack)-1]  // প্রথম operand
            stack = stack[:len(stack)-1]
            
            // অপারেশন করে ফলাফল আবার push
            var result int
            switch c {
            case '+':
                result = a + b
            case '-':
                result = a - b
            case '*':
                result = a * b
            case '/':
                result = a / b
            case '^':
                result = int(math.Pow(float64(a), float64(b)))
            }
            stack = append(stack, result)
        }
    }
    
    return stack[len(stack)-1]  // ফাইনাল রেজাল্ট
}

func main() {
    fmt.Println(evaluatePostfix("23*5+"))   // 11 = (2*3)+5
    fmt.Println(evaluatePostfix("234*+"))   // 14 = 2+(3*4)
}
```

</details>

### ৪. Next Greater Element

<details>
<summary>🐍 Python</summary>

```python
# প্রতিটি element এর পরের প্রথম বড় element খুঁজে বের করা
# Monotonic Stack ব্যবহার করে O(n) এ সমাধান
# Example: [4, 5, 2, 25] → Output: [5, 25, 25, -1]
def next_greater_element(arr):
    n = len(arr)
    result = [-1] * n  # ডিফল্ট -1 (বড় কিছু নেই)
    stack = []  # indices রাখবো
    
    for i in range(n):
        # current element যদি stack এর top এর চেয়ে বড় হয়
        while stack and arr[i] > arr[stack[-1]]:
            idx = stack.pop()
            result[idx] = arr[i]  # এই element ই NGE
        
        stack.append(i)  # current index push
    
    return result

# Test
print(next_greater_element([4, 5, 2, 25]))   # [5, 25, 25, -1]
print(next_greater_element([13, 7, 6, 12]))  # [-1, 12, 12, -1]
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// প্রতিটি element এর পরের প্রথম বড় element খুঁজে বের করা
// Monotonic Stack ব্যবহার করে O(n) এ সমাধান
// Example: [4, 5, 2, 25] → Output: [5, 25, 25, -1]
fn next_greater_element(arr: &[i32]) -> Vec<i32> {
    let n = arr.len();
    let mut result = vec![-1; n];  // ডিফল্ট -1 (বড় কিছু নেই)
    let mut stack: Vec<usize> = Vec::new();  // indices রাখবো
    
    for i in 0..n {
        // current element যদি stack এর top এর চেয়ে বড় হয়
        while !stack.is_empty() && arr[i] > arr[*stack.last().unwrap()] {
            let idx = stack.pop().unwrap();
            result[idx] = arr[i];  // এই element ই NGE
        }
        
        stack.push(i);  // current index push
    }
    
    result
}

fn main() {
    println!("{:?}", next_greater_element(&[4, 5, 2, 25]));   // [5, 25, 25, -1]
    println!("{:?}", next_greater_element(&[13, 7, 6, 12]));  // [-1, 12, 12, -1]
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
package main

import "fmt"

// প্রতিটি element এর পরের প্রথম বড় element খুঁজে বের করা
// Monotonic Stack ব্যবহার করে O(n) এ সমাধান
// Example: [4, 5, 2, 25] → Output: [5, 25, 25, -1]
func nextGreaterElement(arr []int) []int {
    n := len(arr)
    result := make([]int, n)
    for i := range result {
        result[i] = -1  // ডিফল্ট -1 (বড় কিছু নেই)
    }
    stack := []int{}  // indices রাখবো
    
    for i := 0; i < n; i++ {
        // current element যদি stack এর top এর চেয়ে বড় হয়
        for len(stack) > 0 && arr[i] > arr[stack[len(stack)-1]] {
            idx := stack[len(stack)-1]
            stack = stack[:len(stack)-1]
            result[idx] = arr[i]  // এই element ই NGE
        }
        
        stack = append(stack, i)  // current index push
    }
    
    return result
}

func main() {
    fmt.Println(nextGreaterElement([]int{4, 5, 2, 25}))   // [5 25 25 -1]
    fmt.Println(nextGreaterElement([]int{13, 7, 6, 12}))  // [-1 12 12 -1]
}
```

</details>

### ৫. Min Stack (O(1) এ minimum পাওয়া)

<details>
<summary>🐍 Python</summary>

```python
# Push, Pop, GetMin সব O(1) এ করা যায়
# দুইটা stack ব্যবহার করে minimum track করা হয়
class MinStack:
    def __init__(self):
        self.stack = []       # মূল স্ট্যাক
        self.min_stack = []   # minimum track করার জন্য
    
    def push(self, val):
        """O(1) - element push করা"""
        self.stack.append(val)
        # min_stack এ current minimum রাখছি
        if not self.min_stack or val <= self.min_stack[-1]:
            self.min_stack.append(val)
    
    def pop(self):
        """O(1) - element pop করা"""
        if self.stack:
            popped = self.stack.pop()
            # যদি popped element minimum হয়, min_stack থেকেও বের করি
            if popped == self.min_stack[-1]:
                self.min_stack.pop()
    
    def top(self):
        """O(1) - top element দেখা"""
        return self.stack[-1] if self.stack else -1
    
    def get_min(self):
        """O(1) - minimum element পাওয়া"""
        return self.min_stack[-1] if self.min_stack else -1

# Test
ms = MinStack()
ms.push(5)
ms.push(2)
ms.push(7)
print(f"Min: {ms.get_min()}")  # 2
ms.pop()
ms.pop()
print(f"Min: {ms.get_min()}")  # 5
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// Push, Pop, GetMin সব O(1) এ করা যায়
// দুইটা stack ব্যবহার করে minimum track করা হয়
struct MinStack {
    stack: Vec<i32>,      // মূল স্ট্যাক
    min_stack: Vec<i32>,  // minimum track করার জন্য
}

impl MinStack {
    fn new() -> Self {
        MinStack {
            stack: Vec::new(),
            min_stack: Vec::new(),
        }
    }
    
    // O(1) - element push করা
    fn push(&mut self, val: i32) {
        self.stack.push(val);
        // min_stack এ current minimum রাখছি
        if self.min_stack.is_empty() || val <= *self.min_stack.last().unwrap() {
            self.min_stack.push(val);
        }
    }
    
    // O(1) - element pop করা
    fn pop(&mut self) {
        if let Some(popped) = self.stack.pop() {
            // যদি popped element minimum হয়, min_stack থেকেও বের করি
            if Some(&popped) == self.min_stack.last() {
                self.min_stack.pop();
            }
        }
    }
    
    // O(1) - top element দেখা
    fn top(&self) -> i32 {
        *self.stack.last().unwrap_or(&-1)
    }
    
    // O(1) - minimum element পাওয়া
    fn get_min(&self) -> i32 {
        *self.min_stack.last().unwrap_or(&-1)
    }
}

fn main() {
    let mut ms = MinStack::new();
    ms.push(5);
    ms.push(2);
    ms.push(7);
    println!("Min: {}", ms.get_min());  // 2
    ms.pop();
    ms.pop();
    println!("Min: {}", ms.get_min());  // 5
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
package main

import "fmt"

// Push, Pop, GetMin সব O(1) এ করা যায়
// দুইটা stack ব্যবহার করে minimum track করা হয়
type MinStack struct {
    stack    []int  // মূল স্ট্যাক
    minStack []int  // minimum track করার জন্য
}

func NewMinStack() *MinStack {
    return &MinStack{
        stack:    []int{},
        minStack: []int{},
    }
}

// O(1) - element push করা
func (ms *MinStack) Push(val int) {
    ms.stack = append(ms.stack, val)
    // minStack এ current minimum রাখছি
    if len(ms.minStack) == 0 || val <= ms.minStack[len(ms.minStack)-1] {
        ms.minStack = append(ms.minStack, val)
    }
}

// O(1) - element pop করা
func (ms *MinStack) Pop() {
    if len(ms.stack) > 0 {
        popped := ms.stack[len(ms.stack)-1]
        ms.stack = ms.stack[:len(ms.stack)-1]
        // যদি popped element minimum হয়, minStack থেকেও বের করি
        if popped == ms.minStack[len(ms.minStack)-1] {
            ms.minStack = ms.minStack[:len(ms.minStack)-1]
        }
    }
}

// O(1) - top element দেখা
func (ms *MinStack) Top() int {
    if len(ms.stack) == 0 {
        return -1
    }
    return ms.stack[len(ms.stack)-1]
}

// O(1) - minimum element পাওয়া
func (ms *MinStack) GetMin() int {
    if len(ms.minStack) == 0 {
        return -1
    }
    return ms.minStack[len(ms.minStack)-1]
}

func main() {
    ms := NewMinStack()
    ms.Push(5)
    ms.Push(2)
    ms.Push(7)
    fmt.Printf("Min: %d\n", ms.GetMin())  // 2
    ms.Pop()
    ms.Pop()
    fmt.Printf("Min: %d\n", ms.GetMin())  // 5
}
```

</details>

---

## 🌟 রিয়েল-লাইফ ব্যবহার
- 🔙 **Browser Back Button** - visited pages stack এ থাকে
- ↩️ **Undo/Redo** - actions stack এ সংরক্ষিত
- 📞 **Function Call Stack** - recursion এ ব্যবহৃত
- 🧮 **Expression Evaluation** - calculator এ
- 🗺️ **Backtracking Algorithms** - maze solving, N-Queens
- 📝 **Syntax Parsing** - compilers এ bracket matching

---

## 📝 প্র্যাকটিস প্রবলেম

| # | প্রবলেম | ডিফিকাল্টি | টপিক |
|---|---------|-----------|------|
| 1 | [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) | Easy | Bracket Matching |
| 2 | [Min Stack](https://leetcode.com/problems/min-stack/) | Medium | Design |
| 3 | [Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/) | Medium | Postfix |
| 4 | [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) | Medium | Monotonic Stack |
| 5 | [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/) | Hard | Monotonic Stack |
| 6 | [Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/) | Hard | Two Pointers/Stack |

---

## 🎯 ইন্টারভিউ টিপস
- 🔄 **LIFO মনে রাখুন:** Last In, First Out
- 📦 **Monotonic Stack:** Next Greater/Smaller Element প্রবলেমে
- 🧮 **Expression Problems:** Infix/Postfix conversion
- ✅ **Edge Cases:** Empty stack, single element
