# 🚶‍♂️ কিউ (Queue)

## 🤔 এটা কি?
কিউ হলো **FIFO (First In First Out)** ডাটা স্ট্রাকচার। অর্থাৎ, **যেটা সবার আগে ঢুকবে, সেটা সবার আগে বের হবে।**

### 📦 বাস্তব উদাহরণ:
- 🎫 **টিকিট কাউন্টারের লাইন** - আগে এলে আগে সেবা
- 🖨️ **Printer Queue** - আগের ডকুমেন্ট আগে প্রিন্ট
- 📞 **Call Center** - আগে call করলে আগে উত্তর
- 🚗 **Traffic Management** - আগের গাড়ি আগে যাবে

---

## ✅ প্রধান অপারেশন ও কমপ্লেক্সিটি

| অপারেশন | বিবরণ | Time Complexity |
|---------|-------|-----------------|
| **Enqueue** | পেছনে ডাটা যোগ করা | O(1) |
| **Dequeue** | সামনে থেকে ডাটা বের করা | O(1) |
| **Front/Peek** | সামনের ডাটা দেখা | O(1) |
| **Rear** | পেছনের ডাটা দেখা | O(1) |
| **isEmpty** | কিউ খালি কিনা | O(1) |
| **isFull** | কিউ পূর্ণ কিনা | O(1) |

```
        FRONT                              REAR
          ↓                                  ↓
    ┌─────┬─────┬─────┬─────┬─────┬─────┬─────┐
    │  1  │  2  │  3  │  4  │  5  │  6  │  7  │
    └─────┴─────┴─────┴─────┴─────┴─────┴─────┘
          ↑                                  ↑
       Dequeue                            Enqueue
       (বের হয়)                          (ঢোকে)
```

---

## 💻 Queue Implementation

### ১. Basic Queue Operations

<details>
<summary>🐍 Python</summary>

```python
# কিউ এর বেসিক অপারেশন - collections.deque ব্যবহার করা হচ্ছে
from collections import deque

q = deque()

# Enqueue - পেছনে যোগ করা
q.append("Person 1")
q.append("Person 2")
q.append("Person 3")
# Queue: Person 1, Person 2, Person 3 (front to back)

# Dequeue - সামনে থেকে বের করা
first = q.popleft()
print(f"Left: {first}")  # Person 1 (FIFO)
# Queue now: Person 2, Person 3

# Peek - সামনের element দেখা
print(f"Front: {q[0]}")  # Person 2

# Size - কিউ এর সাইজ
print(f"Size: {len(q)}")  # 2
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// কিউ এর বেসিক অপারেশন - VecDeque ব্যবহার করা হচ্ছে
use std::collections::VecDeque;

fn main() {
    let mut q: VecDeque<&str> = VecDeque::new();

    // Enqueue - পেছনে যোগ করা
    q.push_back("Person 1");
    q.push_back("Person 2");
    q.push_back("Person 3");
    // Queue: Person 1, Person 2, Person 3 (front to back)

    // Dequeue - সামনে থেকে বের করা
    let first = q.pop_front().unwrap();
    println!("Left: {}", first);  // Person 1 (FIFO)
    // Queue now: Person 2, Person 3

    // Peek - সামনের element দেখা
    println!("Front: {}", q.front().unwrap());  // Person 2

    // Size - কিউ এর সাইজ
    println!("Size: {}", q.len());  // 2
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// কিউ এর বেসিক অপারেশন - slice ব্যবহার করা হচ্ছে
package main

import "fmt"

func main() {
    q := []string{}

    // Enqueue - পেছনে যোগ করা
    q = append(q, "Person 1")
    q = append(q, "Person 2")
    q = append(q, "Person 3")
    // Queue: Person 1, Person 2, Person 3 (front to back)

    // Dequeue - সামনে থেকে বের করা
    first := q[0]
    q = q[1:]
    fmt.Printf("Left: %s\n", first)  // Person 1 (FIFO)
    // Queue now: Person 2, Person 3

    // Peek - সামনের element দেখা
    fmt.Printf("Front: %s\n", q[0])  // Person 2

    // Size - কিউ এর সাইজ
    fmt.Printf("Size: %d\n", len(q))  // 2
}
```

</details>

### ২. Class দিয়ে Complete Queue

<details>
<summary>🐍 Python</summary>

```python
# ক্লাস দিয়ে কমপ্লিট কিউ ইমপ্লিমেন্টেশন
class Queue:
    def __init__(self, max_size=-1):
        self.items = []
        self.max_size = max_size
    
    # পেছনে আইটেম যোগ - O(1)
    def enqueue(self, item):
        if self.is_full():
            raise OverflowError("Queue is full!")
        self.items.append(item)
    
    # সামনে থেকে আইটেম বের - O(n) for list
    def dequeue(self):
        if self.is_empty():
            raise IndexError("Queue is empty!")
        return self.items.pop(0)
    
    # সামনের আইটেম দেখা - O(1)
    def front(self):
        if self.is_empty():
            raise IndexError("Queue is empty!")
        return self.items[0]
    
    # পেছনের আইটেম দেখা - O(1)
    def rear(self):
        if self.is_empty():
            raise IndexError("Queue is empty!")
        return self.items[-1]
    
    def is_empty(self):
        return len(self.items) == 0
    
    def is_full(self):
        if self.max_size == -1:
            return False
        return len(self.items) >= self.max_size
    
    def size(self):
        return len(self.items)

# ব্যবহার
q = Queue()
q.enqueue(10)
q.enqueue(20)
q.enqueue(30)
# Queue: [10, 20, 30] (Front: 10)

print(f"Dequeue: {q.dequeue()}")  # 10 (FIFO)
print(f"Front: {q.front()}")      # 20
print(f"Rear: {q.rear()}")        # 30
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// ক্লাস দিয়ে কমপ্লিট কিউ ইমপ্লিমেন্টেশন
use std::collections::VecDeque;

struct Queue<T> {
    items: VecDeque<T>,
    max_size: Option<usize>,
}

impl<T> Queue<T> {
    fn new(max_size: Option<usize>) -> Self {
        Queue {
            items: VecDeque::new(),
            max_size,
        }
    }
    
    // পেছনে আইটেম যোগ - O(1)
    fn enqueue(&mut self, item: T) -> Result<(), &'static str> {
        if self.is_full() {
            return Err("Queue is full!");
        }
        self.items.push_back(item);
        Ok(())
    }
    
    // সামনে থেকে আইটেম বের - O(1)
    fn dequeue(&mut self) -> Option<T> {
        self.items.pop_front()
    }
    
    // সামনের আইটেম দেখা - O(1)
    fn front(&self) -> Option<&T> {
        self.items.front()
    }
    
    // পেছনের আইটেম দেখা - O(1)
    fn rear(&self) -> Option<&T> {
        self.items.back()
    }
    
    fn is_empty(&self) -> bool {
        self.items.is_empty()
    }
    
    fn is_full(&self) -> bool {
        match self.max_size {
            Some(max) => self.items.len() >= max,
            None => false,
        }
    }
    
    fn size(&self) -> usize {
        self.items.len()
    }
}

fn main() {
    // ব্যবহার
    let mut q: Queue<i32> = Queue::new(None);
    q.enqueue(10).unwrap();
    q.enqueue(20).unwrap();
    q.enqueue(30).unwrap();
    // Queue: [10, 20, 30] (Front: 10)

    println!("Dequeue: {}", q.dequeue().unwrap());  // 10 (FIFO)
    println!("Front: {}", q.front().unwrap());      // 20
    println!("Rear: {}", q.rear().unwrap());        // 30
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// ক্লাস দিয়ে কমপ্লিট কিউ ইমপ্লিমেন্টেশন
package main

import (
    "errors"
    "fmt"
)

type Queue struct {
    items   []int
    maxSize int
}

func NewQueue(maxSize int) *Queue {
    return &Queue{items: []int{}, maxSize: maxSize}
}

// পেছনে আইটেম যোগ - O(1)
func (q *Queue) Enqueue(item int) error {
    if q.IsFull() {
        return errors.New("Queue is full!")
    }
    q.items = append(q.items, item)
    return nil
}

// সামনে থেকে আইটেম বের - O(n) for slice
func (q *Queue) Dequeue() (int, error) {
    if q.IsEmpty() {
        return 0, errors.New("Queue is empty!")
    }
    item := q.items[0]
    q.items = q.items[1:]
    return item, nil
}

// সামনের আইটেম দেখা - O(1)
func (q *Queue) Front() (int, error) {
    if q.IsEmpty() {
        return 0, errors.New("Queue is empty!")
    }
    return q.items[0], nil
}

// পেছনের আইটেম দেখা - O(1)
func (q *Queue) Rear() (int, error) {
    if q.IsEmpty() {
        return 0, errors.New("Queue is empty!")
    }
    return q.items[len(q.items)-1], nil
}

func (q *Queue) IsEmpty() bool {
    return len(q.items) == 0
}

func (q *Queue) IsFull() bool {
    if q.maxSize == -1 {
        return false
    }
    return len(q.items) >= q.maxSize
}

func (q *Queue) Size() int {
    return len(q.items)
}

func main() {
    // ব্যবহার
    q := NewQueue(-1)
    q.Enqueue(10)
    q.Enqueue(20)
    q.Enqueue(30)
    // Queue: [10, 20, 30] (Front: 10)

    val, _ := q.Dequeue()
    fmt.Printf("Dequeue: %d\n", val)  // 10 (FIFO)
    front, _ := q.Front()
    fmt.Printf("Front: %d\n", front)  // 20
    rear, _ := q.Rear()
    fmt.Printf("Rear: %d\n", rear)    // 30
}
```

</details>

---

## 🔄 Circular Queue

সাধারণ queue তে dequeue করলে সামনে জায়গা নষ্ট হয়। Circular Queue এ সেই জায়গা reuse করা যায়।

<details>
<summary>🐍 Python</summary>

```python
# সার্কুলার কিউ - জায়গা রিইউজ করার জন্য
class CircularQueue:
    def __init__(self, capacity):
        self.capacity = capacity
        self.queue = [None] * capacity
        self.front = -1
        self.rear = -1
    
    # O(1) - পেছনে আইটেম যোগ
    def enqueue(self, item):
        # Queue পূর্ণ কিনা চেক
        if (self.rear + 1) % self.capacity == self.front:
            raise OverflowError("Queue is full!")
        
        # প্রথম element এর জন্য
        if self.front == -1:
            self.front = 0
        
        # Circular wrap-around
        self.rear = (self.rear + 1) % self.capacity
        self.queue[self.rear] = item
    
    # O(1) - সামনে থেকে আইটেম বের
    def dequeue(self):
        if self.front == -1:
            raise IndexError("Queue is empty!")
        
        item = self.queue[self.front]
        
        # শুধু একটি element থাকলে
        if self.front == self.rear:
            self.front = self.rear = -1
        else:
            # Circular wrap-around
            self.front = (self.front + 1) % self.capacity
        
        return item
    
    def peek(self):
        if self.front == -1:
            raise IndexError("Queue is empty!")
        return self.queue[self.front]
    
    def is_empty(self):
        return self.front == -1
    
    def is_full(self):
        return (self.rear + 1) % self.capacity == self.front
    
    def display(self):
        if self.front == -1:
            print("Queue is empty")
            return
        
        result = []
        if self.rear >= self.front:
            for i in range(self.front, self.rear + 1):
                result.append(self.queue[i])
        else:
            for i in range(self.front, self.capacity):
                result.append(self.queue[i])
            for i in range(0, self.rear + 1):
                result.append(self.queue[i])
        
        print(f"Queue: {' '.join(map(str, result))}")

# ব্যবহার
cq = CircularQueue(5)
cq.enqueue(10)
cq.enqueue(20)
cq.enqueue(30)
cq.display()  # Queue: 10 20 30

cq.dequeue()  # 10 বের হলো
cq.enqueue(40)
cq.enqueue(50)
cq.display()  # Queue: 20 30 40 50
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// সার্কুলার কিউ - জায়গা রিইউজ করার জন্য
struct CircularQueue {
    queue: Vec<Option<i32>>,
    capacity: usize,
    front: i32,
    rear: i32,
}

impl CircularQueue {
    fn new(capacity: usize) -> Self {
        CircularQueue {
            queue: vec![None; capacity],
            capacity,
            front: -1,
            rear: -1,
        }
    }
    
    // O(1) - পেছনে আইটেম যোগ
    fn enqueue(&mut self, item: i32) -> Result<(), &'static str> {
        // Queue পূর্ণ কিনা চেক
        if (self.rear + 1) % self.capacity as i32 == self.front {
            return Err("Queue is full!");
        }
        
        // প্রথম element এর জন্য
        if self.front == -1 {
            self.front = 0;
        }
        
        // Circular wrap-around
        self.rear = (self.rear + 1) % self.capacity as i32;
        self.queue[self.rear as usize] = Some(item);
        Ok(())
    }
    
    // O(1) - সামনে থেকে আইটেম বের
    fn dequeue(&mut self) -> Result<i32, &'static str> {
        if self.front == -1 {
            return Err("Queue is empty!");
        }
        
        let item = self.queue[self.front as usize].unwrap();
        
        // শুধু একটি element থাকলে
        if self.front == self.rear {
            self.front = -1;
            self.rear = -1;
        } else {
            // Circular wrap-around
            self.front = (self.front + 1) % self.capacity as i32;
        }
        
        Ok(item)
    }
    
    fn peek(&self) -> Result<i32, &'static str> {
        if self.front == -1 {
            return Err("Queue is empty!");
        }
        Ok(self.queue[self.front as usize].unwrap())
    }
    
    fn is_empty(&self) -> bool {
        self.front == -1
    }
    
    fn is_full(&self) -> bool {
        (self.rear + 1) % self.capacity as i32 == self.front
    }
    
    fn display(&self) {
        if self.front == -1 {
            println!("Queue is empty");
            return;
        }
        
        print!("Queue: ");
        if self.rear >= self.front {
            for i in self.front..=self.rear {
                print!("{} ", self.queue[i as usize].unwrap());
            }
        } else {
            for i in self.front..self.capacity as i32 {
                print!("{} ", self.queue[i as usize].unwrap());
            }
            for i in 0..=self.rear {
                print!("{} ", self.queue[i as usize].unwrap());
            }
        }
        println!();
    }
}

fn main() {
    // ব্যবহার
    let mut cq = CircularQueue::new(5);
    cq.enqueue(10).unwrap();
    cq.enqueue(20).unwrap();
    cq.enqueue(30).unwrap();
    cq.display();  // Queue: 10 20 30

    cq.dequeue().unwrap();  // 10 বের হলো
    cq.enqueue(40).unwrap();
    cq.enqueue(50).unwrap();
    cq.display();  // Queue: 20 30 40 50
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// সার্কুলার কিউ - জায়গা রিইউজ করার জন্য
package main

import (
    "errors"
    "fmt"
)

type CircularQueue struct {
    queue    []int
    capacity int
    front    int
    rear     int
}

func NewCircularQueue(capacity int) *CircularQueue {
    return &CircularQueue{
        queue:    make([]int, capacity),
        capacity: capacity,
        front:    -1,
        rear:     -1,
    }
}

// O(1) - পেছনে আইটেম যোগ
func (cq *CircularQueue) Enqueue(item int) error {
    // Queue পূর্ণ কিনা চেক
    if (cq.rear+1)%cq.capacity == cq.front {
        return errors.New("Queue is full!")
    }
    
    // প্রথম element এর জন্য
    if cq.front == -1 {
        cq.front = 0
    }
    
    // Circular wrap-around
    cq.rear = (cq.rear + 1) % cq.capacity
    cq.queue[cq.rear] = item
    return nil
}

// O(1) - সামনে থেকে আইটেম বের
func (cq *CircularQueue) Dequeue() (int, error) {
    if cq.front == -1 {
        return 0, errors.New("Queue is empty!")
    }
    
    item := cq.queue[cq.front]
    
    // শুধু একটি element থাকলে
    if cq.front == cq.rear {
        cq.front = -1
        cq.rear = -1
    } else {
        // Circular wrap-around
        cq.front = (cq.front + 1) % cq.capacity
    }
    
    return item, nil
}

func (cq *CircularQueue) Peek() (int, error) {
    if cq.front == -1 {
        return 0, errors.New("Queue is empty!")
    }
    return cq.queue[cq.front], nil
}

func (cq *CircularQueue) IsEmpty() bool {
    return cq.front == -1
}

func (cq *CircularQueue) IsFull() bool {
    return (cq.rear+1)%cq.capacity == cq.front
}

func (cq *CircularQueue) Display() {
    if cq.front == -1 {
        fmt.Println("Queue is empty")
        return
    }
    
    fmt.Print("Queue: ")
    if cq.rear >= cq.front {
        for i := cq.front; i <= cq.rear; i++ {
            fmt.Printf("%d ", cq.queue[i])
        }
    } else {
        for i := cq.front; i < cq.capacity; i++ {
            fmt.Printf("%d ", cq.queue[i])
        }
        for i := 0; i <= cq.rear; i++ {
            fmt.Printf("%d ", cq.queue[i])
        }
    }
    fmt.Println()
}

func main() {
    // ব্যবহার
    cq := NewCircularQueue(5)
    cq.Enqueue(10)
    cq.Enqueue(20)
    cq.Enqueue(30)
    cq.Display()  // Queue: 10 20 30

    cq.Dequeue()  // 10 বের হলো
    cq.Enqueue(40)
    cq.Enqueue(50)
    cq.Display()  // Queue: 20 30 40 50
}
```

</details>

---

## ⭐ Priority Queue

সবচেয়ে বেশি (বা কম) priority এর element আগে বের হয়।

<details>
<summary>🐍 Python</summary>

```python
# প্রায়োরিটি কিউ - heapq ব্যবহার করে
import heapq

class PriorityQueue:
    def __init__(self):
        # Min heap: smaller priority value comes first
        self.heap = []
    
    # O(log n) - প্রায়োরিটি সহ আইটেম যোগ
    def enqueue(self, item, priority):
        heapq.heappush(self.heap, (priority, item))
    
    # O(log n) - সবচেয়ে কম priority এর item বের
    def dequeue(self):
        if self.is_empty():
            raise IndexError("Queue is empty!")
        return heapq.heappop(self.heap)[1]
    
    # O(1) - সামনের আইটেম দেখা
    def peek(self):
        if self.is_empty():
            raise IndexError("Queue is empty!")
        return self.heap[0][1]
    
    def is_empty(self):
        return len(self.heap) == 0
    
    def size(self):
        return len(self.heap)

# ব্যবহার - Hospital Emergency
pq = PriorityQueue()
pq.enqueue("Regular Checkup", 5)     # Low priority
pq.enqueue("Broken Arm", 3)          # Medium priority
pq.enqueue("Heart Attack", 1)        # High priority (low number = urgent)
pq.enqueue("Fever", 4)               # Medium-low priority

print("Treatment Order:")
while not pq.is_empty():
    print(f"  Treating: {pq.dequeue()}")

# Output:
#   Treating: Heart Attack
#   Treating: Broken Arm
#   Treating: Fever
#   Treating: Regular Checkup
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// প্রায়োরিটি কিউ - BinaryHeap ব্যবহার করে
use std::collections::BinaryHeap;
use std::cmp::Reverse;

// Min heap এর জন্য wrapper struct
#[derive(Eq, PartialEq)]
struct PriorityItem {
    priority: i32,
    item: String,
}

impl Ord for PriorityItem {
    fn cmp(&self, other: &Self) -> std::cmp::Ordering {
        // Reverse for min heap behavior
        other.priority.cmp(&self.priority)
    }
}

impl PartialOrd for PriorityItem {
    fn partial_cmp(&self, other: &Self) -> Option<std::cmp::Ordering> {
        Some(self.cmp(other))
    }
}

struct PriorityQueue {
    heap: BinaryHeap<PriorityItem>,
}

impl PriorityQueue {
    fn new() -> Self {
        PriorityQueue {
            heap: BinaryHeap::new(),
        }
    }
    
    // O(log n) - প্রায়োরিটি সহ আইটেম যোগ
    fn enqueue(&mut self, item: &str, priority: i32) {
        self.heap.push(PriorityItem {
            priority,
            item: item.to_string(),
        });
    }
    
    // O(log n) - সবচেয়ে কম priority এর item বের
    fn dequeue(&mut self) -> Option<String> {
        self.heap.pop().map(|pi| pi.item)
    }
    
    // O(1) - সামনের আইটেম দেখা
    fn peek(&self) -> Option<&String> {
        self.heap.peek().map(|pi| &pi.item)
    }
    
    fn is_empty(&self) -> bool {
        self.heap.is_empty()
    }
    
    fn size(&self) -> usize {
        self.heap.len()
    }
}

fn main() {
    // ব্যবহার - Hospital Emergency
    let mut pq = PriorityQueue::new();
    pq.enqueue("Regular Checkup", 5);     // Low priority
    pq.enqueue("Broken Arm", 3);          // Medium priority
    pq.enqueue("Heart Attack", 1);        // High priority (low number = urgent)
    pq.enqueue("Fever", 4);               // Medium-low priority

    println!("Treatment Order:");
    while !pq.is_empty() {
        println!("  Treating: {}", pq.dequeue().unwrap());
    }

    // Output:
    //   Treating: Heart Attack
    //   Treating: Broken Arm
    //   Treating: Fever
    //   Treating: Regular Checkup
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// প্রায়োরিটি কিউ - container/heap ব্যবহার করে
package main

import (
    "container/heap"
    "fmt"
)

// PriorityItem হলো heap এর একটি আইটেম
type PriorityItem struct {
    item     string
    priority int
    index    int
}

// PriorityQueue হলো heap.Interface implement করে
type PriorityQueue []*PriorityItem

func (pq PriorityQueue) Len() int { return len(pq) }

func (pq PriorityQueue) Less(i, j int) bool {
    // Min heap: smaller priority comes first
    return pq[i].priority < pq[j].priority
}

func (pq PriorityQueue) Swap(i, j int) {
    pq[i], pq[j] = pq[j], pq[i]
    pq[i].index = i
    pq[j].index = j
}

func (pq *PriorityQueue) Push(x interface{}) {
    n := len(*pq)
    item := x.(*PriorityItem)
    item.index = n
    *pq = append(*pq, item)
}

func (pq *PriorityQueue) Pop() interface{} {
    old := *pq
    n := len(old)
    item := old[n-1]
    old[n-1] = nil
    item.index = -1
    *pq = old[0 : n-1]
    return item
}

// O(log n) - প্রায়োরিটি সহ আইটেম যোগ
func (pq *PriorityQueue) Enqueue(item string, priority int) {
    heap.Push(pq, &PriorityItem{item: item, priority: priority})
}

// O(log n) - সবচেয়ে কম priority এর item বের
func (pq *PriorityQueue) Dequeue() string {
    if pq.Len() == 0 {
        return ""
    }
    return heap.Pop(pq).(*PriorityItem).item
}

func main() {
    // ব্যবহার - Hospital Emergency
    pq := &PriorityQueue{}
    heap.Init(pq)
    
    pq.Enqueue("Regular Checkup", 5)     // Low priority
    pq.Enqueue("Broken Arm", 3)          // Medium priority
    pq.Enqueue("Heart Attack", 1)        // High priority (low number = urgent)
    pq.Enqueue("Fever", 4)               // Medium-low priority

    fmt.Println("Treatment Order:")
    for pq.Len() > 0 {
        fmt.Printf("  Treating: %s\n", pq.Dequeue())
    }

    // Output:
    //   Treating: Heart Attack
    //   Treating: Broken Arm
    //   Treating: Fever
    //   Treating: Regular Checkup
}
```

</details>

---

## 🔥 Queue এর গুরুত্বপূর্ণ অ্যাপ্লিকেশন

### ১. BFS (Breadth-First Search)

<details>
<summary>🐍 Python</summary>

```python
# BFS - গ্রাফ traversal যেখানে Queue ব্যবহার করা হয়
from collections import deque

def bfs(graph, start):
    """
    গ্রাফ traversal - Queue ব্যবহার করে
    Level by level visit করে
    """
    visited = set()
    queue = deque([start])
    visited.add(start)
    result = []
    
    while queue:
        node = queue.popleft()
        result.append(node)
        
        for neighbor in graph.get(node, []):
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
    
    return result

graph = {
    'A': ['B', 'C'],
    'B': ['D', 'E'],
    'C': ['F'],
    'D': [],
    'E': ['F'],
    'F': []
}

print(bfs(graph, 'A'))  # ['A', 'B', 'C', 'D', 'E', 'F']
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// BFS - গ্রাফ traversal যেখানে Queue ব্যবহার করা হয়
use std::collections::{HashMap, HashSet, VecDeque};

fn bfs(graph: &HashMap<&str, Vec<&str>>, start: &str) -> Vec<String> {
    // গ্রাফ traversal - Queue ব্যবহার করে
    // Level by level visit করে
    let mut visited: HashSet<&str> = HashSet::new();
    let mut queue: VecDeque<&str> = VecDeque::new();
    let mut result: Vec<String> = Vec::new();
    
    visited.insert(start);
    queue.push_back(start);
    
    while let Some(node) = queue.pop_front() {
        result.push(node.to_string());
        
        if let Some(neighbors) = graph.get(node) {
            for neighbor in neighbors {
                if !visited.contains(neighbor) {
                    visited.insert(neighbor);
                    queue.push_back(neighbor);
                }
            }
        }
    }
    
    result
}

fn main() {
    let mut graph: HashMap<&str, Vec<&str>> = HashMap::new();
    graph.insert("A", vec!["B", "C"]);
    graph.insert("B", vec!["D", "E"]);
    graph.insert("C", vec!["F"]);
    graph.insert("D", vec![]);
    graph.insert("E", vec!["F"]);
    graph.insert("F", vec![]);

    println!("{:?}", bfs(&graph, "A"));  // ["A", "B", "C", "D", "E", "F"]
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// BFS - গ্রাফ traversal যেখানে Queue ব্যবহার করা হয়
package main

import "fmt"

func bfs(graph map[string][]string, start string) []string {
    // গ্রাফ traversal - Queue ব্যবহার করে
    // Level by level visit করে
    visited := make(map[string]bool)
    queue := []string{start}
    visited[start] = true
    result := []string{}
    
    for len(queue) > 0 {
        node := queue[0]
        queue = queue[1:]
        result = append(result, node)
        
        for _, neighbor := range graph[node] {
            if !visited[neighbor] {
                visited[neighbor] = true
                queue = append(queue, neighbor)
            }
        }
    }
    
    return result
}

func main() {
    graph := map[string][]string{
        "A": {"B", "C"},
        "B": {"D", "E"},
        "C": {"F"},
        "D": {},
        "E": {"F"},
        "F": {},
    }

    fmt.Println(bfs(graph, "A"))  // [A B C D E F]
}
```

</details>

### ২. Level Order Traversal (Binary Tree)

<details>
<summary>🐍 Python</summary>

```python
# লেভেল অর্ডার ট্রাভার্সাল - ট্রি এর প্রতিটি level আলাদা করে
from collections import deque

class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

def level_order_traversal(root):
    """
    ট্রি এর প্রতিটি level আলাদা করে
    Time: O(n), Space: O(n)
    """
    if not root:
        return []
    
    result = []
    queue = deque([root])
    
    while queue:
        level_size = len(queue)
        current_level = []
        
        for _ in range(level_size):
            node = queue.popleft()
            current_level.append(node.val)
            
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        
        result.append(current_level)
    
    return result

# Tree তৈরি:     1
#              /   \
#             2     3
#            / \   / \
#           4   5 6   7

root = TreeNode(1)
root.left = TreeNode(2)
root.right = TreeNode(3)
root.left.left = TreeNode(4)
root.left.right = TreeNode(5)
root.right.left = TreeNode(6)
root.right.right = TreeNode(7)

print(level_order_traversal(root))  # [[1], [2, 3], [4, 5, 6, 7]]
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// লেভেল অর্ডার ট্রাভার্সাল - ট্রি এর প্রতিটি level আলাদা করে
use std::collections::VecDeque;
use std::rc::Rc;
use std::cell::RefCell;

type TreeNodeRef = Option<Rc<RefCell<TreeNode>>>;

struct TreeNode {
    val: i32,
    left: TreeNodeRef,
    right: TreeNodeRef,
}

impl TreeNode {
    fn new(val: i32) -> Rc<RefCell<Self>> {
        Rc::new(RefCell::new(TreeNode {
            val,
            left: None,
            right: None,
        }))
    }
}

fn level_order_traversal(root: TreeNodeRef) -> Vec<Vec<i32>> {
    // ট্রি এর প্রতিটি level আলাদা করে
    // Time: O(n), Space: O(n)
    let mut result: Vec<Vec<i32>> = Vec::new();
    
    if root.is_none() {
        return result;
    }
    
    let mut queue: VecDeque<Rc<RefCell<TreeNode>>> = VecDeque::new();
    queue.push_back(root.unwrap());
    
    while !queue.is_empty() {
        let level_size = queue.len();
        let mut current_level: Vec<i32> = Vec::new();
        
        for _ in 0..level_size {
            let node = queue.pop_front().unwrap();
            let node_borrowed = node.borrow();
            current_level.push(node_borrowed.val);
            
            if let Some(ref left) = node_borrowed.left {
                queue.push_back(Rc::clone(left));
            }
            if let Some(ref right) = node_borrowed.right {
                queue.push_back(Rc::clone(right));
            }
        }
        
        result.push(current_level);
    }
    
    result
}

fn main() {
    // Tree তৈরি:     1
    //              /   \
    //             2     3
    //            / \   / \
    //           4   5 6   7

    let root = TreeNode::new(1);
    let node2 = TreeNode::new(2);
    let node3 = TreeNode::new(3);
    let node4 = TreeNode::new(4);
    let node5 = TreeNode::new(5);
    let node6 = TreeNode::new(6);
    let node7 = TreeNode::new(7);

    root.borrow_mut().left = Some(Rc::clone(&node2));
    root.borrow_mut().right = Some(Rc::clone(&node3));
    node2.borrow_mut().left = Some(node4);
    node2.borrow_mut().right = Some(node5);
    node3.borrow_mut().left = Some(node6);
    node3.borrow_mut().right = Some(node7);

    println!("{:?}", level_order_traversal(Some(root)));  // [[1], [2, 3], [4, 5, 6, 7]]
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// লেভেল অর্ডার ট্রাভার্সাল - ট্রি এর প্রতিটি level আলাদা করে
package main

import "fmt"

type TreeNode struct {
    Val   int
    Left  *TreeNode
    Right *TreeNode
}

func levelOrderTraversal(root *TreeNode) [][]int {
    // ট্রি এর প্রতিটি level আলাদা করে
    // Time: O(n), Space: O(n)
    if root == nil {
        return [][]int{}
    }
    
    result := [][]int{}
    queue := []*TreeNode{root}
    
    for len(queue) > 0 {
        levelSize := len(queue)
        currentLevel := []int{}
        
        for i := 0; i < levelSize; i++ {
            node := queue[0]
            queue = queue[1:]
            currentLevel = append(currentLevel, node.Val)
            
            if node.Left != nil {
                queue = append(queue, node.Left)
            }
            if node.Right != nil {
                queue = append(queue, node.Right)
            }
        }
        
        result = append(result, currentLevel)
    }
    
    return result
}

func main() {
    // Tree তৈরি:     1
    //              /   \
    //             2     3
    //            / \   / \
    //           4   5 6   7

    root := &TreeNode{Val: 1}
    root.Left = &TreeNode{Val: 2}
    root.Right = &TreeNode{Val: 3}
    root.Left.Left = &TreeNode{Val: 4}
    root.Left.Right = &TreeNode{Val: 5}
    root.Right.Left = &TreeNode{Val: 6}
    root.Right.Right = &TreeNode{Val: 7}

    fmt.Println(levelOrderTraversal(root))  // [[1] [2 3] [4 5 6 7]]
}
```

</details>

### ৩. Sliding Window Maximum

<details>
<summary>🐍 Python</summary>

```python
# স্লাইডিং উইন্ডো ম্যাক্সিমাম - প্রতিটি window এর maximum খুঁজে বের করা
from collections import deque

def max_sliding_window(nums, k):
    """
    প্রতিটি window এর maximum খুঁজে বের করা
    Time: O(n), Space: O(k)
    
    Deque তে indices রাখি, decreasing order এ
    """
    if not nums:
        return []
    
    dq = deque()  # indices store করবে
    result = []
    
    for i in range(len(nums)):
        # Window এর বাইরে চলে গেলে বাদ দাও
        while dq and dq[0] < i - k + 1:
            dq.popleft()
        
        # ছোট elements বাদ দাও (কাজে আসবে না)
        while dq and nums[dq[-1]] < nums[i]:
            dq.pop()
        
        dq.append(i)
        
        # Result এ যোগ করো (প্রথম valid window থেকে)
        if i >= k - 1:
            result.append(nums[dq[0]])
    
    return result

nums = [1, 3, -1, -3, 5, 3, 6, 7]
k = 3
print(max_sliding_window(nums, k))  # [3, 3, 5, 5, 6, 7]
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// স্লাইডিং উইন্ডো ম্যাক্সিমাম - প্রতিটি window এর maximum খুঁজে বের করা
use std::collections::VecDeque;

fn max_sliding_window(nums: Vec<i32>, k: usize) -> Vec<i32> {
    // প্রতিটি window এর maximum খুঁজে বের করা
    // Time: O(n), Space: O(k)
    // Deque তে indices রাখি, decreasing order এ
    
    if nums.is_empty() {
        return vec![];
    }
    
    let mut dq: VecDeque<usize> = VecDeque::new();  // indices store করবে
    let mut result: Vec<i32> = Vec::new();
    
    for i in 0..nums.len() {
        // Window এর বাইরে চলে গেলে বাদ দাও
        while !dq.is_empty() && *dq.front().unwrap() < i.saturating_sub(k - 1) {
            dq.pop_front();
        }
        
        // ছোট elements বাদ দাও (কাজে আসবে না)
        while !dq.is_empty() && nums[*dq.back().unwrap()] < nums[i] {
            dq.pop_back();
        }
        
        dq.push_back(i);
        
        // Result এ যোগ করো (প্রথম valid window থেকে)
        if i >= k - 1 {
            result.push(nums[*dq.front().unwrap()]);
        }
    }
    
    result
}

fn main() {
    let nums = vec![1, 3, -1, -3, 5, 3, 6, 7];
    let k = 3;
    println!("{:?}", max_sliding_window(nums, k));  // [3, 3, 5, 5, 6, 7]
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// স্লাইডিং উইন্ডো ম্যাক্সিমাম - প্রতিটি window এর maximum খুঁজে বের করা
package main

import "fmt"

func maxSlidingWindow(nums []int, k int) []int {
    // প্রতিটি window এর maximum খুঁজে বের করা
    // Time: O(n), Space: O(k)
    // Deque তে indices রাখি, decreasing order এ
    
    if len(nums) == 0 {
        return []int{}
    }
    
    dq := []int{}  // indices store করবে
    result := []int{}
    
    for i := 0; i < len(nums); i++ {
        // Window এর বাইরে চলে গেলে বাদ দাও
        for len(dq) > 0 && dq[0] < i-k+1 {
            dq = dq[1:]
        }
        
        // ছোট elements বাদ দাও (কাজে আসবে না)
        for len(dq) > 0 && nums[dq[len(dq)-1]] < nums[i] {
            dq = dq[:len(dq)-1]
        }
        
        dq = append(dq, i)
        
        // Result এ যোগ করো (প্রথম valid window থেকে)
        if i >= k-1 {
            result = append(result, nums[dq[0]])
        }
    }
    
    return result
}

func main() {
    nums := []int{1, 3, -1, -3, 5, 3, 6, 7}
    k := 3
    fmt.Println(maxSlidingWindow(nums, k))  // [3 3 5 5 6 7]
}
```

</details>

### ৪. Implement Stack using Queues

<details>
<summary>🐍 Python</summary>

```python
# দুইটি Queue ব্যবহার করে Stack ইমপ্লিমেন্ট
from collections import deque

class StackUsingQueues:
    def __init__(self):
        self.q1 = deque()
        self.q2 = deque()
    
    # O(n) - LIFO behavior নিশ্চিত করতে
    def push(self, x):
        self.q2.append(x)
        
        # q1 এর সব element q2 তে সরাও
        while self.q1:
            self.q2.append(self.q1.popleft())
        
        # Swap q1 and q2
        self.q1, self.q2 = self.q2, self.q1
    
    # O(1)
    def pop(self):
        if self.q1:
            return self.q1.popleft()
        return -1
    
    def top(self):
        if self.q1:
            return self.q1[0]
        return -1

s = StackUsingQueues()
s.push(1)
s.push(2)
s.push(3)
print(s.pop())  # 3 (LIFO)
print(s.pop())  # 2
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// দুইটি Queue ব্যবহার করে Stack ইমপ্লিমেন্ট
use std::collections::VecDeque;

struct StackUsingQueues {
    q1: VecDeque<i32>,
    q2: VecDeque<i32>,
}

impl StackUsingQueues {
    fn new() -> Self {
        StackUsingQueues {
            q1: VecDeque::new(),
            q2: VecDeque::new(),
        }
    }
    
    // O(n) - LIFO behavior নিশ্চিত করতে
    fn push(&mut self, x: i32) {
        self.q2.push_back(x);
        
        // q1 এর সব element q2 তে সরাও
        while let Some(val) = self.q1.pop_front() {
            self.q2.push_back(val);
        }
        
        // Swap q1 and q2
        std::mem::swap(&mut self.q1, &mut self.q2);
    }
    
    // O(1)
    fn pop(&mut self) -> i32 {
        self.q1.pop_front().unwrap_or(-1)
    }
    
    fn top(&self) -> i32 {
        *self.q1.front().unwrap_or(&-1)
    }
}

fn main() {
    let mut s = StackUsingQueues::new();
    s.push(1);
    s.push(2);
    s.push(3);
    println!("{}", s.pop());  // 3 (LIFO)
    println!("{}", s.pop());  // 2
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// দুইটি Queue ব্যবহার করে Stack ইমপ্লিমেন্ট
package main

import "fmt"

type StackUsingQueues struct {
    q1 []int
    q2 []int
}

func NewStackUsingQueues() *StackUsingQueues {
    return &StackUsingQueues{
        q1: []int{},
        q2: []int{},
    }
}

// O(n) - LIFO behavior নিশ্চিত করতে
func (s *StackUsingQueues) Push(x int) {
    s.q2 = append(s.q2, x)
    
    // q1 এর সব element q2 তে সরাও
    for len(s.q1) > 0 {
        s.q2 = append(s.q2, s.q1[0])
        s.q1 = s.q1[1:]
    }
    
    // Swap q1 and q2
    s.q1, s.q2 = s.q2, s.q1
}

// O(1)
func (s *StackUsingQueues) Pop() int {
    if len(s.q1) > 0 {
        val := s.q1[0]
        s.q1 = s.q1[1:]
        return val
    }
    return -1
}

func (s *StackUsingQueues) Top() int {
    if len(s.q1) > 0 {
        return s.q1[0]
    }
    return -1
}

func main() {
    s := NewStackUsingQueues()
    s.Push(1)
    s.Push(2)
    s.Push(3)
    fmt.Println(s.Pop())  // 3 (LIFO)
    fmt.Println(s.Pop())  // 2
}
```

</details>

---

## 📊 Queue Types সারসংক্ষেপ

| Type | Description | Use Case |
|------|-------------|----------|
| **Simple Queue** | Basic FIFO | General purpose |
| **Circular Queue** | Fixed size, space efficient | Buffer, OS scheduling |
| **Priority Queue** | By priority | Hospital, Task scheduling |
| **Double-ended Queue (Deque)** | Both ends access | Sliding window |

---

## 🌟 রিয়েল-লাইফ ব্যবহার
- 🖥️ **CPU Scheduling** - Process queue
- 🖨️ **Print Spooling** - Document queue
- 📡 **Network Packets** - Data transmission
- 🎮 **Game Server** - Player action queue
- 📱 **Message Queue** - Async communication
- 🚗 **Traffic Control** - Vehicle management

---

## 📝 প্র্যাকটিস প্রবলেম

| # | প্রবলেম | ডিফিকাল্টি | টপিক |
|---|---------|-----------|------|
| 1 | [Implement Queue using Stacks](https://leetcode.com/problems/implement-queue-using-stacks/) | Easy | Design |
| 2 | [Number of Recent Calls](https://leetcode.com/problems/number-of-recent-calls/) | Easy | Queue |
| 3 | [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) | Hard | Monotonic Deque |
| 4 | [Design Circular Queue](https://leetcode.com/problems/design-circular-queue/) | Medium | Design |
| 5 | [Task Scheduler](https://leetcode.com/problems/task-scheduler/) | Medium | Greedy + Queue |
| 6 | [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) | Medium | BFS |

---

## 🎯 ইন্টারভিউ টিপস
- 🔄 **FIFO মনে রাখুন:** First In, First Out
- 📊 **BFS = Queue:** Graph/Tree level-wise traversal
- 🔄 **Circular Queue:** Fixed size এ space reuse
- ⭐ **Priority Queue:** Heap দিয়ে implement করুন
- 🪟 **Deque:** Sliding Window problems এ useful
