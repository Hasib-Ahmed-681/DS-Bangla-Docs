# 🔗 লিংকড লিস্ট (Linked List)

## 🤔 এটা কি?
লিংকড লিস্ট হলো নোড (Node) এর একটি চেইন। প্রতিটি নোডে দুটি জিনিস থাকে:
1. **Data:** আসল তথ্য
2. **Next:** পরের নোডের মেমোরি অ্যাড্রেস (পয়েন্টার)

অ্যারের মতো এটি মেমোরিতে পাশাপাশি থাকে না, বরং যেকোনো জায়গায় থাকতে পারে।

## 🎯 কেন লিংকড লিস্ট ব্যবহার করবো?
- ✅ Dynamic Size - রানটাইমে সাইজ বাড়ানো/কমানো যায়
- ✅ Efficient Insertion/Deletion - O(1) এ শুরুতে/মাঝে ইনসার্ট
- ✅ No Memory Waste - দরকার মতো মেমোরি নেয়
- ❌ No Random Access - ইনডেক্স দিয়ে সরাসরি অ্যাক্সেস নেই

---

## 🆚 অ্যারে vs লিংকড লিস্ট

| বৈশিষ্ট্য | অ্যারে | লিংকড লিস্ট |
|---|---|---|
| মেমোরি লেআউট | Contiguous | Scattered |
| সাইজ | Fixed (সাধারণত) | Dynamic |
| Random Access | O(1) ✅ | O(n) ❌ |
| Insert at Start | O(n) | O(1) ✅ |
| Insert at End | O(1) amortized | O(n) বা O(1) with tail |
| Insert at Middle | O(n) | O(1) if position known |
| Memory Overhead | Low | High (pointer storage) |
| Cache Performance | Better | Worse |

---

## 📊 লিংকড লিস্টের প্রকারভেদ

### ১. Singly Linked List
```
[Data|Next] → [Data|Next] → [Data|Next] → NULL
   Head                         Tail
```

### ২. Doubly Linked List
```
NULL ← [Prev|Data|Next] ↔ [Prev|Data|Next] ↔ [Prev|Data|Next] → NULL
              Head                                  Tail
```

### ৩. Circular Linked List
```
[Data|Next] → [Data|Next] → [Data|Next] ─┐
     ↑                                    │
     └────────────────────────────────────┘
```

---

## 💻 Singly Linked List Implementation

<details>
<summary>🐍 Python</summary>

```python
class Node:
    """নোড ক্লাস - ডাটা ও পরের নোডের রেফারেন্স রাখে"""
    def __init__(self, data):
        self.data = data
        self.next = None

class SinglyLinkedList:
    def __init__(self):
        self.head = None
        self.size = 0
    
    # ========== INSERT OPERATIONS ==========
    
    def insert_at_beginning(self, data):
        """শুরুতে নোড যোগ করা - Time: O(1)"""
        new_node = Node(data)
        new_node.next = self.head
        self.head = new_node
        self.size += 1
    
    def insert_at_end(self, data):
        """শেষে নোড যোগ করা - Time: O(n)"""
        new_node = Node(data)
        if not self.head:
            self.head = new_node
        else:
            current = self.head
            while current.next:
                current = current.next
            current.next = new_node
        self.size += 1
    
    def insert_at_position(self, data, position):
        """নির্দিষ্ট পজিশনে নোড যোগ করা - Time: O(n)"""
        if position < 0 or position > self.size:
            raise IndexError("Position out of range")
        
        if position == 0:
            self.insert_at_beginning(data)
            return
        
        new_node = Node(data)
        current = self.head
        for _ in range(position - 1):
            current = current.next
        
        new_node.next = current.next
        current.next = new_node
        self.size += 1
    
    # ========== DELETE OPERATIONS ==========
    
    def delete_at_beginning(self):
        """শুরু থেকে নোড মুছে ফেলা - Time: O(1)"""
        if not self.head:
            raise RuntimeError("List is empty")
        
        deleted_data = self.head.data
        self.head = self.head.next
        self.size -= 1
        return deleted_data
    
    def delete_at_end(self):
        """শেষ থেকে নোড মুছে ফেলা - Time: O(n)"""
        if not self.head:
            raise RuntimeError("List is empty")
        
        if not self.head.next:
            deleted_data = self.head.data
            self.head = None
            self.size -= 1
            return deleted_data
        
        current = self.head
        while current.next.next:
            current = current.next
        
        deleted_data = current.next.data
        current.next = None
        self.size -= 1
        return deleted_data
    
    def delete_by_value(self, value):
        """নির্দিষ্ট ভ্যালু মুছে ফেলা - Time: O(n)"""
        if not self.head:
            return False
        
        if self.head.data == value:
            self.head = self.head.next
            self.size -= 1
            return True
        
        current = self.head
        while current.next:
            if current.next.data == value:
                current.next = current.next.next
                self.size -= 1
                return True
            current = current.next
        
        return False
    
    # ========== SEARCH & UTILITY ==========
    
    def search(self, value):
        """ভ্যালু খোঁজা - Time: O(n)"""
        current = self.head
        index = 0
        while current:
            if current.data == value:
                return index
            current = current.next
            index += 1
        return -1
    
    def reverse(self):
        """লিস্ট উল্টানো - Time: O(n), Space: O(1)"""
        prev = None
        current = self.head
        while current:
            next_node = current.next
            current.next = prev
            prev = current
            current = next_node
        self.head = prev
    
    def print_list(self):
        """লিস্ট প্রিন্ট করা"""
        current = self.head
        while current:
            print(current.data, end=" -> " if current.next else " -> None\n")
            current = current.next

# ========== ব্যবহার ==========
ll = SinglyLinkedList()
ll.insert_at_end(10)
ll.insert_at_end(20)
ll.insert_at_end(30)
ll.insert_at_beginning(5)
ll.insert_at_position(15, 2)

print("Original List:")
ll.print_list()  # 5 -> 10 -> 15 -> 20 -> 30 -> None

print(f"\nIndex of 15: {ll.search(15)}")  # 2

ll.delete_by_value(15)
print("\nAfter deleting 15:")
ll.print_list()  # 5 -> 10 -> 20 -> 30 -> None

ll.reverse()
print("\nAfter reversing:")
ll.print_list()  # 30 -> 20 -> 10 -> 5 -> None
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::cell::RefCell;
use std::rc::Rc;

type Link = Option<Rc<RefCell<Node>>>;

struct Node {
    data: i32,
    next: Link,
}

struct SinglyLinkedList {
    head: Link,
    size: usize,
}

impl SinglyLinkedList {
    fn new() -> Self {
        SinglyLinkedList { head: None, size: 0 }
    }
    
    // শুরুতে নোড যোগ করা - Time: O(1)
    fn insert_at_beginning(&mut self, data: i32) {
        let new_node = Rc::new(RefCell::new(Node {
            data,
            next: self.head.take(),
        }));
        self.head = Some(new_node);
        self.size += 1;
    }
    
    // শেষে নোড যোগ করা - Time: O(n)
    fn insert_at_end(&mut self, data: i32) {
        let new_node = Rc::new(RefCell::new(Node { data, next: None }));
        
        match self.head.clone() {
            None => self.head = Some(new_node),
            Some(head) => {
                let mut current = head;
                loop {
                    let next = current.borrow().next.clone();
                    match next {
                        None => {
                            current.borrow_mut().next = Some(new_node);
                            break;
                        }
                        Some(n) => current = n,
                    }
                }
            }
        }
        self.size += 1;
    }
    
    // ভ্যালু খোঁজা - Time: O(n)
    fn search(&self, value: i32) -> i32 {
        let mut current = self.head.clone();
        let mut index = 0;
        
        while let Some(node) = current {
            if node.borrow().data == value {
                return index;
            }
            current = node.borrow().next.clone();
            index += 1;
        }
        -1
    }
    
    // লিস্ট প্রিন্ট করা
    fn print_list(&self) {
        let mut current = self.head.clone();
        while let Some(node) = current {
            print!("{}", node.borrow().data);
            current = node.borrow().next.clone();
            if current.is_some() {
                print!(" -> ");
            }
        }
        println!(" -> None");
    }
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
package main

import "fmt"

type Node struct {
    data int
    next *Node
}

type SinglyLinkedList struct {
    head *Node
    size int
}

// শুরুতে নোড যোগ করা - Time: O(1)
func (ll *SinglyLinkedList) InsertAtBeginning(data int) {
    newNode := &Node{data: data, next: ll.head}
    ll.head = newNode
    ll.size++
}

// শেষে নোড যোগ করা - Time: O(n)
func (ll *SinglyLinkedList) InsertAtEnd(data int) {
    newNode := &Node{data: data}
    if ll.head == nil {
        ll.head = newNode
    } else {
        current := ll.head
        for current.next != nil {
            current = current.next
        }
        current.next = newNode
    }
    ll.size++
}

// নির্দিষ্ট ভ্যালু মুছে ফেলা - Time: O(n)
func (ll *SinglyLinkedList) DeleteByValue(value int) bool {
    if ll.head == nil {
        return false
    }
    if ll.head.data == value {
        ll.head = ll.head.next
        ll.size--
        return true
    }
    current := ll.head
    for current.next != nil {
        if current.next.data == value {
            current.next = current.next.next
            ll.size--
            return true
        }
        current = current.next
    }
    return false
}

// ভ্যালু খোঁজা - Time: O(n)
func (ll *SinglyLinkedList) Search(value int) int {
    current := ll.head
    index := 0
    for current != nil {
        if current.data == value {
            return index
        }
        current = current.next
        index++
    }
    return -1
}

// লিস্ট উল্টানো - Time: O(n), Space: O(1)
func (ll *SinglyLinkedList) Reverse() {
    var prev *Node = nil
    current := ll.head
    for current != nil {
        nextNode := current.next
        current.next = prev
        prev = current
        current = nextNode
    }
    ll.head = prev
}

// লিস্ট প্রিন্ট করা
func (ll *SinglyLinkedList) PrintList() {
    current := ll.head
    for current != nil {
        if current.next != nil {
            fmt.Printf("%d -> ", current.data)
        } else {
            fmt.Printf("%d -> nil\n", current.data)
        }
        current = current.next
    }
}

func main() {
    ll := &SinglyLinkedList{}
    ll.InsertAtEnd(10)
    ll.InsertAtEnd(20)
    ll.InsertAtEnd(30)
    ll.InsertAtBeginning(5)
    
    fmt.Println("Original List:")
    ll.PrintList()  // 5 -> 10 -> 20 -> 30 -> nil
    
    ll.Reverse()
    fmt.Println("\nAfter reversing:")
    ll.PrintList()  // 30 -> 20 -> 10 -> 5 -> nil
}
```

</details>

---

## 💻 Doubly Linked List Implementation

<details>
<summary>🐍 Python</summary>

```python
class DoublyNode:
    """ডবলি নোড - prev ও next দুটি পয়েন্টার আছে"""
    def __init__(self, data):
        self.data = data
        self.prev = None
        self.next = None

class DoublyLinkedList:
    def __init__(self):
        self.head = None
        self.tail = None
        self.size = 0
    
    def insert_at_end(self, data):
        """Time: O(1) - Tail pointer আছে"""
        new_node = DoublyNode(data)
        
        if not self.head:
            self.head = self.tail = new_node
        else:
            new_node.prev = self.tail
            self.tail.next = new_node
            self.tail = new_node
        self.size += 1
    
    def insert_at_beginning(self, data):
        """Time: O(1)"""
        new_node = DoublyNode(data)
        
        if not self.head:
            self.head = self.tail = new_node
        else:
            new_node.next = self.head
            self.head.prev = new_node
            self.head = new_node
        self.size += 1
    
    def delete_at_end(self):
        """Time: O(1) - Tail pointer আছে"""
        if not self.tail:
            raise RuntimeError("List is empty")
        
        deleted_data = self.tail.data
        
        if self.head == self.tail:
            self.head = self.tail = None
        else:
            self.tail = self.tail.prev
            self.tail.next = None
        
        self.size -= 1
        return deleted_data
    
    def print_forward(self):
        """সামনে থেকে পেছনে"""
        print("Forward:", end=" ")
        current = self.head
        while current:
            print(current.data, end=" <-> " if current.next else "\n")
            current = current.next
    
    def print_backward(self):
        """পেছন থেকে সামনে"""
        print("Backward:", end=" ")
        current = self.tail
        while current:
            print(current.data, end=" <-> " if current.prev else "\n")
            current = current.prev

# ব্যবহার
dll = DoublyLinkedList()
dll.insert_at_end(10)
dll.insert_at_end(20)
dll.insert_at_beginning(5)

dll.print_forward()   # Forward: 5 <-> 10 <-> 20
dll.print_backward()  # Backward: 20 <-> 10 <-> 5
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::cell::RefCell;
use std::rc::Rc;

type Link = Option<Rc<RefCell<DoublyNode>>>;

struct DoublyNode {
    data: i32,
    prev: Link,
    next: Link,
}

struct DoublyLinkedList {
    head: Link,
    tail: Link,
    size: usize,
}

impl DoublyLinkedList {
    fn new() -> Self {
        DoublyLinkedList { head: None, tail: None, size: 0 }
    }
    
    // Time: O(1) - Tail pointer আছে
    fn insert_at_end(&mut self, data: i32) {
        let new_node = Rc::new(RefCell::new(DoublyNode {
            data,
            prev: self.tail.clone(),
            next: None,
        }));
        
        match self.tail.take() {
            None => {
                self.head = Some(new_node.clone());
                self.tail = Some(new_node);
            }
            Some(old_tail) => {
                old_tail.borrow_mut().next = Some(new_node.clone());
                self.tail = Some(new_node);
            }
        }
        self.size += 1;
    }
    
    // সামনে থেকে পেছনে
    fn print_forward(&self) {
        print!("Forward: ");
        let mut current = self.head.clone();
        while let Some(node) = current {
            print!("{}", node.borrow().data);
            current = node.borrow().next.clone();
            if current.is_some() { print!(" <-> "); }
        }
        println!();
    }
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
type DoublyNode struct {
    data int
    prev *DoublyNode
    next *DoublyNode
}

type DoublyLinkedList struct {
    head *DoublyNode
    tail *DoublyNode
    size int
}

// Time: O(1) - Tail pointer আছে
func (dll *DoublyLinkedList) InsertAtEnd(data int) {
    newNode := &DoublyNode{data: data}
    
    if dll.head == nil {
        dll.head = newNode
        dll.tail = newNode
    } else {
        newNode.prev = dll.tail
        dll.tail.next = newNode
        dll.tail = newNode
    }
    dll.size++
}

// Time: O(1)
func (dll *DoublyLinkedList) InsertAtBeginning(data int) {
    newNode := &DoublyNode{data: data}
    
    if dll.head == nil {
        dll.head = newNode
        dll.tail = newNode
    } else {
        newNode.next = dll.head
        dll.head.prev = newNode
        dll.head = newNode
    }
    dll.size++
}

// সামনে থেকে পেছনে
func (dll *DoublyLinkedList) PrintForward() {
    fmt.Print("Forward: ")
    current := dll.head
    for current != nil {
        fmt.Print(current.data)
        if current.next != nil {
            fmt.Print(" <-> ")
        }
        current = current.next
    }
    fmt.Println()
}

// পেছন থেকে সামনে
func (dll *DoublyLinkedList) PrintBackward() {
    fmt.Print("Backward: ")
    current := dll.tail
    for current != nil {
        fmt.Print(current.data)
        if current.prev != nil {
            fmt.Print(" <-> ")
        }
        current = current.prev
    }
    fmt.Println()
}

func main() {
    dll := &DoublyLinkedList{}
    dll.InsertAtEnd(10)
    dll.InsertAtEnd(20)
    dll.InsertAtBeginning(5)
    
    dll.PrintForward()   // Forward: 5 <-> 10 <-> 20
    dll.PrintBackward()  // Backward: 20 <-> 10 <-> 5
}
```

</details>

---

## 🔥 গুরুত্বপূর্ণ লিংকড লিস্ট সমস্যা

### ১. Cycle Detection (Floyd's Algorithm)

<details>
<summary>🐍 Python</summary>

```python
def has_cycle(head):
    """Tortoise and Hare Algorithm
    Time: O(n), Space: O(1)"""
    if not head or not head.next:
        return False
    
    slow = head  # এক ধাপ করে এগোবে
    fast = head  # দুই ধাপ করে এগোবে
    
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        
        if slow == fast:
            return True  # Cycle আছে
    
    return False  # Cycle নেই
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// Tortoise and Hare Algorithm
// Time: O(n), Space: O(1)
fn has_cycle(head: &Link) -> bool {
    let mut slow = head.clone();
    let mut fast = head.clone();
    
    while let Some(f) = fast.clone() {
        let f_borrow = f.borrow();
        if let Some(next) = &f_borrow.next {
            slow = slow.and_then(|n| n.borrow().next.clone()); // এক ধাপ
            fast = next.borrow().next.clone(); // দুই ধাপ
            
            if let (Some(s), Some(f)) = (&slow, &fast) {
                if Rc::ptr_eq(s, f) {
                    return true; // Cycle আছে
                }
            }
        } else {
            break;
        }
    }
    false // Cycle নেই
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// Tortoise and Hare Algorithm
// Time: O(n), Space: O(1)
func hasCycle(head *Node) bool {
    if head == nil || head.next == nil {
        return false
    }
    
    slow := head // এক ধাপ করে এগোবে
    fast := head // দুই ধাপ করে এগোবে
    
    for fast != nil && fast.next != nil {
        slow = slow.next
        fast = fast.next.next
        
        if slow == fast {
            return true // Cycle আছে
        }
    }
    
    return false // Cycle নেই
}
```

</details>

### ২. Find Middle Element

<details>
<summary>🐍 Python</summary>

```python
def find_middle(head):
    """Slow pointer মিডলে থামবে
    Time: O(n), Space: O(1)"""
    slow = head
    fast = head
    
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    
    return slow.data
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// Slow pointer মিডলে থামবে
// Time: O(n), Space: O(1)
fn find_middle(head: &Link) -> Option<i32> {
    let mut slow = head.clone();
    let mut fast = head.clone();
    
    while let Some(f) = fast.clone() {
        if let Some(next) = f.borrow().next.clone() {
            slow = slow.and_then(|n| n.borrow().next.clone());
            fast = next.borrow().next.clone();
        } else {
            break;
        }
    }
    
    slow.map(|n| n.borrow().data)
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// Slow pointer মিডলে থামবে
// Time: O(n), Space: O(1)
func findMiddle(head *Node) int {
    slow := head
    fast := head
    
    for fast != nil && fast.next != nil {
        slow = slow.next
        fast = fast.next.next
    }
    
    return slow.data
}
```

</details>

### ৩. Merge Two Sorted Lists

<details>
<summary>🐍 Python</summary>

```python
def merge_sorted_lists(l1, l2):
    """দুটি সর্টেড লিস্ট মার্জ করা
    Time: O(n + m), Space: O(1)"""
    dummy = Node(0)  # ডামি নোড - edge cases সহজ করে
    current = dummy
    
    while l1 and l2:
        if l1.data <= l2.data:
            current.next = l1
            l1 = l1.next
        else:
            current.next = l2
            l2 = l2.next
        current = current.next
    
    # বাকি থাকলে যোগ করা
    current.next = l1 if l1 else l2
    
    return dummy.next
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// দুটি সর্টেড লিস্ট মার্জ করা
// Time: O(n + m), Space: O(1)
fn merge_sorted_lists(mut l1: Link, mut l2: Link) -> Link {
    let mut dummy = Box::new(Node { data: 0, next: None });
    let mut current = &mut dummy;
    
    while l1.is_some() && l2.is_some() {
        let l1_data = l1.as_ref().unwrap().borrow().data;
        let l2_data = l2.as_ref().unwrap().borrow().data;
        
        if l1_data <= l2_data {
            current.next = l1.take();
            l1 = current.next.as_ref().and_then(|n| n.borrow().next.clone());
        } else {
            current.next = l2.take();
            l2 = current.next.as_ref().and_then(|n| n.borrow().next.clone());
        }
        current = current.next.as_mut().map(|n| n.borrow_mut()).unwrap();
    }
    
    // বাকি থাকলে যোগ করা
    current.next = if l1.is_some() { l1 } else { l2 };
    
    dummy.next
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// দুটি সর্টেড লিস্ট মার্জ করা
// Time: O(n + m), Space: O(1)
func mergeSortedLists(l1, l2 *Node) *Node {
    dummy := &Node{data: 0} // ডামি নোড - edge cases সহজ করে
    current := dummy
    
    for l1 != nil && l2 != nil {
        if l1.data <= l2.data {
            current.next = l1
            l1 = l1.next
        } else {
            current.next = l2
            l2 = l2.next
        }
        current = current.next
    }
    
    // বাকি থাকলে যোগ করা
    if l1 != nil {
        current.next = l1
    } else {
        current.next = l2
    }
    
    return dummy.next
}
```

</details>

---

## 🌟 রিয়েল-লাইফ ব্যবহার
- 🔙 Browser History (Back/Forward)
- ♻️ Undo/Redo in Applications
- 🎵 Music Playlist (Previous/Next Song)
- 📝 LRU Cache Implementation
- ➕ Polynomial Addition
- 🔢 Big Integer Arithmetic

---

## 📝 প্র্যাকটিস প্রবলেম

| # | প্রবলেম | ডিফিকাল্টি | টপিক |
|---|---------|-----------|------|
| 1 | [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) | Easy | Basic |
| 2 | [Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) | Easy | Two Pointers |
| 3 | [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) | Easy | Merge |
| 4 | [Remove Nth Node From End](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) | Medium | Two Pointers |
| 5 | [Palindrome Linked List](https://leetcode.com/problems/palindrome-linked-list/) | Medium | Fast/Slow |
| 6 | [Add Two Numbers](https://leetcode.com/problems/add-two-numbers/) | Medium | Math |
| 7 | [LRU Cache](https://leetcode.com/problems/lru-cache/) | Medium | Design |

---

## 🎯 ইন্টারভিউ টিপস
- 🐢🐇 **Two Pointer (Fast/Slow):** Cycle detection, middle finding
- 📍 **Dummy Node:** Edge cases সহজ করে
- 🔄 **In-place Reversal:** Space O(1) এ করতে পারলে ভালো
- ✅ **Edge Cases:** Empty list, single node, two nodes
