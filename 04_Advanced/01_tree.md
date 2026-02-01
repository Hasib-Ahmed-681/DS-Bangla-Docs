# 🌳 ট্রি (Tree)

## 🤔 এটা কি?
ট্রি হলো হায়ারারকিকাল (hierarchical) ডাটা স্ট্রাকচার।

### টার্মিনোলজি:
- **Root:** সবার উপরের নোড
- **Parent/Child:** উপরের/নিচের নোড
- **Leaf:** যার কোনো child নেই
- **Height:** Root থেকে সবচেয়ে দূরের leaf পর্যন্ত edge সংখ্যা
- **Depth:** Root থেকে নির্দিষ্ট node পর্যন্ত edge সংখ্যা

---

## 🌿 বাইনারি ট্রি (Binary Tree)

প্রতিটি নোডের সর্বোচ্চ ২টি child থাকতে পারে।

```cpp
// #include <iostream>

struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
    TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
};
```

<details>
<summary>🐍 Python</summary>

```python
# ট্রি নোড ক্লাস - প্রতিটি নোডে মান এবং বাম/ডান সন্তান থাকে
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// ট্রি নোড স্ট্রাকচার - Option এবং Box ব্যবহার করে recursive টাইপ তৈরি
use std::rc::Rc;
use std::cell::RefCell;

#[derive(Debug)]
struct TreeNode {
    val: i32,
    left: Option<Rc<RefCell<TreeNode>>>,
    right: Option<Rc<RefCell<TreeNode>>>,
}

impl TreeNode {
    fn new(val: i32) -> Self {
        TreeNode {
            val,
            left: None,
            right: None,
        }
    }
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// ট্রি নোড স্ট্রাকট - পয়েন্টার ব্যবহার করে বাম এবং ডান সন্তান সংযুক্ত
package main

type TreeNode struct {
    Val   int
    Left  *TreeNode
    Right *TreeNode
}

func NewTreeNode(val int) *TreeNode {
    return &TreeNode{Val: val, Left: nil, Right: nil}
}
```

</details>

---

## 🔄 Tree Traversals

```cpp
// #include <queue>
// #include <vector>

void inorder(TreeNode* root) {
    // Left → Root → Right (Sorted order for BST)
    if (root) {
        inorder(root->left);
        std::cout << root->val << " ";
        inorder(root->right);
    }
}

void preorder(TreeNode* root) {
    // Root → Left → Right
    if (root) {
        std::cout << root->val << " ";
        preorder(root->left);
        preorder(root->right);
    }
}

void postorder(TreeNode* root) {
    // Left → Right → Root
    if (root) {
        postorder(root->left);
        postorder(root->right);
        std::cout << root->val << " ";
    }
}

std::vector<std::vector<int>> level_order(TreeNode* root) {
    // BFS - Level by level
    if (!root) return {};
    
    std::vector<std::vector<int>> result;
    std::queue<TreeNode*> q;
    q.push(root);
    
    while (!q.empty()) {
        std::vector<int> level;
        int size = q.size();
        for (int i = 0; i < size; i++) {
            TreeNode* node = q.front();
            q.pop();
            level.push_back(node->val);
            if (node->left) q.push(node->left);
            if (node->right) q.push(node->right);
        }
        result.push_back(level);
    }
    
    return result;
}
```

<details>
<summary>🐍 Python</summary>

```python
from collections import deque
from typing import List, Optional

# ইনঅর্ডার ট্রাভার্সাল - বাম → রুট → ডান (BST এর জন্য সর্টেড অর্ডার)
def inorder(root: Optional[TreeNode]) -> List[int]:
    result = []
    def traverse(node):
        if node:
            traverse(node.left)
            result.append(node.val)
            traverse(node.right)
    traverse(root)
    return result

# প্রিঅর্ডার ট্রাভার্সাল - রুট → বাম → ডান
def preorder(root: Optional[TreeNode]) -> List[int]:
    result = []
    def traverse(node):
        if node:
            result.append(node.val)
            traverse(node.left)
            traverse(node.right)
    traverse(root)
    return result

# পোস্টঅর্ডার ট্রাভার্সাল - বাম → ডান → রুট
def postorder(root: Optional[TreeNode]) -> List[int]:
    result = []
    def traverse(node):
        if node:
            traverse(node.left)
            traverse(node.right)
            result.append(node.val)
    traverse(root)
    return result

# লেভেল অর্ডার ট্রাভার্সাল - BFS ব্যবহার করে লেভেল বাই লেভেল
def level_order(root: Optional[TreeNode]) -> List[List[int]]:
    if not root:
        return []
    
    result = []
    queue = deque([root])
    
    while queue:
        level = []
        for _ in range(len(queue)):
            node = queue.popleft()
            level.append(node.val)
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        result.append(level)
    
    return result
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::rc::Rc;
use std::cell::RefCell;
use std::collections::VecDeque;

type TreeNodeRef = Option<Rc<RefCell<TreeNode>>>;

// ইনঅর্ডার ট্রাভার্সাল - বাম → রুট → ডান
fn inorder(root: &TreeNodeRef) -> Vec<i32> {
    let mut result = Vec::new();
    fn traverse(node: &TreeNodeRef, result: &mut Vec<i32>) {
        if let Some(n) = node {
            let n = n.borrow();
            traverse(&n.left, result);
            result.push(n.val);
            traverse(&n.right, result);
        }
    }
    traverse(root, &mut result);
    result
}

// প্রিঅর্ডার ট্রাভার্সাল - রুট → বাম → ডান
fn preorder(root: &TreeNodeRef) -> Vec<i32> {
    let mut result = Vec::new();
    fn traverse(node: &TreeNodeRef, result: &mut Vec<i32>) {
        if let Some(n) = node {
            let n = n.borrow();
            result.push(n.val);
            traverse(&n.left, result);
            traverse(&n.right, result);
        }
    }
    traverse(root, &mut result);
    result
}

// পোস্টঅর্ডার ট্রাভার্সাল - বাম → ডান → রুট
fn postorder(root: &TreeNodeRef) -> Vec<i32> {
    let mut result = Vec::new();
    fn traverse(node: &TreeNodeRef, result: &mut Vec<i32>) {
        if let Some(n) = node {
            let n = n.borrow();
            traverse(&n.left, result);
            traverse(&n.right, result);
            result.push(n.val);
        }
    }
    traverse(root, &mut result);
    result
}

// লেভেল অর্ডার ট্রাভার্সাল - BFS ব্যবহার করে প্রতিটি লেভেল আলাদাভাবে
fn level_order(root: TreeNodeRef) -> Vec<Vec<i32>> {
    let mut result = Vec::new();
    if root.is_none() {
        return result;
    }
    
    let mut queue = VecDeque::new();
    queue.push_back(root.unwrap());
    
    while !queue.is_empty() {
        let mut level = Vec::new();
        let size = queue.len();
        
        for _ in 0..size {
            let node = queue.pop_front().unwrap();
            let node = node.borrow();
            level.push(node.val);
            
            if let Some(ref left) = node.left {
                queue.push_back(Rc::clone(left));
            }
            if let Some(ref right) = node.right {
                queue.push_back(Rc::clone(right));
            }
        }
        result.push(level);
    }
    
    result
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// ইনঅর্ডার ট্রাভার্সাল - বাম → রুট → ডান (BST এ সর্টেড অর্ডার দেয়)
func inorder(root *TreeNode) []int {
    result := []int{}
    var traverse func(node *TreeNode)
    traverse = func(node *TreeNode) {
        if node != nil {
            traverse(node.Left)
            result = append(result, node.Val)
            traverse(node.Right)
        }
    }
    traverse(root)
    return result
}

// প্রিঅর্ডার ট্রাভার্সাল - রুট → বাম → ডান
func preorder(root *TreeNode) []int {
    result := []int{}
    var traverse func(node *TreeNode)
    traverse = func(node *TreeNode) {
        if node != nil {
            result = append(result, node.Val)
            traverse(node.Left)
            traverse(node.Right)
        }
    }
    traverse(root)
    return result
}

// পোস্টঅর্ডার ট্রাভার্সাল - বাম → ডান → রুট
func postorder(root *TreeNode) []int {
    result := []int{}
    var traverse func(node *TreeNode)
    traverse = func(node *TreeNode) {
        if node != nil {
            traverse(node.Left)
            traverse(node.Right)
            result = append(result, node.Val)
        }
    }
    traverse(root)
    return result
}

// লেভেল অর্ডার ট্রাভার্সাল - BFS দিয়ে লেভেল বাই লেভেল ভিজিট
func levelOrder(root *TreeNode) [][]int {
    if root == nil {
        return [][]int{}
    }
    
    result := [][]int{}
    queue := []*TreeNode{root}
    
    for len(queue) > 0 {
        level := []int{}
        size := len(queue)
        
        for i := 0; i < size; i++ {
            node := queue[0]
            queue = queue[1:]
            level = append(level, node.Val)
            
            if node.Left != nil {
                queue = append(queue, node.Left)
            }
            if node.Right != nil {
                queue = append(queue, node.Right)
            }
        }
        result = append(result, level)
    }
    
    return result
}
```

</details>

---

## 🌿 বাইনারি সার্চ ট্রি (BST)

- বামে: Parent এর চেয়ে **ছোট**
- ডানে: Parent এর চেয়ে **বড়**
- Search: O(log n) average, O(n) worst

```cpp
class BST {
private:
    TreeNode* root;
    
    TreeNode* _insert(TreeNode* node, int val) {
        if (!node) return new TreeNode(val);
        if (val < node->val) {
            node->left = _insert(node->left, val);
        } else {
            node->right = _insert(node->right, val);
        }
        return node;
    }
    
    TreeNode* _search(TreeNode* node, int val) {
        if (!node || node->val == val) return node;
        if (val < node->val) {
            return _search(node->left, val);
        }
        return _search(node->right, val);
    }
    
public:
    BST() : root(nullptr) {}
    
    void insert(int val) {
        root = _insert(root, val);
    }
    
    TreeNode* search(int val) {
        return _search(root, val);
    }
};

// ব্যবহার
BST bst;
int values[] = {50, 30, 70, 20, 40, 60, 80};
for (int val : values) {
    bst.insert(val);
}
```

<details>
<summary>🐍 Python</summary>

```python
# বাইনারি সার্চ ট্রি ক্লাস - insert এবং search অপারেশন সহ
class BST:
    def __init__(self):
        self.root = None
    
    # নতুন মান ইনসার্ট করা - ছোট বামে, বড় ডানে যায়
    def insert(self, val: int) -> None:
        def _insert(node, val):
            if not node:
                return TreeNode(val)
            if val < node.val:
                node.left = _insert(node.left, val)
            else:
                node.right = _insert(node.right, val)
            return node
        
        self.root = _insert(self.root, val)
    
    # মান খোঁজা - BST প্রপার্টি ব্যবহার করে দ্রুত খোঁজা
    def search(self, val: int) -> Optional[TreeNode]:
        def _search(node, val):
            if not node or node.val == val:
                return node
            if val < node.val:
                return _search(node.left, val)
            return _search(node.right, val)
        
        return _search(self.root, val)

# ব্যবহার
bst = BST()
for val in [50, 30, 70, 20, 40, 60, 80]:
    bst.insert(val)
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
use std::rc::Rc;
use std::cell::RefCell;

// বাইনারি সার্চ ট্রি স্ট্রাকচার
struct BST {
    root: Option<Rc<RefCell<TreeNode>>>,
}

impl BST {
    // নতুন খালি BST তৈরি
    fn new() -> Self {
        BST { root: None }
    }
    
    // নতুন মান ইনসার্ট - রিকার্সিভ পদ্ধতি
    fn insert(&mut self, val: i32) {
        fn insert_helper(node: &mut Option<Rc<RefCell<TreeNode>>>, val: i32) {
            match node {
                None => {
                    *node = Some(Rc::new(RefCell::new(TreeNode::new(val))));
                }
                Some(n) => {
                    let mut n = n.borrow_mut();
                    if val < n.val {
                        insert_helper(&mut n.left, val);
                    } else {
                        insert_helper(&mut n.right, val);
                    }
                }
            }
        }
        insert_helper(&mut self.root, val);
    }
    
    // মান খোঁজা - BST প্রপার্টি অনুযায়ী বাম বা ডানে যাওয়া
    fn search(&self, val: i32) -> bool {
        fn search_helper(node: &Option<Rc<RefCell<TreeNode>>>, val: i32) -> bool {
            match node {
                None => false,
                Some(n) => {
                    let n = n.borrow();
                    if n.val == val {
                        true
                    } else if val < n.val {
                        search_helper(&n.left, val)
                    } else {
                        search_helper(&n.right, val)
                    }
                }
            }
        }
        search_helper(&self.root, val)
    }
}

// ব্যবহার
fn main() {
    let mut bst = BST::new();
    for val in [50, 30, 70, 20, 40, 60, 80] {
        bst.insert(val);
    }
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// বাইনারি সার্চ ট্রি স্ট্রাকট
type BST struct {
    root *TreeNode
}

// নতুন BST তৈরি
func NewBST() *BST {
    return &BST{root: nil}
}

// নতুন মান ইনসার্ট - ছোট মান বামে, বড় মান ডানে
func (bst *BST) Insert(val int) {
    var insert func(node *TreeNode, val int) *TreeNode
    insert = func(node *TreeNode, val int) *TreeNode {
        if node == nil {
            return NewTreeNode(val)
        }
        if val < node.Val {
            node.Left = insert(node.Left, val)
        } else {
            node.Right = insert(node.Right, val)
        }
        return node
    }
    bst.root = insert(bst.root, val)
}

// মান খোঁজা - O(log n) গড় সময়ে খুঁজে পাওয়া
func (bst *BST) Search(val int) *TreeNode {
    var search func(node *TreeNode, val int) *TreeNode
    search = func(node *TreeNode, val int) *TreeNode {
        if node == nil || node.Val == val {
            return node
        }
        if val < node.Val {
            return search(node.Left, val)
        }
        return search(node.Right, val)
    }
    return search(bst.root, val)
}

// ব্যবহার
func main() {
    bst := NewBST()
    for _, val := range []int{50, 30, 70, 20, 40, 60, 80} {
        bst.Insert(val)
    }
}
```

</details>

---

## 🔥 গুরুত্বপূর্ণ Tree Problems

### Maximum Depth

```cpp
int max_depth(TreeNode* root) {
    if (!root) return 0;
    return 1 + std::max(max_depth(root->left), max_depth(root->right));
}
```

<details>
<summary>🐍 Python</summary>

```python
# সর্বোচ্চ গভীরতা - রুট থেকে সবচেয়ে দূরের লিফ পর্যন্ত দূরত্ব
def max_depth(root: Optional[TreeNode]) -> int:
    if not root:
        return 0
    return 1 + max(max_depth(root.left), max_depth(root.right))
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// সর্বোচ্চ গভীরতা বের করা - বাম ও ডান সাবট্রির মধ্যে বড়টি নেওয়া
fn max_depth(root: &TreeNodeRef) -> i32 {
    match root {
        None => 0,
        Some(node) => {
            let node = node.borrow();
            1 + max_depth(&node.left).max(max_depth(&node.right))
        }
    }
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// সর্বোচ্চ গভীরতা - রিকার্সিভভাবে বাম ও ডানের সর্বোচ্চ নেওয়া
func maxDepth(root *TreeNode) int {
    if root == nil {
        return 0
    }
    leftDepth := maxDepth(root.Left)
    rightDepth := maxDepth(root.Right)
    if leftDepth > rightDepth {
        return 1 + leftDepth
    }
    return 1 + rightDepth
}
```

</details>

### Check Balanced

```cpp
bool is_balanced(TreeNode* root) {
    std::function<int(TreeNode*)> height = [&](TreeNode* node) -> int {
        if (!node) return 0;
        int left_h = height(node->left);
        int right_h = height(node->right);
        if (left_h == -1 || right_h == -1 || abs(left_h - right_h) > 1) {
            return -1;
        }
        return 1 + std::max(left_h, right_h);
    };
    
    return height(root) != -1;
}
```

<details>
<summary>🐍 Python</summary>

```python
# ব্যালেন্সড ট্রি চেক - বাম ও ডান সাবট্রির উচ্চতার পার্থক্য সর্বোচ্চ ১
def is_balanced(root: Optional[TreeNode]) -> bool:
    def height(node):
        if not node:
            return 0
        left_h = height(node.left)
        right_h = height(node.right)
        # -১ মানে আনব্যালেন্সড
        if left_h == -1 or right_h == -1 or abs(left_h - right_h) > 1:
            return -1
        return 1 + max(left_h, right_h)
    
    return height(root) != -1
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// ব্যালেন্সড ট্রি যাচাই - প্রতিটি নোডে বাম-ডান উচ্চতার পার্থক্য ১ এর বেশি নয়
fn is_balanced(root: &TreeNodeRef) -> bool {
    fn height(node: &TreeNodeRef) -> i32 {
        match node {
            None => 0,
            Some(n) => {
                let n = n.borrow();
                let left_h = height(&n.left);
                let right_h = height(&n.right);
                if left_h == -1 || right_h == -1 || (left_h - right_h).abs() > 1 {
                    return -1;
                }
                1 + left_h.max(right_h)
            }
        }
    }
    height(root) != -1
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// ব্যালেন্সড ট্রি চেক - O(n) সময়ে একবার ট্রাভার্স করে যাচাই
func isBalanced(root *TreeNode) bool {
    var height func(node *TreeNode) int
    height = func(node *TreeNode) int {
        if node == nil {
            return 0
        }
        leftH := height(node.Left)
        rightH := height(node.Right)
        
        diff := leftH - rightH
        if diff < 0 {
            diff = -diff
        }
        
        if leftH == -1 || rightH == -1 || diff > 1 {
            return -1
        }
        if leftH > rightH {
            return 1 + leftH
        }
        return 1 + rightH
    }
    return height(root) != -1
}
```

</details>

### Validate BST

```cpp
// #include <climits>

bool is_valid_bst(TreeNode* root, long min_val = LONG_MIN, long max_val = LONG_MAX) {
    if (!root) return true;
    if (root->val <= min_val || root->val >= max_val) return false;
    return is_valid_bst(root->left, min_val, root->val) &&
           is_valid_bst(root->right, root->val, max_val);
}
```

<details>
<summary>🐍 Python</summary>

```python
# BST যাচাই - প্রতিটি নোড তার অনুমোদিত রেঞ্জের মধ্যে আছে কিনা চেক
def is_valid_bst(root: Optional[TreeNode], min_val=float('-inf'), max_val=float('inf')) -> bool:
    if not root:
        return True
    if root.val <= min_val or root.val >= max_val:
        return False
    # বাম সাবট্রির সব মান রুটের চেয়ে ছোট হতে হবে
    # ডান সাবট্রির সব মান রুটের চেয়ে বড় হতে হবে
    return (is_valid_bst(root.left, min_val, root.val) and
            is_valid_bst(root.right, root.val, max_val))
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// BST ভ্যালিডেশন - প্রতিটি নোডের মান নির্দিষ্ট সীমার মধ্যে থাকতে হবে
fn is_valid_bst(root: &TreeNodeRef) -> bool {
    fn validate(node: &TreeNodeRef, min_val: i64, max_val: i64) -> bool {
        match node {
            None => true,
            Some(n) => {
                let n = n.borrow();
                let val = n.val as i64;
                if val <= min_val || val >= max_val {
                    return false;
                }
                validate(&n.left, min_val, val) && validate(&n.right, val, max_val)
            }
        }
    }
    validate(root, i64::MIN, i64::MAX)
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
import "math"

// BST যাচাই - রেঞ্জ ট্র্যাক করে প্রতিটি নোড চেক করা
func isValidBST(root *TreeNode) bool {
    var validate func(node *TreeNode, minVal, maxVal int64) bool
    validate = func(node *TreeNode, minVal, maxVal int64) bool {
        if node == nil {
            return true
        }
        val := int64(node.Val)
        if val <= minVal || val >= maxVal {
            return false
        }
        return validate(node.Left, minVal, val) && validate(node.Right, val, maxVal)
    }
    return validate(root, math.MinInt64, math.MaxInt64)
}
```

</details>

### Lowest Common Ancestor (LCA)

```cpp
TreeNode* lca(TreeNode* root, TreeNode* p, TreeNode* q) {
    if (!root || root == p || root == q) return root;
    
    TreeNode* left = lca(root->left, p, q);
    TreeNode* right = lca(root->right, p, q);
    
    if (left && right) return root;
    return left ? left : right;
}
```

<details>
<summary>🐍 Python</summary>

```python
# সর্বনিম্ন সাধারণ পূর্বপুরুষ - দুটি নোডের সবচেয়ে কাছের সাধারণ ancestor
def lca(root: Optional[TreeNode], p: TreeNode, q: TreeNode) -> Optional[TreeNode]:
    if not root or root == p or root == q:
        return root
    
    # বাম এবং ডান সাবট্রিতে p এবং q খোঁজা
    left = lca(root.left, p, q)
    right = lca(root.right, p, q)
    
    # যদি দুদিকেই পাওয়া যায়, তাহলে বর্তমান নোডই LCA
    if left and right:
        return root
    return left if left else right
```

</details>

<details>
<summary>🦀 Rust</summary>

```rust
// LCA খোঁজা - দুটি নোডের সবচেয়ে নিকটতম সাধারণ পূর্বপুরুষ
fn lca(root: TreeNodeRef, p: i32, q: i32) -> TreeNodeRef {
    match root {
        None => None,
        Some(ref node) => {
            let n = node.borrow();
            if n.val == p || n.val == q {
                return root.clone();
            }
            
            let left = lca(n.left.clone(), p, q);
            let right = lca(n.right.clone(), p, q);
            
            match (&left, &right) {
                (Some(_), Some(_)) => root.clone(),
                (Some(_), None) => left,
                (None, Some(_)) => right,
                (None, None) => None,
            }
        }
    }
}
```

</details>

<details>
<summary>🐹 Go</summary>

```go
// LCA - দুটি নোড p এবং q এর সবচেয়ে কাছের সাধারণ ancestor খোঁজা
func lowestCommonAncestor(root, p, q *TreeNode) *TreeNode {
    if root == nil || root == p || root == q {
        return root
    }
    
    // বাম এবং ডান সাবট্রিতে রিকার্সিভ সার্চ
    left := lowestCommonAncestor(root.Left, p, q)
    right := lowestCommonAncestor(root.Right, p, q)
    
    // দুদিকেই পাওয়া গেলে বর্তমান নোড হলো LCA
    if left != nil && right != nil {
        return root
    }
    if left != nil {
        return left
    }
    return right
}
```

</details>

---

## 📝 প্র্যাকটিস প্রবলেম

| # | প্রবলেম | ডিফিকাল্টি |
|---|---------|-----------|
| 1 | [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | Easy |
| 2 | [Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/) | Easy |
| 3 | [Validate BST](https://leetcode.com/problems/validate-binary-search-tree/) | Medium |
| 4 | [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) | Medium |
| 5 | [Lowest Common Ancestor](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) | Medium |
