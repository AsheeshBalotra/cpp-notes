# STL Internals Notes (DSA interviews)

## Table of contents

- [1. Container layouts at a glance: contiguous vs node-based](#1-container-layouts-at-a-glance-contiguous-vs-node-based)
- [2. How `std::vector` stores and grows its elements](#2-how-stdvector-stores-and-grows-its-elements)
	- [2.1 How elements are stored](#21-how-elements-are-stored)
	- [2.2 How it grows](#22-how-it-grows)
	- [2.3 What breaks when it grows](#23-what-breaks-when-it-grows)
	- [2.4 Inserting and erasing at an index](#24-inserting-and-erasing-at-an-index)
- [3. How `std::string` stores and grows its characters](#3-how-stdstring-stores-and-grows-its-characters)
	- [3.3 What breaks when it grows](#33-what-breaks-when-it-grows)
- [4. How `std::deque` stores its elements](#4-how-stddeque-stores-its-elements)
	- [4.1 How elements are stored](#41-how-elements-are-stored)
	- [4.4 Where it loses to a vector](#44-where-it-loses-to-a-vector)
	- [4.5 Stack and queue are built on a deque](#45-stack-and-queue-are-built-on-a-deque)
- [5. How `std::list` and `std::forward_list` store elements](#5-how-stdlist-and-stdforward_list-store-elements)
	- [5.1 How elements are stored](#51-how-elements-are-stored)
- [6. Trees: from a general tree to a red-black tree](#6-trees-from-a-general-tree-to-a-red-black-tree)
	- [6.5 Binary search tree](#65-binary-search-tree)
	- [6.6 Balanced BST](#66-balanced-bst)
- [7. How `std::set` and `std::map` store elements](#7-how-stdset-and-stdmap-store-elements)
	- [7.1 How elements are stored](#71-how-elements-are-stored)
	- [7.2 How a red-black tree stays balanced](#72-how-a-red-black-tree-stays-balanced)
	- [7.3 `multiset` and `multimap`](#73-multiset-and-multimap)
- [8. How `std::unordered_map` and `std::unordered_set` store elements](#8-how-stdunordered_map-and-stdunordered_set-store-elements)
	- [8.2 The bucket array](#82-the-bucket-array)
	- [8.3 Choosing a bucket: the hash function](#83-choosing-a-bucket-the-hash-function)
	- [8.4 Collisions: the chain in a bucket](#84-collisions-the-chain-in-a-bucket)
	- [8.6 Rehash: keeping chains short](#86-rehash-keeping-chains-short)
	- [8.9 When it is slow](#89-when-it-is-slow)
- [9. Related notes](#9-related-notes)

---

**Abbreviations**
- **SSO:** small string optimisation

---

## 1. Container layouts at a glance: contiguous vs node-based

**Random access:** reaching element `i` by position in O(1), with `c[i]` or `it + n`.

**Node-based container:** every element sits in its own heap block (a node), joined to the others by pointers.

This file and `Notes_containers.md` use the same grouping. `vector`, `string` and `deque` have random access (sections 2 to 4 here). `list`, the tree containers and the hash containers do not (sections 5 to 8).

Layout and allocation of each container:

| Container                            | Layout                                            | Allocates                                            | `c[i]` | Iterator      |
|--------------------------------------|---------------------------------------------------|------------------------------------------------------|--------|---------------|
| `vector`                             | one contiguous block                              | a bigger block when full, and every element moves    | yes    | random access |
| `string`                             | one contiguous block; short strings in the object | like `vector`; a short string uses no heap           | yes    | random access |
| `deque`                              | fixed-size blocks and a table of pointers         | one block when the end block fills; elements stay    | yes    | random access |
| `list`                               | one node per element, two links each              | one node per insert; nothing moves                   | no     | bidirectional |
| `forward_list`                       | one node per element, one link each               | one node per insert; nothing moves                   | no     | forward       |
| `set`, `map`, `multiset`, `multimap` | one red-black tree node per element               | one node per insert; nothing moves                   | no     | bidirectional |
| `unordered_set`, `unordered_map`     | a bucket array and one node per element           | one node per insert; a bigger bucket array on rehash | no     | forward       |
| `stack`, `queue`                     | adaptors that wrap a `deque`                      | as `deque`                                           | no     | none          |
| `priority_queue`                     | an adaptor that wraps a `vector`, kept as a heap  | as `vector`                                          | no     | none          |

- Contiguous means contiguous in virtual addresses: the pages behind it can be apart in RAM. For how an allocation is placed and when it fails, see sections 4 to 6 of `Notes_memory.md`.
- Usage, method names and traps for these containers: `Notes_containers.md`. The heap behind `priority_queue`: section 1 of `Notes_heap.md`.

---

## 2. How `std::vector` stores and grows its elements

A `vector` is an array that can grow. The `vector` object itself is small, and its elements live in a separate block on the heap:
```
heap block:    [10][20][30][  ]
               ^           ^   ^
               |           |   end of capacity
               |           end (one past the last element)
               begin
```
**Size:** the number of elements stored.

**Capacity:** the number of elements the block can hold.

The object typically holds just those three pointers, so its own size stays the same however many elements it has.

### 2.1 How elements are stored

The elements sit in one **contiguous** block (side by side, with no gaps). C++ guarantees this, so `v[i]` is the start address plus `i` elements, which is O(1).

Neighbouring elements are exactly one element apart:
```cpp
vector<int> v = {10, 20, 30};
bool adjacent = (&v[1] == &v[0] + 1);    // true
```
- Contiguous refers to virtual addresses: the memory pages behind the block can be apart in RAM.
- Only the element objects are in the block. A long `string` element keeps its characters in a separate heap block.

### 2.2 How it grows

With spare capacity, `push_back` writes into the next slot and nothing moves. When the block is full, it cannot be stretched in place, because the memory after it may be in use. So the vector moves every element to a bigger block:
```
full:    old block  [10][20]
grow:    new block  [10][20][30][  ]     (elements copied or moved across)
free:    old block  released             (addresses you saved still point here)
```
Capacity after each `push_back` on an empty vector, for a library that doubles it:
```cpp
vector<int> v;
for (int i = 1; i <= 5; i++) {
    v.push_back(i);
    cout << v.capacity() << " ";         // 1 2 4 4 8
}
```
- Common libraries double the capacity. The standard does not fix the growth factor.
- One growth costs O(n), but doubling keeps n calls at O(n) in total, so `push_back` is amortised O(1): constant on average.
- `v.reserve(n)` makes room for `n` elements up front, so nothing moves until the size passes `n`.

### 2.3 What breaks when it grows

The vector updates its own pointers, not the addresses you saved. Everything pointing into the old block is invalidated.

**Invalidated:** a reference, pointer or iterator that no longer points at a valid element, because the element moved or was removed. Using it is undefined behaviour: it may read garbage, crash, or seem to work.

What is still usable after the vector moves:

| What you saved                          | After the move |
|-----------------------------------------|----------------|
| pointer to an element, or `v.data()`    | invalid        |
| reference to an element                 | invalid        |
| iterator, including `begin()` / `end()` | invalid        |
| index                                   | still valid    |
| pointer or reference to `v` itself      | still valid    |

A reference taken before the vector grows:
```cpp
vector<int> v = {1, 2, 3};     // capacity() is typically 3: no spare room
int& first = v[0];
v.push_back(4);                // every element moves to new memory
// first still points at the old memory: reading it is undefined behaviour
```

> [!WARNING]
> Do not `push_back` to a vector while a range-`for` loop or an iterator walks over it. If the vector grows, the loop goes on reading the old, freed memory.

A range-`for` loop reads `begin()` and `end()` once, so growing the vector inside it goes wrong:
```cpp
vector<int> v = {1, 2, 3};
for (int x : v)
    if (x % 2 == 1) v.push_back(x * 10);     // undefined behaviour once v moves
```
**Fix:** save the size first, and use indexes:
```cpp
vector<int> v = {1, 2, 3};
const size_t n = v.size();
for (size_t i = 0; i < n; i++)
    if (v[i] % 2 == 1) v.push_back(v[i] * 10);     // {1, 2, 3, 10, 30}
```
A function that hands out the address of an element fails later, at a different line:
```cpp
struct Port { string name; bool up = false; };
vector<Port> ports;

Port* add(const string& name) {
    ports.push_back({name});
    return &ports.back();                // address inside the vector's block
}

int main() {
    Port* a = add("eth0");
    add("eth1");                         // ports grows, so eth0 moves
    a->up = true;                        // writes into freed memory
}
```
**Fix:** store `unique_ptr`s. Growth then moves only the pointers, and each `Port` stays where it is:
```cpp
vector<unique_ptr<Port>> ports;

Port* add(const string& name) {
    ports.push_back(make_unique<Port>(Port{name}));
    return ports.back().get();           // valid until this Port is destroyed
}
```
- To keep references while adding up to `n` elements, call `v.reserve(n)` first. Or store indexes instead: an index stays valid when the vector moves.

- Code with these bugs may seem to work. Building with `-fsanitize=address` reports `heap-use-after-free` when the freed memory is used.

### 2.4 Inserting and erasing at an index

`v.insert(v.begin() + i, x)` puts `x` at index `i`. The elements are contiguous, so there is no gap to use: every element from index `i` to the end first moves one slot to the right. `erase` does the reverse, and moves every element after the removed one a slot to the left.
```
v = {10, 20, 30, 40}, then v.insert(v.begin() + 1, 99)

before:   [10][20][30][40][  ]
shift:    [10][  ][20][30][40]     the 3 elements from index 1 on move right
after:    [10][99][20][30][40]     the new value goes into the gap
```
The cost is the number of elements after the position, so it is O(n):

| Operation                                  | Cost              | Why                                              |
|--------------------------------------------|-------------------|--------------------------------------------------|
| `push_back`, `pop_back` (the end)          | O(1) amortised    | nothing moves, apart from a growth (section 2.2) |
| `insert`, `erase` at index `i`             | O(n - i), so O(n) | the `n - i` elements after `i` shift one slot    |
| `insert`, `erase` at `begin()` (the front) | O(n)              | all `n` elements shift                           |

- Near the end it is cheap, near the front it is not. In big-O terms it is O(n) either way, so a vector is the wrong choice when you insert or erase in the middle often.
- For simple types the shift is usually one fast block copy, so the constant is small, but the cost still grows with `n`.
- If the vector is full, `insert` also grows it first, and every element moves to the new block.
- `insert` and `erase` invalidate the iterators and references from the position to the end, and all of them if the vector grows (section 2.3).
- `string` works the same way: `s.insert(1, "XY")` turns `"abcd"` into `"aXYbcd"` by shifting the characters after index 1, so it is O(n).
- `list` inserts in O(1) once you hold the iterator (section 5), and `deque` inserts at both ends in O(1) (section 4).

**Trap:** inserting at the front in a loop is O(n²), because each call shifts every element already there. It makes about n²/2 element moves in total.
```cpp
vector<int> v;
for (int i = 0; i < n; i++) v.insert(v.begin(), i);    // O(n²)
```
**Fix:** `push_back` the values and call `reverse` once, which is O(n), or use a `deque` and `push_front`.
```cpp
vector<int> v;
for (int i = 0; i < n; i++) v.push_back(i);
reverse(v.begin(), v.end());                           // O(n) in total
```

---

## 3. How `std::string` stores and grows its characters

Inside, a `string` works the same way as a `vector`: it tracks a size and a capacity, keeps its characters in one **contiguous** block, and moves them to a bigger block when that one is full. For the shared parts, see section 2.

It is its own class, not a `vector` underneath, and it adds two things:
- **Null terminator (`'\0'`):** a zero byte kept after the last character. `size()` does not count it.
- **SSO:** a short string keeps its characters inside the string object, so nothing is allocated on the heap.

`c_str()` returns a pointer to the characters, ending in `'\0'`, for functions that expect C text.

### 3.1 How characters are stored

The same object is used in one of two ways:
```
short:   s [ e t h 0 \0 . . . unused . . . | size ]          (no heap)

long:    s [ pointer | size | capacity ]
              |
              +--> heap: [ e t h e r n e t ... \0 ]
```
The standard does not require SSO. Common libraries keep strings of up to about 15 to 22 characters inside the object, depending on the library.

- The characters are never split between the object and the heap.
- "Inside the object" means wherever the object is: the stack for a local, data or BSS for a global, the heap for a string stored in a `vector`.
- `string s = "eth0";` copies the literal's characters into `s`. The literal stays in the read-only text area, so changing `s[0]` is fine.

### 3.2 How it grows

When the text no longer fits inside, the characters are copied to a heap block. The object stays where it is, and its bytes now hold the pointer, size and capacity.

Crossing the limit:
```cpp
string s = "eth0";                          // short: the characters are inside s
s += " is connected to the uplink port";   // too long to fit inside: moves to the heap
s.resize(4);                               // still on the heap
s.shrink_to_fit();                         // a request: the characters may move back inside s
```
- Further growth is usually geometric, roughly doubling each time, depending on the library.
- A string that gets shorter usually keeps its heap block. `shrink_to_fit` is only a request.
- The heap block is freed when the string is destroyed.
- As with a vector, `reserve(n)` makes room up front.

### 3.3 What breaks when it grows

Pointers, references and iterators into the characters become invalid when the characters move.

> [!WARNING]
> Do not keep the pointer from `c_str()` or `data()`. Changing the string can leave it pointing at old or reused bytes.

A short string that moves to the heap:
```cpp
string name = "eth0";
const char* p = name.c_str();                    // points inside the object
name += " is connected to the uplink port";      // moves to the heap
cout << p;                                       // undefined behaviour
```
- This may print garbage, and AddressSanitizer reports nothing here: `p` still points into `name`, which is valid memory, but its bytes now hold other data.
- When a string already on the heap moves to a bigger block, the old block is freed, and AddressSanitizer reports `heap-use-after-free`.

**Fix:** call `c_str()` at the moment you need it:
```cpp
cout << name.c_str();
```

---

## 4. How `std::deque` stores its elements

A `deque` (double-ended queue) can add and remove elements at both ends in O(1), and still reads `d[i]` in O(1).

### 4.1 How elements are stored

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

Real blocks are much larger, and their size depends on the library.

### 4.2 Fetching an element

Reading `d[i]` takes two steps: find the block, then the slot inside it. The empty slots at the front are counted too.

`d[5]` in the picture above (4 per block, 2 empty slots at the front):
```
position = 2 + 5   = 7
block    = 7 / 4   = 1      (second block)
slot     = 7 % 4   = 3      (fourth slot)
d[5]              -> 50
```
- It is O(1), but one step more than a vector, which computes `start + i`.

### 4.3 Where it wins over a vector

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

### 4.4 Where it loses to a vector

- Elements are not contiguous: there is no `data()`, and `&d[0] + i` can run past the end of a block.
- Indexing and looping are slower in practice: an extra step, and less friendly to the CPU cache.
- It uses more memory: the `deque` object is larger than a `vector` object, and there is also the table and the spare slots.
- There is no `reserve()`.

What invalidates in a deque:

| Operation           | Iterators           | References and pointers |
|---------------------|---------------------|-------------------------|
| add at either end   | all invalid         | still valid             |
| erase at either end | only the erased one | only the erased one     |
| insert in middle    | all invalid         | all invalid             |
| erase in middle     | all invalid         | all invalid             |

- Erasing at the back also invalidates `end()`.
- **Trap:** keeping an iterator across `push_front` or `push_back`, because the reference rule looks safe. Take the iterator again after adding.

Choosing between them:
- Use a `vector` by default.
- Use a `deque` when you add or remove at both ends and still need `d[i]`.

### 4.5 Stack and queue are built on a deque

`stack` and `queue` are adaptors (section 2 of `Notes_containers.md`): they have no storage of their own. By default each one wraps a `deque`, so their elements sit in its blocks, not in one contiguous block.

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

## 5. How `std::list` and `std::forward_list` store elements

Both are linked lists and store elements the same way, in separate nodes. The difference is the number of links:
- **`list`:** a doubly linked list. Each node points to the previous and the next node.
- **`forward_list`:** a singly linked list. Each node points only to the next node.

### 5.1 How elements are stored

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

### 5.2 Main `list` functions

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

### 5.3 Main `forward_list` functions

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
- Use a `list` when you often insert, erase or move elements at positions you already hold, as in a least-recently-used cache.
- Use a `forward_list` for the same, forward only, with less memory.

**Practice:** 707 Design Linked List, 146 LRU Cache.

---

## 6. Trees: from a general tree to a red-black tree

Each type adds a rule to the one before:
```
tree  →  N-ary (limit N)  →  binary (N = 2)  →  BST (ordered)  →  red-black (ordered and short)
```
For ancestor, descendant and lowest common ancestor, see section 6 of `CplusNotes.md`.

### 6.1 Tree words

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

### 6.2 General tree

A node can have any number of children, as in the picture above. Folders on a disk form a general tree.
```cpp
struct Node {
    std::string name;
    std::vector<Node*> children;
};
```

### 6.3 N-ary tree

A node has at most `N` children, where `N` is a fixed limit. Some problems say "N-ary" for any number of children.

A trie for words (208), with at most one child per letter:
```cpp
struct TrieNode {
    TrieNode* child[26] = {};     // at most 26
};
```

### 6.4 Binary tree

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

### 6.5 Binary search tree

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
- Inorder (left, node, right) gives the values sorted: `1 3 6 8 10 14`. Code and BST validation: section 9 of `CplusNotes.md`.

**Duplicate values:** can two nodes be equal? 
By the usual definition, no. The rule is strict: left < node < right. `set` and `map` keep keys unique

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

### 6.6 Balanced BST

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

## 7. How `std::set` and `std::map` store elements

The common libraries build `set`, `map`, `multiset` and `multimap` on the same red-black tree code. The standard asks only for sorted order and O(log n). For key checks, `m[key]` and iterators, see sections 7 to 11 of `Notes_containers.md`.

### 7.1 How elements are stored

**Node:** one heap block holding the links, the colour and one element.
```
set node:    [ parent | left | right | colour | key ]
map node:    [ parent | left | right | colour | key, value ]
```
- Each node is one contiguous block. The tree as a whole is not contiguous: every node is a separate allocation, joined by pointers.
- Nodes never move, so inserting invalidates nothing, and erasing invalidates only the erased element.
- Keys are read-only, because changing one could break the order. In a `map`, the value can change.

A key cannot be changed in place:
```cpp
set<int> s = {10, 20};
// *s.begin() = 5;               // does not compile
s.erase(10);
s.insert(5);                     // 5 20
```

### 7.2 How a red-black tree stays balanced

**Red-black tree:** a binary search tree that colours each node red or black, and uses the colours to stay short.

A plain BST fed sorted keys becomes a straight line with O(n) search (section 6.6). A red-black tree prevents that with three rules:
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

### 7.3 `multiset` and `multimap`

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

## 8. How `std::unordered_map` and `std::unordered_set` store elements

Both are hash tables: `unordered_map` stores keys with values, `unordered_set` only keys. Each step below leads to the next:
```
bucket array  →  hash picks a bucket  →  collisions form chains  →  search a chain →  too crowded  →  rehash  →  chains stay short  →  O(1) average
```
For `map` vs `unordered_map`, key types and writing a hash, see section 8 of `Notes_containers.md`.

### 8.1 The idea: split the keys into groups

Finding a key in one long list means checking the keys one by one: O(n). If the keys are split into many small groups, and the key itself says which group it is in, only that group has to be searched. Each group is a bucket.

### 8.2 The bucket array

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

### 8.3 Choosing a bucket: the hash function

**Hash function:** turns a key into a number.
```
index = hash(key) % bucket_count
```
With 5 buckets (assuming the hash of an `int` is the number itself, as in common libraries):
```
12 % 5   -> 2
 7 % 5   -> 2
22 % 5   -> 2
 3 % 5   -> 3
15 % 5   -> 0
```
Three keys got the same index.

### 8.4 Collisions: the chain in a bucket

**Collision:** different keys landing in the same bucket.

**Chaining:** the colliding keys are linked one after another in that bucket, as `12`, `7` and `22` are above. The order inside a chain does not matter.

Another design, open addressing, keeps the elements in the array and tries another slot on a collision. It uses the cache better, but the standard containers use chaining.

### 8.5 Finding a key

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

### 8.6 Rehash: keeping chains short

**Load factor:** number of keys / number of buckets.

**Rehash:** moving to a bigger bucket array and placing every key again.

A rehash happens when an insert would push the load factor above `max_load_factor()`, which is 1.0 by default. It does not happen just because one bucket gets a second node.

For example, starting with 5 buckets (a library may choose other counts):
```
keys   buckets   contents
 3        5      [2] 22 7 12                                  3 in one bucket, no rehash
 5        5      [0] 15  [2] 22 7 12  [3] 3                   load 1.0, still allowed
 6       11      [0] 22  [1] 12  [3] 3  [4] 15  [7] 40 7      inserting 40 caused a rehash
```
The long chain split up, because `% 11` gives different indexes from `% 5`.
- As keys increase, buckets increase too, so the average chain holds at most about one key. That is why insert, find and erase are O(1) on average.
- One rehash costs O(n), but it is rare. The bucket count roughly doubles each time, and the exact steps depend on the library.
- `reserve(n)` makes room for `n` keys up front, which avoids repeated rehashing.
- A rehash invalidates iterators, but not references or pointers to elements, because the nodes are only relinked. Erasing invalidates only the erased element.

### 8.7 Buckets compared with keys

With the default limit, there are at least as many buckets as keys. This follows from the setting, and is not a fixed law:
```cpp
unordered_set<int> t;
t.max_load_factor(4.0f);                     // allow about 4 keys per bucket
for (int i = 0; i < 40; i++) t.insert(i);    // fewer buckets than keys
```
- More buckets than keys does not mean one key per bucket: some stay empty while others hold several.
- Erasing keys does not normally shrink the bucket array.

A short average is only useful if the keys are spread out.

### 8.8 Spreading keys evenly

A good hash function:
- gives equal keys the same number, every time
- uses all parts of the key
- gives different keys different numbers as often as possible

Two ways to hash a point:

| Hash         | `(1,2)` | `(2,1)` | Result     |
|--------------|---------|---------|------------|
| `x + y`      | 3       | 3       | collide    |
| `x * 31 + y` | 33      | 63      | stay apart |

A prime bucket count helps when the keys share a pattern:
```
keys 10, 20, 30, 40, 50
% 10   -> 0, 0, 0, 0, 0       all in one bucket
% 11   -> 10, 9, 8, 7, 6      all separate
```
Even spreading is likely with a good hash, but never guaranteed.

### 8.9 When it is slow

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

---

## 9. Related notes

- [`Notes_containers.md`](Notes_containers.md): usage and traps of these containers
- [`Notes_heap.md`](Notes_heap.md): `priority_queue`
- [`Notes_memory.md`](Notes_memory.md): the process memory model
