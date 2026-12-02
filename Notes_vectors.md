# Vector Notes (DSA interviews)

## 1. Inside `std::vector`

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

The object typically holds just those three pointers, so `sizeof(v)` is 24 on 64-bit GCC and Clang, however many elements it has.

### 1.1 How elements are stored

The elements sit in one **contiguous** block (side by side, with no gaps). C++ guarantees this, so `v[i]` is the start address plus `i` elements, which is O(1).

Neighbouring elements are exactly one element apart:
```cpp
vector<int> v = {10, 20, 30};
bool adjacent = (&v[1] == &v[0] + 1);    // true
```

- Contiguous refers to virtual addresses: the memory pages behind the block can be apart in RAM.
- Only the element objects are in the block. A long `string` element keeps its characters in a separate heap block.

### 1.2 How it grows

With spare capacity, `push_back` writes into the next slot and nothing moves. When the block is full, it cannot be stretched in place, because the memory after it may be in use. So the vector moves every element to a bigger block:
```
full:    old block  [10][20]
grow:    new block  [10][20][30][  ]     (elements copied or moved across)
free:    old block  released             (addresses you saved still point here)
```

Capacity after each `push_back` on an empty vector, with GCC or Clang:
```cpp
vector<int> v;
for (int i = 1; i <= 5; i++) {
    v.push_back(i);
    cout << v.capacity() << " ";         // 1 2 4 4 8
}
```

- These libraries double the capacity. The standard does not fix the growth factor.
- One growth costs O(n), but doubling keeps n calls at O(n) in total, so `push_back` is amortised O(1): constant on average.
- `v.reserve(n)` makes room for `n` elements up front, so nothing moves until the size passes `n`.

### 1.3 What breaks when it grows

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
vector<int> v = {1, 2, 3};     // capacity() is 3 with clang: no spare room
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


---

## 2. Reverse iterators: `rbegin` / `rend`

`rbegin()` points to the last element. `rend()` points one before the first element and works as a stop marker, like `end()`.

**`++it` on a reverse iterator moves backward**, from the last element toward the first.
```
v = {10, 20, 30, 40}

index:    -1     0     1     2     3     4
v:              10    20    30    40
          ^      ^                 ^     ^
        rend   begin            rbegin  end

normal  iterator, ++it:   begin  -> end     10 20 30 40
reverse iterator, ++it:   rbegin -> rend    40 30 20 10
```

Loop from the last element to the first:
```cpp
for (auto it = v.rbegin(); it != v.rend(); ++it)
    cout << *it << " ";                          // 40 30 20 10
```

Common uses:
```
*v.rbegin()                           -> 40                 (same as v.back())
*(v.rbegin() + 1)                     -> 30                 (one step back from the end)
vector<int> r(v.rbegin(), v.rend())   -> {40, 30, 20, 10}   (reversed copy)
string(s.rbegin(), s.rend())          -> "cba"              (s = "abc")
sort(v.rbegin(), v.rend())            -> {40, 30, 20, 10}   (sorts descending)
```

Take `k` elements from the back. The `it != rend()` check makes it safe when `k` is larger than the size.
```cpp
for (auto it = v.rbegin(); it != v.rend() && k > 0; ++it, --k)
    ans.push_back(*it);
```
```
v = {10, 20, 30, 40}, k = 2                   -> {40, 30}
s = set {{1,10}, {3,30}, {5,50}}, k = 2       -> {5,50} {3,30}    (the largest, since a set is sorted)
```

C++20 (header `<ranges>`):
```cpp
for (int x : v | views::reverse | views::take(k))   // 40 30
```

- Available on `vector`, `string`, `deque`, `list`, `set` and `map`. Not on `unordered_map` / `unordered_set`, because they have no order.
- A reverse iterator goes with `rend()`. Comparing it with `end()` does not compile.
- `it + k` works only on `vector`, `string` and `deque`. On `set` / `map`, use `next(it, k)`. Use `prev(s.end(), k)` instead of `s.end() - k`.
- `erase` needs a normal iterator. To remove the largest element of a set, use `s.erase(prev(s.end()))`, not `s.erase(s.rbegin())`.

---

## 3. `swap`: references vs copies

**Reference (`int&`):** another name for an existing variable. Changing it changes the original.

**`std::swap(a, b)` takes both arguments by reference,** so it swaps the actual objects you pass in.
```cpp
vector<int> v = {10, 20, 30};
swap(v[0], v[2]);            // v = {30, 20, 10}: v[i] returns a reference to the element
```

**Trap:** swapping with a local copy leaves the vector unchanged. Whether you get a copy depends on how you declare the variable:
- `int last = v.back();` makes a **copy**, so changing `last` does not touch the vector.
- `int& last = v.back();` makes a **reference** to the vector's last slot, so changing `last` changes the vector. Be careful: after `pop_back()`, that reference points to a removed element, so do not use it. Section 4 lists the other operations that do this.

Swapping with a copy vs a reference, starting from `v = {10, 20, 30}`:
```
int  last = v.back(); swap(v[0], last)   -> v = {30, 20, 30}   (last = 10, v[2] unchanged)
int& last = v.back(); swap(v[0], last)   -> v = {30, 20, 10}   (last is v[2] itself)
```

- To swap two elements of a container, pass the slots themselves: `swap(v[i], v[j])`. `v.front()` and `v.back()` also return references.
- `swap(a, 5)` does not compile: a reference needs a real variable, not a literal.
- `swap(v1, v2)` on two whole vectors is O(1): it exchanges their internal buffers.

---

## 4. When references and iterators stop working

Section 1 defines "invalidated" and covers what happens when a vector grows. Removing and inserting elements invalidate too.

What each operation invalidates:

| Operation                                                         | Invalidates                        |
|-------------------------------------------------------------------|------------------------------------|
| `push_back`, `emplace_back`, `insert`, `resize` past `capacity()` | everything: the elements move      |
| `push_back`, `emplace_back` within `capacity()`                   | only `end()`                       |
| `insert` within `capacity()`                                      | from the insert point to the end   |
| `erase`                                                           | from the erased element to the end |
| `pop_back`                                                        | the last element and `end()`       |
| `reserve` that grows `capacity()`, `clear`                        | everything                         |

- To erase while looping, use the iterator that `erase` returns: `it = v.erase(it);`, and do not also `++it` on that step.

**Practice:** 380 Insert Delete GetRandom O(1).
