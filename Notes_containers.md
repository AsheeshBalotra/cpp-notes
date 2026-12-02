# Containers Notes (DSA interviews)

Which method adds, removes and reads an element in each STL container, and why the names differ. Also `->` and `.`, and how `deque`, `list`, `set`, `map` and the unordered containers work inside, and the tree types. Related: `Notes_maps.md` (`insert` vs `m[k]`), `Notes_heap.md` (`priority_queue`), `Notes_vectors.md` (iterators).

## 1. `push` or `insert`?

**Container adaptor:** a wrapper that limits an underlying container to a few operations. `stack`, `queue` and `priority_queue` are adaptors. By default `stack` and `queue` sit on a `deque`, and `priority_queue` sits on a `vector`.

**The rule:** `push` is for containers where you choose the end, and `insert` is for containers where the container (or an iterator) decides the position.
- **`push` / `pop`:** the adaptors. You can only put an element in and take one out, and the container decides which one comes out (the last, the first, or the largest).
- **`push_back` / `push_front`:** `deque` and `list`, where you choose the end. `vector` has only `push_back`.
- **`insert(it, x)`:** `vector`, `deque` and `list`, where you choose the position with an iterator.
- **`insert(x)`:** `set` and `map` (and their `unordered_` versions). The container places the element by sorted order or by hash, so you give only the value.

What each container has:

| Container              | Add                                        | Remove                               | Look at                   |
|------------------------|--------------------------------------------|--------------------------------------|---------------------------|
| `stack`                | `push`                                     | `pop`                                | `top`                     |
| `queue`                | `push` (to the back)                       | `pop` (from the front)               | `front`, `back`           |
| `priority_queue`       | `push`                                     | `pop`                                | `top`                     |
| `vector`               | `push_back`, `insert(it, x)`               | `pop_back`, `erase(it)`              | `[]`, `front`, `back`     |
| `deque`                | `push_back`, `push_front`, `insert(it, x)` | `pop_back`, `pop_front`, `erase(it)` | `[]`, `front`, `back`     |
| `list`                 | `push_back`, `push_front`, `insert(it, x)` | `pop_back`, `pop_front`, `erase(it)` | `front`, `back` (no `[]`) |
| `set`, `unordered_set` | `insert(x)`                                | `erase(x)`                           | `find`, `count`           |
| `map`, `unordered_map` | `insert({k, v})`, `m[k] = v`               | `erase(k)`                           | `find`, `m[k]`            |

One use of each:
```cpp
stack<int> st;           st.push(1); st.push(2);                 // st.top()   -> 2
queue<int> q;            q.push(1);  q.push(2);                  // q.front()  -> 1
priority_queue<int> pq;  pq.push(1); pq.push(2);                 // pq.top()   -> 2
deque<int> d;            d.push_front(1); d.push_back(2);        // d          -> 1 2
list<int> l = {1, 3};    l.insert(next(l.begin()), 2);           // l          -> 1 2 3
set<int> s;              s.insert(5);
```

`emplace`, `emplace_back` and `emplace_front` follow the same position rules as `insert`, `push_back` and `push_front`. They build the element in place from its constructor arguments, so you skip a copy.

### Cost

```
push / pop on stack, queue          O(1)
push / pop on priority_queue        O(log n)
push_back / pop_back                O(1)    (vector: amortized)
insert / erase in the middle        O(n) on vector and deque, O(1) on list if you already hold the iterator
set / map insert                    O(log n)
unordered_set / unordered_map       O(1) average
```

- Finding the position in a `list` is still O(n), so a middle insert is O(1) only when you already have the iterator.
- `vector` has no `push_front`, because it would shift every element. Use a `deque`.

### Traps

- **Trap:** the wrong method name does not compile. Each of these gives `no member named ... in ...`:
```
priority_queue<int> p; p.insert(1)      -> no member named 'insert'
stack<int> p;          p.insert(1)      -> no member named 'insert'
vector<int> p;         p.push_front(1)  -> no member named 'push_front'
set<int> p;            p.push_back(1)   -> no member named 'push_back'
queue<int> p;          p.push_front(1)  -> no member named 'push_front'
```
- **Trap:** `top()`, `front()` and `back()` on an empty container are undefined behaviour. Check `empty()` first. On an empty `stack`, the crash shows up inside `stl_deque.h`, because the `stack` sits on a `deque`.
- **Trap:** `pop()` returns nothing for `stack`, `queue` and `priority_queue`. Read the value with `top()` or `front()`, then call `pop()`.
- **Which element comes out:** `stack` gives the last pushed (`top`), `queue` gives the first pushed (`front`), and `priority_queue` gives the largest (`top`), or the smallest with `greater`.

**Practice:** 20 Valid Parentheses, 155 Min Stack, 739 Daily Temperatures, 347 Top K Frequent Elements, 253 Meeting Rooms II.

---

## 2. `->` or `.`?

**The rule:** look at what is on the left. Use `.` on an object or a reference to one, and `->` on a pointer or an iterator.
- `p->val` is short for `(*p).val`: follow the pointer, then take the member.
- A **reference** is another name for an object, so it uses `.`. A reference to a **pointer** still uses `->`.
- An **iterator** behaves like a pointer, so a map entry is read with `it->first` and `it->second`.

| Left side | Example |
|---|---|
| Object | `n.val`, `nodes.size()` |
| Reference | `r.val`, `entry.second` |
| Pointer | `p->val` |
| Iterator | `it->second` |
| Pointer stored in a container | `nodes[0]->val` |
| Reference to a pointer | `rp->val` |
| Pointer to a pointer | `(*pp)->val` |

One program with each:
```cpp
#include <map>
#include <string>
#include <vector>

struct Node { int val; };

int main() {
    Node n{5};
    Node& r = n;
    Node* p = &n;
    int a = n.val + r.val + p->val;               // object, reference, pointer

    std::map<std::string, int> age{{"Asha", 25}};
    auto it = age.find("Asha");
    if (it != age.end()) a += it->second;         // iterator: ->

    for (auto& entry : age) a += entry.second;    // reference to a pair: .

    std::vector<Node*> nodes{p};
    a += nodes[0]->val;                           // the element is a pointer: ->
    a += nodes.back()->val;                       // . on the vector, -> on the element
    return a == 75 ? 0 : 1;
}
```

### Traps

- **Trap:** `*p.val` means `*(p.val)`, not `(*p).val`. Use `p->val`.
- **Trap:** `it->second` on `end()` is undefined behaviour. Check `it != m.end()` first.
- **Trap:** `->` on a null pointer is undefined behaviour and usually crashes.
- A smart pointer uses both: `s->val` reaches the object, and `s.reset()` acts on the smart pointer.

**Practice:** 206 Reverse Linked List, 203 Remove Linked List Elements.

---

## 3. STL: inside `std::deque`

A `deque` (double-ended queue) can add and remove elements at both ends in O(1), and still reads `d[i]` in O(1).

### 3.1 How elements are stored

**Block:** a fixed-size piece of heap memory that holds several elements.

**Block table:** an array of pointers, one for each block.

A deque uses many blocks, and the table records where each one is (4 elements per block, for the picture):
```
block table          blocks on the heap
  [ ptr ] ------->   [  ][  ][ 5][10]      (spare room at the front)
  [ ptr ] ------->   [20][30][40][50]
  [ ptr ] ------->   [60][  ][  ][  ]      (spare room at the back)
```

What is contiguous:
- Each block is one contiguous piece of memory.
- The block table is a contiguous array of pointers.
- The deque as a whole is not contiguous: the blocks are separate allocations.

How it grows:
- An element added at an end goes into a spare slot.
- When the end block is full, one new block is allocated and entered in the table.
- Existing elements do not move. If the table fills up, only the pointers are copied to a bigger table.

Real block sizes are much larger and depend on the library: with Clang on macOS a block holds 1024 `int`s (4096 bytes). With GCC it is typically 128 `int`s (512 bytes).

### 3.2 Fetching an element

Reading `d[i]` takes two steps: find the block, then the slot inside it. The empty slots at the front are counted too.

`d[5]` in the picture above (4 per block, 2 empty slots at the front):
```
position = 2 + 5   = 7
block    = 7 / 4   = 1      (second block)
slot     = 7 % 4   = 3      (fourth slot)
d[5]              -> 50
```

- It is O(1), but one step more than a vector, which computes `start + i`.

### 3.3 Where it wins over a vector

- `push_front` and `pop_front` are O(1). Inserting at the front of a vector shifts every element: O(n).
- Growth never moves the existing elements, so there is no costly copy of everything.
- It does not need one large contiguous piece of memory.
- References and pointers to elements stay valid after adding at either end.

A reference that survives growth at both ends:
```cpp
deque<int> d = {10, 20, 30};
int& first = d[0];
d.push_front(5);
d.push_back(40);          // first is still 10, while d[0] is now 5
```

### 3.4 Where it loses to a vector

- Elements are not contiguous: there is no `data()`, and `&d[0] + i` can run past the end of a block.
- Indexing and looping are slower in practice: an extra step, and less friendly to the CPU cache.
- It uses more memory. With Clang on macOS, `sizeof` is 48 for a deque and 24 for a vector, before counting the table and spare slots.
- There is no `reserve()`.

What invalidates in a deque:

| Operation           | Iterators                   | References and pointers |
|---------------------|-----------------------------|-------------------------|
| add at either end   | all invalid                 | still valid             |
| erase at either end | only the erased one         | only the erased one     |
| insert in middle    | all invalid                 | all invalid             |
| erase in middle     | all invalid                 | all invalid             |

- Erasing at the back also invalidates `end()`.
- **Trap:** keeping an iterator across `push_front` or `push_back`, because the reference rule looks safe. Take the iterator again after adding.

Choosing between them:
- Use a `vector` by default.
- Use a `deque` when you add or remove at both ends and still need `d[i]`.

### 3.5 Stack and queue are built on a deque

`stack` and `queue` are adaptors (section 1): they have no storage of their own. By default each one wraps a `deque`, so their elements sit in its blocks, not in one contiguous block.

| Adaptor          | Default storage | Adds at    | Removes from |
|------------------|-----------------|------------|--------------|
| `stack`          | `deque`         | back       | back         |
| `queue`          | `deque`         | back       | front        |
| `priority_queue` | `vector`        | heap order | top          |

Why a `deque`:
- A `queue` removes from the front, which a deque does in O(1). A vector has no `pop_front`.
- A `stack` works only at the back, so a vector also works. With a deque, growth does not move the existing elements.

Choosing the underlying container:
```cpp
stack<int> a;                    // on a deque
stack<int, vector<int>> b;       // on a vector: one contiguous block
queue<int, list<int>> c;         // on a list
```

- **Trap:** `queue<int, vector<int>>` is no use: calling `pop()` does not compile, because a vector has no `pop_front`.

**Practice:** 239 Sliding Window Maximum.

---

## 4. STL: inside `std::list` and `std::forward_list`

Both are linked lists and store elements the same way, in separate nodes. The difference is the number of links:
- **`list`:** a doubly linked list. Each node points to the previous and the next node.
- **`forward_list`:** a singly linked list. Each node points only to the next node.

### 4.1 How elements are stored

**Node:** a small block of heap memory holding one element and the links to its neighbours.

```
list            [prev|10|next] <--> [prev|20|next] <--> [prev|30|next]
forward_list    [10|next] -------> [20|next] -------> [30|next]
```

- Every node is a separate allocation, so the elements are not contiguous.
- Insert or erase is O(1) when you already hold the iterator, because only links change. Finding the position is O(n).
- There is no `[]`.
- Adding elements invalidates nothing. Erasing invalidates only the erased element.
- The links cost memory (two pointers per node in a `list`, one in a `forward_list`), and looping uses the CPU cache poorly.

### 4.2 Main `list` functions

| Function                        | What it does                       |
|---------------------------------|------------------------------------|
| `push_front(x)`, `push_back(x)` | add at the front or the back       |
| `insert(it, x)`                 | add before `it`                    |
| `erase(it)`                     | remove the element at `it`         |
| `splice(pos, other, it)`        | move the node at `it` before `pos` |

All four on one list (headers `<list>`, `<algorithm>`):
```cpp
list<int> l = {20, 30};
l.push_front(10);                          // 10 20 30
l.push_back(40);                           // 10 20 30 40
auto it = find(l.begin(), l.end(), 30);    // O(n)
l.insert(it, 25);                          // 10 20 25 30 40    (it still refers to 30)
it = l.erase(it);                          // 10 20 25 40       (it now refers to 40)
l.splice(l.begin(), l, it);                // 40 10 20 25       (node moved to the front)
```

- `splice` copies and allocates nothing, and `it` stays valid. `other` can be the same list or another one.
- **Trap:** after `l.erase(it)`, the old `it` is invalid. Keep the iterator that `erase` returns.

Each part of `l.splice(pos, other, it)`:

| Name    | Plain meaning                                                  |
|---------|----------------------------------------------------------------|
| `l`     | the list the node goes into                                    |
| `pos`   | an existing element in `l`; the moved node goes just before it |
| `other` | the list the node comes from                                   |
| `it`    | the node being moved, which is in `other`                      |

- `pos` and `it` are iterators. `l` and `other` are lists.
- `l.begin()` as `pos` puts the node at the front. `l.end()` is the empty spot after the last element, so it puts the node at the back.
- `insert(pos, x)` uses `pos` the same way, but creates a new node. `splice` moves a node that already exists.
- In the range form, `l.splice(pos, other, first, last)`, `first` is the first node moved and `last` is where moving stops (`last` itself is not moved).

Moving a node from another list, then within one list:
```cpp
list<int> l = {1, 2, 3};
list<int> other = {10, 20, 30};
auto pos = next(l.begin());       // refers to 2, in l
auto it = next(other.begin());    // refers to 20, in other
l.splice(pos, other, it);         // l = 1 20 2 3     other = 10 30
l.splice(l.end(), l, it);         // l = 1 2 3 20     (to the back)
l.splice(l.begin(), l, it);       // l = 20 1 2 3     (to the front, no erase needed first)
```

### 4.3 Main `forward_list` functions

A node cannot look back, so you insert and erase after a given position.

| Function              | What it does                                    |
|-----------------------|-------------------------------------------------|
| `push_front(x)`       | add at the front                                |
| `insert_after(it, x)` | add after `it`                                  |
| `erase_after(it)`     | remove the element after `it`                   |
| `before_begin()`      | position before the first element, to change it |

All four on one list (header `<forward_list>`):
```cpp
forward_list<int> f = {20, 40};
f.push_front(10);                          // 10 20 40
auto it = next(f.begin());                 // refers to 20
f.insert_after(it, 30);                    // 10 20 30 40
f.erase_after(it);                         // 10 20 40
f.erase_after(f.before_begin());           // 20 40             (removes the first)
```

- It has no `push_back`, no `back()` and no `size()`.

Choosing:
- Use a `vector` by default.
- Use a `list` when you often insert, erase or move elements at positions you already hold, as in an LRU cache.
- Use a `forward_list` for the same, forward only, with less memory.

**Practice:** 707 Design Linked List, 146 LRU Cache.

---

## 5. Trees: from a general tree to a red-black tree

Each type adds a rule to the one before:
```
tree  →  N-ary (limit N)  →  binary (N = 2)  →  BST (ordered)  →  red-black (ordered and short)
```

For ancestor, descendant and lowest common ancestor, see section 9 of `CplusNotes.md`.

### 5.1 Tree words

**Tree:** a set of nodes joined in levels, starting from one top node, with no loops.

```
                A          <- root: the top node
              / | \
             B  C  D       <- children of A
            / \      \
           E   F      G    <- E, F, C, G are leaves
```

- **Parent / child:** `A` is the parent of `B`, and `B` is a child of `A`.
- **Leaf:** a node with no children.
- **Subtree:** a node with everything below it, such as `B, E, F`.
- **Height:** the number of steps on the longest path from the root to a leaf. Here it is 2.

### 5.2 General tree

A node can have any number of children, as in the picture above. Folders on a disk form a general tree.

```cpp
struct Node {
    std::string name;
    std::vector<Node*> children;
};
```

### 5.3 N-ary tree

A node has at most `N` children, where `N` is a fixed limit. Some problems say "N-ary" for any number of children.

A trie for words (208), with at most one child per letter:
```cpp
struct TrieNode {
    TrieNode* child[26] = {};     // at most 26
};
```

### 5.4 Binary tree

`N` is 2: each node has at most a left and a right child. There is no rule about values.

```cpp
struct TreeNode {
    int val;
    TreeNode* left;
    TreeNode* right;
};
```
```
      5
     / \
    9   2          (values can be anywhere)
   /
  7
```

- To find a value, you may have to check every node: O(n).

### 5.5 Binary search tree (BST)

A binary tree with an ordering rule for every node: everything in the left subtree is smaller, and everything in the right subtree is larger.

```
         8
       /   \
      3     10
     / \      \
    1   6      14
```

Searching for 6: at 8 go left, at 3 go right, found. Each step drops one side:
```cpp
TreeNode* find(TreeNode* root, int x) {
    while (root && root->val != x)
        root = (x < root->val) ? root->left : root->right;
    return root;                  // nullptr if not found
}
```

> [!WARNING]
> The rule covers the whole subtree, not only the direct child.

Not a BST, because 9 is on the left of 8:
```
        8
       / \
      3   10
     / \
    1   9
```

- Inorder (left, node, right) gives the values sorted: `1 3 6 8 10 14`. Code and BST validation: section 23 of `CplusNotes.md`.

**Duplicate values:** can two nodes be equal? By the usual definition, no. The rule is strict: left < node < right. `set` and `map` keep keys unique, and 98 Validate Binary Search Tree also requires strictly smaller and larger.

If duplicates are needed, the design must choose a rule:
- Store a count in the node: `value 5, count 3`. The tree stays strict.
- Allow equal values on one agreed side, such as left < node <= right. Rotations in a balanced tree can move equal values to either side, so there the rule is left <= node <= right.
- Use `multiset` or `multimap`, which allow equal keys.

What each keeps (header `<set>`):
```cpp
std::set<int> a = {5, 5, 5};          // size 1
std::multiset<int> b = {5, 5, 5};     // size 3
```

- **Trap:** in an interview, ask whether the tree can hold duplicates, and on which side.

### 5.6 Balanced BST

A BST is fast only if it is short:
```
balanced:      2              skewed:   1
              / \                        \
             1   3                        2
                                           \
        search O(log n)                     3      search O(n)
```

A balanced BST, such as the red-black tree inside `map` and `set`, rotates itself to stay short.

**Practice:** 700 Search in a Binary Search Tree, 98 Validate Binary Search Tree, 208 Implement Trie.

---

## 6. STL: inside `std::set` and `std::map`

The common libraries build `set`, `map`, `multiset` and `multimap` on the same red-black tree code. The standard asks only for sorted order and O(log n). For key checks, `m[key]` and iterators, see `Notes_maps.md`.

### 6.1 How elements are stored

**Node:** one heap block holding the links, the colour and one element.

```
set node:    [ parent | left | right | colour | key ]
map node:    [ parent | left | right | colour | key, value ]
```

- Each node is one contiguous block. The tree as a whole is not contiguous: every node is a separate allocation, joined by pointers.
- With Clang on macOS, a `set<int>` node takes 32 bytes for a 4-byte key, and the `set` object takes 24 bytes (root pointer, smallest node, size).
- Nodes never move, so inserting invalidates nothing, and erasing invalidates only the erased element.
- Keys are read-only, because changing one could break the order. In a `map`, the value can change.

A key cannot be changed in place:
```cpp
set<int> s = {10, 20};
// *s.begin() = 5;               // does not compile
s.erase(10);
s.insert(5);                     // 5 20
```

### 6.2 How a red-black tree stays balanced

**Red-black tree:** a binary search tree that colours each node red or black, and uses the colours to stay short.

A plain BST fed sorted keys becomes a straight line with O(n) search (section 5.6). A red-black tree prevents that with three rules:
1. The root is black.
2. A red node cannot have a red child.
3. Every path from the root down to an empty spot has the same number of black nodes.

The longest path is therefore at most about twice the shortest, so the height stays O(log n): at most about 40 for a million keys.

A new key is inserted as in any BST and coloured red, so no black count changes. If its parent is also red, the uncle (the parent's sibling) decides the fix:

| Uncle            | Fix                                     |
|------------------|-----------------------------------------|
| red              | recolour, then check again higher up    |
| black or missing | rotate and recolour, and the work stops |

Inserting 10, 20, 30, 40, 50 in order (`B` black, `R` red):
```
insert 30: red under red, no uncle         rotate and recolour

  10(B)                                          20(B)
     \                                          /    \
     20(R)                   ------->       10(R)    30(R)
        \
        30(R)

insert 40: uncle 10 is red                 insert 50: no uncle
recolour only                              rotate around 30

        20(B)                                      20(B)
       /     \                                    /     \
    10(B)    30(B)                             10(B)     40(B)
                \                                       /    \
                40(R)                                30(R)    50(R)
```

- A rotation changes a few pointers and keeps the sorted order.
- Search, insert and erase are O(log n). Deletion follows the same idea with more cases.
- An AVL tree is balanced more strictly: lookups can be slightly faster, but changes need more rotations.

### 6.3 `multiset` and `multimap`

The tree itself does not forbid equal keys: its rules are about colours. Uniqueness is decided by how the container inserts.

**Equal keys:** two keys where neither is less than the other.

The walk down the tree on insert:
```
set / map              x < node  -> go left
                       node < x  -> go right
                       otherwise -> equal: stop, nothing is inserted

multiset / multimap    x < node  -> go left
                       otherwise -> go right    (equal keys go after the existing ones)
```

- Each duplicate gets its own node: no count is stored.
- Rotations can move an equal key to the left, so the rule is left <= node <= right. Sorted order is unchanged, and equal keys stay next to each other.
- The colour rules still apply, so many equal keys do not make the tree a line.

Inserting 20 three times leaves an equal key on each side:
```
      20(B)
     /     \
  20(R)    20(R)
```

What changes in use:
```cpp
multiset<int> s = {20, 10, 20, 20};      // 10 20 20 20
s.count(20);                             // 3
s.erase(s.find(20));                     // removes one: 10 20 20
s.erase(20);                             // removes all: 10

multimap<string, int> m = {{"a", 1}, {"a", 2}};
auto [first, last] = m.equal_range("a");
for (auto it = first; it != last; ++it)
    cout << it->second << " ";           // 1 2
```

- Equal keys keep the order in which they were inserted.
- `count(x)` costs O(log n) plus the number of matches.
- `multimap` has no `m[key]`, because one key can have many values.

> [!WARNING]
> On a `multiset`, `erase(x)` removes every copy of `x`. To remove one, use `erase(find(x))`, after checking that `find` did not return `end()`.

**Practice:** 729 My Calendar I, 480 Sliding Window Median.

---

## 7. STL: inside `std::unordered_map` and `std::unordered_set`

Both are hash tables: `unordered_map` stores keys with values, `unordered_set` only keys. Each step below leads to the next:
```
bucket array  →  hash picks a bucket  →  collisions form chains  →  search a chain
              →  too crowded  →  rehash  →  chains stay short  →  O(1) average
```

For `map` vs `unordered_map`, key types and writing a hash, see section 2 of `Notes_maps.md`.

### 7.1 The idea: split the keys into groups

Finding a key in one long list means checking the keys one by one: O(n). If the keys are split into many small groups, and the key itself says which group it is in, only that group has to be searched. Each group is a bucket.

### 7.2 The bucket array

**Bucket:** one slot of an array. It holds a pointer to the chain of nodes in that group, or nothing.

**Node:** a separate heap block holding one key (and its value) and a link to the next node.

```
bucket array              nodes
  [0]  ------->  [15]
  [1]  null
  [2]  ------->  [12] --> [7] --> [22]
  [3]  ------->  [3]
  [4]  null
```

- The array is one contiguous block. The nodes are separate allocations.
- A bucket can have no node, one node or several.
- The library chooses the number of buckets and changes it as the table grows. `bucket_count()` returns it.
- This is the logical picture. Common libraries link all the nodes into one list, and each bucket points to its part of it.

So a key has to be turned into an index of this array.

### 7.3 Choosing a bucket: the hash function

**Hash function:** turns a key into a number.

```
index = hash(key) % bucket_count
```

With 5 buckets (for an `int`, the GCC and Clang libraries use the number itself):
```
12 % 5   -> 2
 7 % 5   -> 2
22 % 5   -> 2
 3 % 5   -> 3
15 % 5   -> 0
```

Three keys got the same index.

### 7.4 Collisions: the chain in a bucket

**Collision:** different keys landing in the same bucket.

**Chaining:** the colliding keys are linked one after another in that bucket, as `12`, `7` and `22` are above. The order inside a chain does not matter.

Another design, open addressing, keeps the elements in the array and tries another slot on a collision. It uses the cache better, but the standard containers use chaining.

### 7.5 Finding a key

The same formula says where to look. Then the nodes of that one chain are compared with `==`, one by one:
```
find 3     ->  bucket 3: 3                 1 check
find 22    ->  bucket 2: 12, 7, 22         3 checks
find 99    ->  bucket 4: empty             0 checks, not present
```

A simplified `find`:
```cpp
struct Node { int key; Node* next; };

Node* find(const vector<Node*>& buckets, int key) {
    size_t i = hash<int>()(key) % buckets.size();          // 1. jump to the bucket
    for (Node* n = buckets[i]; n != nullptr; n = n->next)  // 2. walk its chain
        if (n->key == key) return n;                       // 3. compare keys
    return nullptr;
}
```

- The hash picks the bucket, and `==` picks the exact key inside it. A key type needs both.
- Jumping to a bucket is O(1). Only the walk along the chain varies, so lookup is fast only while chains are short.

### 7.6 Rehash: keeping chains short

**Load factor:** number of keys / number of buckets.

**Rehash:** moving to a bigger bucket array and placing every key again.

A rehash happens when an insert would push the load factor above `max_load_factor()`, which is 1.0 by default. It does not happen just because one bucket gets a second node.

Starting with 5 buckets, with Clang on macOS:
```
keys   buckets   contents
 3        5      [2] 22 7 12                                  3 in one bucket, no rehash
 5        5      [0] 15  [2] 22 7 12  [3] 3                   load 1.0, still allowed
 6       11      [0] 22  [1] 12  [3] 3  [4] 15  [7] 40 7      inserting 40 caused a rehash
```

The long chain split up, because `% 11` gives different indexes from `% 5`.

- As keys increase, buckets increase too, so the average chain holds at most about one key. That is why insert, find and erase are O(1) on average.
- One rehash costs O(n), but it is rare. Counts here grew 2, 5, 11, 23, 47, 97.
- `reserve(n)` makes room for `n` keys up front, which avoids repeated rehashing.
- A rehash invalidates iterators, but not references or pointers to elements, because the nodes are only relinked. Erasing invalidates only the erased element.

### 7.7 Buckets compared with keys

With the default limit, there are at least as many buckets as keys. This follows from the setting, and is not a fixed law:
```cpp
unordered_set<int> t;
t.max_load_factor(4.0f);                     // allow about 4 keys per bucket
for (int i = 0; i < 40; i++) t.insert(i);    // fewer buckets than keys
```

- More buckets than keys does not mean one key per bucket: some stay empty while others hold several.
- Erasing keys does not normally shrink the bucket array.

A short average is only useful if the keys are spread out.

### 7.8 Spreading keys evenly

A good hash function:
- gives equal keys the same number, every time
- uses all parts of the key
- gives different keys different numbers as often as possible

Two ways to hash a point:

| Hash         | `(1,2)` | `(2,1)` | Result      |
|--------------|---------|---------|-------------|
| `x + y`      | 3       | 3       | collide     |
| `x * 31 + y` | 33      | 63      | stay apart  |

A prime bucket count helps when the keys share a pattern:
```
keys 10, 20, 30, 40, 50
% 10   -> 0, 0, 0, 0, 0       all in one bucket
% 11   -> 10, 9, 8, 7, 6      all separate
```

Even spreading is likely with a good hash, but never guaranteed.

### 7.9 When it is slow

If many keys land in one bucket, the table behaves like one long list:
```
  [2]  ------->  [12] --> [7] --> [22] --> [3] --> [15] --> ...
```

> [!WARNING]
> Lookup, insert and erase are O(1) only on average. With a poor hash function the worst case is O(n).

You can inspect the buckets of any table `m`:
```cpp
m.bucket_count();       // number of buckets
m.bucket(key);          // index of the bucket for key
m.bucket_size(0);       // number of elements in bucket 0
m.load_factor();        // size() / bucket_count()
```

**Practice:** 706 Design HashMap, 1 Two Sum, 49 Group Anagrams.
