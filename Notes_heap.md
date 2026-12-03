# Heap / Priority Queue Notes (DSA interviews)

## Table of contents

- [1. What a heap is](#1-what-a-heap-is)
- [2. Heap time and space complexity](#2-heap-time-and-space-complexity)
	- [Why building from n values is O(n)](#why-building-from-n-values-is-on)
- [3. `priority_queue` syntax: max-heap, min-heap and custom order](#3-priority_queue-syntax-max-heap-min-heap-and-custom-order)
- [4. Top K pattern: keep a heap of size k](#4-top-k-pattern-keep-a-heap-of-size-k)
- [5. `priority_queue` vs `set`](#5-priority_queue-vs-set)
- [6. Heap vs priority queue, and which structure to use](#6-heap-vs-priority-queue-and-which-structure-to-use)
- [7. Traps with `priority_queue`](#7-traps-with-priority_queue)
- [8. Related notes](#8-related-notes)

---

## 1. What a heap is

**Binary heap:** a tree where each node has at most 2 children (**binary**), and each parent is smaller than or equal to its children in a min-heap, or larger than or equal to them in a max-heap (the **heap rule**).
- The heap rule is the only rule. Siblings are not compared, so the tree is only partly sorted.
- Because of the rule, the smallest (min-heap) or largest (max-heap) value is always at the root, the top node.
- The tree is filled level by level, left to right, with no gaps.

**Priority queue:** a container that always gives you the smallest or largest item first. C++ `priority_queue` uses a binary heap to do this, and it is a max-heap by default.

**Why not a sorted vector:** inserting into a sorted vector shifts elements, which is O(n). A heap keeps only enough order to know the top, so push and pop are O(log n).

**Stored in a vector:** the tree is read level by level, left to right, into a `vector`, with no pointers. Index 0 is the root. Index arithmetic finds the parent and children:
```
parent(i) = (i - 1) / 2
left(i)   = 2 * i + 1
right(i)  = 2 * i + 2
```
Min-heap after pushing 5, 1, 9, 3:
```
vector:  [1, 3, 9, 5]

tree:        1          index 0
           /   \
          3     9       index 1, 2
         /
        5               index 3
```
**push (sift up):** add at the end, then swap with the parent while it beats the parent.
```
push 3 into [1, 5, 9]
[1, 5, 9, 3]   3 < parent 5, swap
[1, 3, 9, 5]   3 > parent 1, stop
```
**pop (sift down):** move the last element to the top, then swap it with the better child while that child beats it.
```
pop from [1, 3, 9, 5]
[5, 3, 9]      last element 5 moved to the top
[3, 5, 9]      smaller child 3 < 5, swap. No children left, stop
```
- Each swap moves one level, and the tree has log n levels, so push and pop are O(log n).

---

## 2. Heap time and space complexity

| Operation                           | Time          |
|-------------------------------------|---------------|
| `top()`                             | O(1)          |
| `push(x)`                           | O(log n)      |
| `pop()`                             | O(log n)      |
| `size()`, `empty()`                 | O(1)          |
| Build from `n` values (constructor) | O(n)          |
| `n` separate `push` calls           | O(n log n)    |
| Find or remove any other element    | not supported |

Space is O(n).
- Push everything, then pop everything: that is heap sort, O(n log n).
- Build from a range in one call: `priority_queue<int> pq(v.begin(), v.end());`

### Why building from n values is O(n)

The constructor does not push the values one by one. It puts them all in the vector, then sifts down every parent node, from the last parent up to the root.
- A sift down costs at most the node's distance to the bottom of the tree.
- Half the nodes are leaves and never move. A quarter sit one level up and move at most once, an eighth move at most twice, and so on.
- Most nodes are near the bottom, so most sift downs are short.

Work per level, for n nodes:
```
level from the bottom   nodes   most swaps each
0 (leaves)              n/2     0
1                       n/4     1
2                       n/8     2
3                       n/16    3

total = n/4·1 + n/8·2 + n/16·3 + ...   which is less than n
```
- `n` separate `push` calls sift up instead. A sift up costs the distance to the top, and the many nodes near the bottom are the far ones, so the total is O(n log n).
- Measured with 65,536 values in ascending order: building took 131,040 comparisons (about 2n), and pushing one by one took 917,522 (about 14n).

---

## 3. `priority_queue` syntax: max-heap, min-heap and custom order

Header `<queue>`: `priority_queue` is declared there. There is no `<priority_queue>` header.

**Template arguments:** the types written inside `< >`. `priority_queue<T, Container, Compare>` takes three:
- `T`: the type of item stored.
- `Container`: where the items are kept. Always `vector<T>`.
- `Compare`: the **comparator**, a function that decides which of two items sits higher. The default is `less<T>`, which gives a max-heap.

Every type uses the same two forms:
```cpp
priority_queue<T> maxHeap;                           // largest on top
priority_queue<T, vector<T>, greater<T>> minHeap;    // smallest on top
```
- A min-heap needs all three arguments.

`int`:
```cpp
priority_queue<int> maxHeap;
priority_queue<int, vector<int>, greater<int>> minHeap;
```
```
push 5, 1, 9, 3
maxHeap.top()       -> 9
minHeap.top()       -> 1
maxHeap pop order   -> 9 5 3 1
minHeap pop order   -> 1 3 5 9
```
`pair<int,int>`, compared by `first`, then by `second` when `first` ties:
```cpp
priority_queue<pair<int,int>> maxHeap;
priority_queue<pair<int,int>, vector<pair<int,int>>, greater<pair<int,int>>> minHeap;

maxHeap.push({2, 10});           // or maxHeap.emplace(2, 10)
auto [a, b] = maxHeap.top();     // a = 2, b = 10
```
```
push {2,10}, {5,20}, {2,30}
maxHeap pop order   -> {5,20} {2,30} {2,10}
minHeap pop order   -> {2,10} {2,30} {5,20}
```
Shorter min-heap: `using` gives a type a short name.
```cpp
using P = pair<int,int>;
priority_queue<P, vector<P>, greater<P>> minHeap;
```
Other types use the same two forms. Only the order changes:

| Type                 | Push                        | Max-heap top | Min-heap top | Compared by                       |
|----------------------|-----------------------------|--------------|--------------|-----------------------------------|
| `string`             | `"bob", "al", "cy"`         | `"cy"`       | `"al"`       | dictionary order                  |
| `tuple<int,int,int>` | `{1,2,3}, {1,2,1}, {0,9,9}` | `{1,2,3}`    | `{0,9,9}`    | first, then second, then third    |
| `vector<int>`        | `{1,5}, {1,2,9}, {0,7}`     | `{1,5}`      | `{0,7}`      | element by element, like `string` |

- `long long`, `char` and `double` work like `int`.
- A `tuple` is handy for grid problems, such as `{dist, row, col}`. Read it with `auto [d, r, c] = pq.top();`.

Read, then remove:
```cpp
while (!pq.empty()) {
    int x = pq.top();     // read before pop()
    pq.pop();
}
```
**Custom order:** write a **lambda** (a small unnamed function written inline) that returns `true` when `a` should sit **below** `b`. So `>` gives a min-heap. That is the opposite of `sort`, where `>` gives descending order.
```cpp
auto cmp = [](const pair<int,int>& a, const pair<int,int>& b) { return a.second > b.second; };
priority_queue<pair<int,int>, vector<pair<int,int>>, decltype(cmp)> pq(cmp);   // decltype(cmp) = the lambda's type
```
```
push {1,30}, {2,10}, {3,20}
pop order           -> {2,10} {3,20} {1,30}     (smallest second first)
```
- Use the same form for your own `struct`.

---

## 4. Top K pattern: keep a heap of size k

Keep the heap at size `k` by popping whenever it grows past `k`.
- k **largest** -> **min**-heap. The smallest of the k is on top, ready to be thrown out. Example: 703 Kth Largest Element in a Stream.
- k **smallest** -> **max**-heap. Example: 973 K Closest Points to Origin.

k largest with a min-heap:
```cpp
priority_queue<int, vector<int>, greater<int>> pq;    // k largest
for (int x : nums) {
    pq.push(x);
    if (pq.size() > k) pq.pop();
}
// pq.top() is the kth largest
```
```
nums = {3, 2, 1, 5, 6, 4}, k = 2   -> heap holds {5, 6}, top() = 5
```
- Time O(n log k), space O(k). Better than sorting, O(n log n), when k is small.

---

## 5. `priority_queue` vs `set`

|                    | `priority_queue`     | `set` / `multiset`                      |
|--------------------|----------------------|-----------------------------------------|
| Can see            | one end (`top`)      | both ends (`begin`, `rbegin`)           |
| Remove any element | no                   | O(log n)                                |
| Duplicates         | kept                 | `set` drops them, `multiset` keeps them |
| Iterate            | no                   | yes, in sorted order                    |
| Speed              | faster (flat vector) | slower (tree with pointers)             |

- Use a heap when you only need the top. Use a set when you need both ends or must delete specific elements.

---

## 6. Heap vs priority queue, and which structure to use

Heap vs priority queue, concept vs implementation:
- **Heap:** a technique, not a class name. A complete binary tree (every level full except possibly the last, which fills left to right) that satisfies the heap property: every parent `>=` both children (max-heap) or `<=` both children (min-heap).
- **Priority queue:** an abstract data type, a behaviour contract: "give me the highest-priority element fast, let me insert new elements, let me remove the highest-priority one". It could be built several ways:
```
unsorted array:   find-max O(n),   insert O(1)
sorted array:     find-max O(1),   insert O(n)
binary heap:      find-max O(1),   insert and remove O(log n)    <- the best balance
```
- That balance is why `priority_queue` uses a heap internally.
- The relationship is the same as `vector` (the concrete class) implementing a dynamic array (the concept): `priority_queue` is the concrete STL class, and the heap is the technique it uses inside.

**Why a flat vector, not a pointer-based tree:** contiguous memory is cache-friendly, there is no per-node pointer overhead, and appending or shrinking at the end is O(1) amortized, which `push` and `pop` rely on.

**The `Container` argument** (the 2nd template argument) is the underlying storage. It does not choose max-heap vs min-heap. It must support random access plus `push_back`, `pop_back` and `front`: `vector` and `deque` qualify, `list` does not (no random access). In practice, always use `vector<T>` or leave the default.
- You can put any type in a heap, including `pair<int,int>` or your own `struct`, as long as it has `<` defined or you supply a comparator.

Methods compared with `queue` and `stack`:

| Method    | `queue` | `priority_queue` | `stack` | Notes                                                     |
|-----------|---------|------------------|---------|-----------------------------------------------------------|
| `push(x)` | yes     | yes              | yes     | insert: O(1) for `queue` / `stack`, O(log n) for the heap |
| `pop()`   | yes     | yes              | yes     | returns nothing (`void`) in all three                     |
| `front()` | yes     | no               | no      | `queue` only                                              |
| `back()`  | yes     | no               | no      | `queue` only                                              |
| `top()`   | no      | yes              | yes     | `priority_queue` and `stack` use `top()`, not `front()`   |
| `empty()` | yes     | yes              | yes     |                                                           |
| `size()`  | yes     | yes              | yes     |                                                           |

- To inspect every element of a `priority_queue`, you must pop everything (destroying the heap) or use a different container.

Which structure for "repeatedly get the max / min":

| Structure                  | Find max / min  | Insert                          | Remove max / min                                 |
|----------------------------|-----------------|---------------------------------|--------------------------------------------------|
| Unsorted vector            | O(n) scan       | O(1) `push_back`                | O(n) (find, then erase)                          |
| Sorted vector, kept sorted | O(1) (the ends) | O(n) (shift to insert in place) | O(n) shift, or O(1) if only removing from an end |
| `priority_queue` (heap)    | O(1) `top()`    | O(log n)                        | O(log n)                                         |

- **Unsorted vector** is best for: rarely, one-off max lookups only.
- **Sorted vector** is best for: static data, few inserts, many range queries (it also gives `lower_bound` / `upper_bound`, which a heap does not).
- **Heap** is best for: repeated inserts and removals of the max / min mixed together, the classic top K, streaming and "always need the current best" workloads.
- If you need the max only **once**, with no more inserts, even an unsorted vector and one O(n) scan (`max_element`) beats building a heap for no reason.

---

## 7. Traps with `priority_queue`

- `top()` or `pop()` on an empty heap is undefined. Check `empty()` first.
- `pop()` returns nothing, so read `top()` first.
- `priority_queue<int, greater<int>>` does not compile: the compiler reads `greater<int>` as the container (the second argument), and fails with `no type named 'value_type' in 'std::greater<int>'`. Always write all three arguments for a min-heap: `priority_queue<int, vector<int>, greater<int>>`.
- You can only see `top()`. There are no iterators, so `for (int x : pq)` does not compile, and there is no `front()` (that is `queue`).
- Before C++20, `decltype(cmp)` needs the lambda declared first as a variable, and `pq(cmp)` passes it in. You cannot write the lambda directly in the template argument list. Since C++20 you can: C++20 allows a lambda inside `decltype` and makes a capture-less lambda default-constructible, so this min-heap needs no `cmp` argument:
```cpp
priority_queue<int, vector<int>, decltype([](int a, int b) { return a > b; })> pq;
```
**Practice:** 703 Kth Largest Element in a Stream, 1046 Last Stone Weight, 215 Kth Largest Element in an Array, 347 Top K Frequent Elements, 973 K Closest Points to Origin, 295 Find Median from Data Stream.

---

## 8. Related notes

- [`Notes_containers.md`](Notes_containers.md): `push` vs `insert`
- [`Notes_stl_internals.md`](Notes_stl_internals.md): the other containers
