# Containers Notes 

## Table of contents

- [1. Random access: which containers allow `[]` and `it + n`](#1-random-access-which-containers-allow--and-it--n)
- [2. Adding elements: `push` vs `insert` in each STL container](#2-adding-elements-push-vs-insert-in-each-stl-container)
	- [2.1 Cost of `insert` and `erase` in the middle](#21-cost-of-insert-and-erase-in-the-middle)
	- [2.2 Traps: wrong method names and empty containers](#22-traps-wrong-method-names-and-empty-containers)
- [3. Reading elements and using iterators (`vector`, `string`, `deque`)](#3-reading-elements-and-using-iterators-vector-string-deque)
	- [3.1 `[]` vs `.at()`](#31--vs-at)
	- [3.2 `begin()` and `end()`: where they point](#32-begin-and-end-where-they-point)
	- [3.3 Iterator operations](#33-iterator-operations)
- [4. Walking backwards: reverse iterators `rbegin` / `rend`](#4-walking-backwards-reverse-iterators-rbegin--rend)
- [5. Swapping elements: references vs copies](#5-swapping-elements-references-vs-copies)
- [6. Invalidation: when references and iterators stop working](#6-invalidation-when-references-and-iterators-stop-working)
- [7. Checking if a key exists (`map`, `unordered_map`)](#7-checking-if-a-key-exists-map-unordered_map)
- [8. Choosing between `map` and `unordered_map`](#8-choosing-between-map-and-unordered_map)
	- [8.1 Which key types work](#81-which-key-types-work)
- [9. Inserting, updating and erasing entries (`map`, `unordered_map`)](#9-inserting-updating-and-erasing-entries-map-unordered_map)
- [10. Map iterators: reading and changing entries](#10-map-iterators-reading-and-changing-entries)
	- [10.1 Reading the key and the value](#101-reading-the-key-and-the-value)
	- [10.2 When to use `->` and when to use `.`](#102-when-to-use---and-when-to-use-)
	- [10.3 What you can change through an iterator](#103-what-you-can-change-through-an-iterator)
	- [10.4 Looping over every key and value](#104-looping-over-every-key-and-value)
- [11. `map` only: using the sorted keys](#11-map-only-using-the-sorted-keys)
- [12. Related notes](#12-related-notes)

---

## 1. Random access: which containers allow `[]` and `it + n`

**Random access:** reaching element `i` in O(1), by calculating its position instead of walking from the front. In code it is `c[i]` on the container, or `it + n` on an iterator.

Which containers have it, and what their iterators can do:

| Container                            | Random access | Iterator type | Iterator operations                 |
|--------------------------------------|---------------|---------------|-------------------------------------|
| `vector`, `string`, `deque`          | yes           | random access | `++`, `--`, `+ n`, `- n`, `<`, `[]` |
| `list`                               | no            | bidirectional | `++`, `--`, `==`, `!=`              |
| `set`, `map`, `multiset`, `multimap` | no            | bidirectional | `++`, `--`, `==`, `!=`              |
| `forward_list`                       | no            | forward       | `++`, `==`, `!=`                    |
| `unordered_set`, `unordered_map`     | no            | forward       | `++`, `==`, `!=`                    |
| `stack`, `queue`, `priority_queue`   | no            | none          | no iterators                        |

- Without random access, the i-th element is reached by stepping from an end, which is O(n). `l[i]` and `it + n` do not compile for a `list`, `set` or `map`. Use `next(it, n)`, which walks `n` steps.
- `it < jt` also needs random access. That is why loops compare with `it != c.end()`, which works for every iterator.
- `sort(first, last)` needs random access, so `sort(l.begin(), l.end())` does not compile for a `list`. Use `l.sort()`.
- `m[key]` on a `map` or `unordered_map` looks a key up. It is not a position, so it does not make them random access.
- How each container lays out its elements, which decides all of this: section 1 of `Notes_stl_internals.md`.

---

## 2. Adding elements: `push` vs `insert` in each STL container

**Container adaptor:** a wrapper that limits an underlying container to a few operations. `stack`, `queue` and `priority_queue` are adaptors. By default `stack` and `queue` sit on a `deque`, and `priority_queue` sits on a `vector`.

**The rule:** the adaptors use `push` and `pop`: one way in, one way out, no positions. The other containers use `push_back` / `push_front` when you pick the end, and `insert` when an iterator or the key decides the place.
- **`push` / `pop`:** `stack`, `queue` and `priority_queue`. You can only put an element in and take one out, and the adaptor decides which one comes out (the last, the first, or the largest). They have no iterators, so there is no `insert(it, x)`.
- **`push_back` / `push_front`:** `deque` and `list`, where you choose the end. `vector` has only `push_back`.
- **`insert(it, x)`:** `vector`, `deque` and `list`, where you choose the position with an iterator.
- **`insert(x)`:** `set` and `map` (and their `unordered_` versions). The container places the element by sorted order or by hash, so you give only the value.
- **Why `priority_queue` says `push`, not `insert`:** it is an adaptor, and `pq.push(x)` is `push_back` on the underlying `vector` followed by `push_heap`, which sifts the new element up. The heap decides where it ends up, but the call is still named `push`.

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

### 2.1 Cost of `insert` and `erase` in the middle

- O(n) on `vector` and `deque`, because the elements after the position shift: section 2.4 of `Notes_stl_internals.md`.
- O(1) on `list` once you already hold the iterator. Finding the position is still O(n).

### 2.2 Traps: wrong method names and empty containers

- **Trap:** the wrong method name does not compile, for example `insert` on a `stack`, `push_front` on a `vector`, or `push_back` on a `set`.
- **Trap:** `top()`, `front()` and `back()` on an empty container are undefined behaviour. Check `empty()` first.
- **Trap:** `pop()` returns nothing for `stack`, `queue` and `priority_queue`. Read the value with `top()` or `front()`, then call `pop()`.

**Practice:** 20 Valid Parentheses, 155 Min Stack, 739 Daily Temperatures, 347 Top K Frequent Elements, 253 Meeting Rooms II.

---

## 3. Reading elements and using iterators (`vector`, `string`, `deque`)

Both the `vector` and the iterator notes below apply to `string` and `deque` too, since they have random access.

### 3.1 `[]` vs `.at()`

- `v[i]` does **no** bounds checking. Reading past `size()` is undefined behaviour, and it may show stale data instead of failing: `pop_back()` only lowers the size and leaves the old value in memory. Never trust `v[i]` past `size() - 1`, even if it prints something plausible.
- `v.at(i)` **does** bounds checking: it throws `std::out_of_range` if `i >= size()`. Use it when unsure.

### 3.2 `begin()` and `end()`: where they point

- `v.begin()` points **to** the first element (index 0).
- `v.end()` points **one past** the last element, a slot that does not exist, so `*v.end()` is undefined behaviour.
- Iterator to the actual last element: `v.end() - 1` (random-access only) or `--v.end()`. For just the value, use `v.back()`.
- **Why "one past":** it lets `for (it = v.begin(); it != v.end(); ++it)` work cleanly, with no special case for the last element.
- Reverse iterators (`rbegin`, `rend`): section 4.

### 3.3 Iterator operations

- `*it` dereferences: the value at that position.
- `it++` / `++it` moves to the next element, `it--` / `--it` to the previous one (bidirectional and better: `vector`, `list`, `set`, `map`).
- `it < jt` compares positions, and `it + n` jumps `n` positions. Both need random access (section 1). On other containers use `next(it, n)` or `prev(it, n)`, which walk one step at a time.
- `it == jt` and `it != jt` work for every iterator type. That is the standard `begin()` / `end()` loop comparison.
- `v.cbegin()` / `v.cend()` are const iterators: read-only.
- `cout << it` is invalid (iterators have no `<<`). Print `*it`.
- Prefer `auto it = v.begin();` over spelling out `Container::iterator`. It keeps code independent of the container.

---

## 4. Walking backwards: reverse iterators `rbegin` / `rend`

`rbegin()` points to the last element. `rend()` points one before the first element and works as a stop marker, like `end()`. `++it` on a reverse iterator moves backward.
```cpp
vector<int> v = {10, 20, 30, 40};
for (auto it = v.rbegin(); it != v.rend(); ++it)
    cout << *it << " ";                          // 40 30 20 10
```
Common uses:
```
*v.rbegin()                           -> 40                 (same as v.back())
vector<int> r(v.rbegin(), v.rend())   -> {40, 30, 20, 10}   (reversed copy)
string(s.rbegin(), s.rend())          -> "cba"              (s = "abc")
```
- Available on `vector`, `string`, `deque`, `list`, `set` and `map`. Not on `unordered_map` / `unordered_set`, because they have no order.
- A reverse iterator is compared with `rend()`, never with `end()`: that does not compile.
- `erase` needs a normal iterator. To remove the largest element of a set, use `s.erase(prev(s.end()))`, not `s.erase(s.rbegin())`.

---

## 5. Swapping elements: references vs copies

**Reference (`int&`):** another name for an existing variable. Changing it changes the original.

**`std::swap(a, b)` takes both arguments by reference,** so it swaps the actual objects you pass in.
```cpp
vector<int> v = {10, 20, 30};
swap(v[0], v[2]);            // v = {30, 20, 10}: v[i] returns a reference to the element
```
**Trap:** swapping with a local copy leaves the vector unchanged. Whether you get a copy depends on how you declare the variable:
- `int last = v.back();` makes a **copy**, so changing `last` does not touch the vector.
- `int& last = v.back();` makes a **reference** to the vector's last slot, so changing `last` changes the vector. After `pop_back()` that reference is invalidated (section 6).

Swapping with a copy vs a reference, starting from `v = {10, 20, 30}`:
```
int  last = v.back(); swap(v[0], last)   -> v = {30, 20, 30}   (last = 10, v[2] unchanged)
int& last = v.back(); swap(v[0], last)   -> v = {30, 20, 10}   (last is v[2] itself)
```
- To swap two elements of a container, pass the slots themselves: `swap(v[i], v[j])`. `v.front()` and `v.back()` also return references.
- `swap(a, 5)` does not compile: a reference needs a real variable, not a literal.
- `swap(v1, v2)` on two whole vectors is O(1): it exchanges their internal buffers.

---

## 6. Invalidation: when references and iterators stop working

**Invalidated:** a reference, pointer or iterator that no longer points at a valid element, because the element moved to other memory or was removed. Using it is undefined behaviour: it may crash, or quietly read the wrong data.
```cpp
vector<int> v = {1, 2, 3};
auto it = v.begin();
v.push_back(4);          // the vector may move to a bigger block
cout << *it;             // it is invalidated: undefined behaviour
```
Why growth moves every element: section 2.3 of `Notes_stl_internals.md`. Removing and inserting elements invalidate too.

What each operation invalidates:

| Operation                                                         | Invalidates                        |
|-------------------------------------------------------------------|------------------------------------|
| `push_back`, `emplace_back`, `insert`, `resize` past `capacity()` | everything: the elements move      |
| `push_back`, `emplace_back` within `capacity()`                   | only `end()`                       |
| `insert` within `capacity()`                                      | from the insert point to the end   |
| `erase`                                                           | from the erased element to the end |
| `pop_back`                                                        | the last element and `end()`       |
| `reserve` that grows `capacity()`, `clear`                        | everything                         |

- To erase while looping, use `it = v.erase(it);` and do not also `++it`.
- The other containers: `deque` in section 4.4, `list` in 5.1, `set` / `map` in 7.1 and `unordered_map` in 8.6 of `Notes_stl_internals.md`.

**Practice:** 380 Insert Delete GetRandom O(1).

---

## 7. Checking if a key exists (`map`, `unordered_map`)

Sections 7 to 11 cover `map` (header `<map>`) and `unordered_map` (header `<unordered_map>`). Sections 7, 9 and 10 work the same for both, section 8 compares them, and section 11 is `map` only.

**`m[key]`:** returns the value stored for `key`. If the key is missing, it first **inserts** it with a default value (`0` for `int`) and returns that.

The default depends on the value type:
```
unordered_map<char, int>          -> 0
unordered_map<char, double>       -> 0.0
unordered_map<char, bool>         -> false
unordered_map<char, string>       -> ""  (empty string)
unordered_map<int, vector<int>>   -> {}  (empty vector, so m[k].push_back(x) works on a new key)
```
- `[]` returns a reference, so `m[key] = v` and `m[key]++` change the stored value.

So `if (m[key])` is a broken existence check, in two ways:
- **A real value of 0 counts as "not found",** because `0` is false. For example, a key stored at index 0.
- **A missing key gets inserted.** Every failed check quietly adds a fake entry with value 0. Later code treats it as real (`m[key]++` turns the fake 0 into 1), and the junk entries cost memory and time.

Both problems on one map:
```
m = {{5, 0}}            (key 5 stored at index 0)

if (m[5])     -> false     the key exists, but its value 0 reads as false
if (m[7])     -> false     and now m = {{5, 0}, {7, 0}}, a fake entry
m.size()      -> 2
```
Check without inserting:

| Call              | If the key is missing        | Use for                               |
|-------------------|------------------------------|---------------------------------------|
| `m[key]`          | inserts `key` with 0         | counting `m[x]++`, writing `m[x] = v` |
| `m.count(key)`    | returns 0, no insert         | does it exist?                        |
| `m.find(key)`     | returns `m.end()`, no insert | does it exist, then read the value    |
| `m.contains(key)` | returns false, no insert     | does it exist? (C++20)                |
| `m.at(key)`       | throws `out_of_range`        | reading a key you know exists         |

Check and read with one lookup:
```cpp
auto it = m.find(key);
if (it != m.end()) ans += it->second;      // it->first is the key, it->second the value
```
- `m[x]++` is fine for counting: a missing key starts at 0.

---

## 8. Choosing between `map` and `unordered_map`

**`unordered_map`:** a hash table. A hash function turns each key into the index of a bucket, so finding a key goes straight to its bucket. The keys are in no particular order.

**`map`:** a balanced binary search tree. Smaller keys go to the left and larger keys to the right, and the tree stays O(log n) levels tall. Iterating gives the keys in ascending order.

Cost of each operation:

| Operation                               | `unordered_map`               | `map`                       |
|-----------------------------------------|-------------------------------|-----------------------------|
| `[]`, `at`, `find`, `count`, `contains` | O(1) average, O(n) worst case | O(log n)                    |
| `insert`, `emplace`, `erase(key)`       | O(1) average, O(n) worst case | O(log n)                    |
| `size`, `empty`                         | O(1)                          | O(1)                        |
| iterate over every key, `clear`         | O(n)                          | O(n)                        |
| smallest / largest key                  | not available                 | O(1): `begin()`, `rbegin()` |
| `lower_bound`, `upper_bound`            | not available                 | O(log n)                    |

- **O(n) worst case:** if many keys land in the same bucket, a lookup checks them one by one. With normal inputs this is rare.
- `erase(it)` skips the search, so erasing by iterator is O(1) on average in both.
- Use `unordered_map` by default for counting and lookups. Use `map` when you need the keys in order, the smallest or largest key, or the nearest key to a value.
- `m.reserve(n)` (`unordered_map` only) makes room for `n` keys up front, so the table does not have to grow and move every key while you insert.

### 8.1 Which key types work

`map` needs to compare two keys with `<`. `unordered_map` needs a hash function for the key, `std::hash<Key>`, and `==`.

| Key type                                 | `map`                              | `unordered_map`                  |
|------------------------------------------|------------------------------------|----------------------------------|
| `int`, `long long`, `char`, `string`     | works                              | works                            |
| `pair<int, int>`, `tuple`, `vector<int>` | works: compares element by element | does not compile: no `std::hash` |
| your own `struct`                        | needs `operator<`                  | needs a hash and `operator==`    |

Two ways to use a `pair` key in an `unordered_map`:
```cpp
// 1. Write the hash yourself
struct PairHash {
    size_t operator()(const pair<int, int>& p) const {
        return hash<long long>()(((long long)p.first << 32) | (unsigned int)p.second);
    }
};
unordered_map<pair<int, int>, int, PairHash> seen;

// 2. Turn the pair into one number, for example a grid cell
long long key = (long long)r * cols + c;     // unique while 0 <= c < cols
unordered_map<long long, int> seen2;
```
- Without `PairHash` it does not compile. If speed is not critical, `map<pair<int, int>, int>` needs no extra code, at O(log n) per operation.

---

## 9. Inserting, updating and erasing entries (`map`, `unordered_map`)

`m[key] = value` inserts the key or overwrites its value. `insert` and `emplace` never overwrite: if the key is already there, they change nothing.
```cpp
unordered_map<string, int> m;
m["a"] = 1;              // inserts:    {a:1}
m["a"] = 5;              // overwrites: {a:5}
m.insert({"b", 2});      // inserts:    {a:5, b:2}
m.insert({"b", 9});      // b is already there: nothing changes, b stays 2
m.emplace("c", 3);       // same as insert, with the key and value as separate arguments
```
`insert` and `emplace` return a pair: an iterator to the key, and `true` if they inserted it.
```
m.insert({"d", 4})     -> {iterator to d, true}     (inserted)
m.insert({"d", 7})     -> {iterator to d, false}    (already there, d stays 4)
```
- Read both parts with `auto [it, inserted] = m.insert({key, value});` (C++17).
- Because `insert` keeps the first value, `m.insert({key, i})` stores the first index where `key` appeared (523).

Three ways to erase:
```cpp
m.erase("a");            // by key: returns how many were removed, 1 (or 0 if "a" was missing)
m.erase(it);             // by iterator: returns an iterator to the next element
m.erase(first, last);    // a range [first, last): returns an iterator to the element after it
```
- `m.size()` is the number of keys, so a key counts once however large its value is: after `m['a']++` twice and `m['b']++`, it is 2. `m.empty()` and `m.clear()` work as they say.
- Setting a value to 0 does not remove the key: `m['a'] = 0` leaves `size()` unchanged. Only `erase` lowers it.
- `m[key]` on a missing key inserts it and raises `size()` by 1 (section 7).
- **Trap:** `m[key]` does not compile on a `const` map (for example a `const map<int,int>&` parameter), because it may insert. Use `find` or `at`.
- **Trap:** `m.erase(m.find(key))` when `key` is missing erases `m.end()`, which is undefined. Erase by key (`m.erase(key)`), or check `!= m.end()` first.
- **Trap:** after `m.erase(it)`, `it` is invalid, so `++it` is undefined. Use the iterator that `erase` returns:
```cpp
for (auto it = m.begin(); it != m.end(); ) {
    if (it->second == 0) it = m.erase(it);   // erase gives back the next element
    else ++it;
}
```
- `set` and `unordered_set` have the same `insert`, `erase`, `find`, `count` and `contains`, with keys only: no `[]` and no `at`.

---

## 10. Map iterators: reading and changing entries

**Map iterator:** points to one entry of the map, a `pair<const Key, Value>`. `find`, `begin`, `rbegin` and `lower_bound` return one (`insert` returns one inside its pair).

### 10.1 Reading the key and the value

With `m = {a:1, b:2}` and `auto it = m.find("b");`:
```
it->first        -> "b"    (the key)
it->second       -> 2      (the value)
(*it).second     -> 2      (same as it->second)
```
```cpp
auto& [key, value] = *it;        // C++17: names for both. With &, value is the map's own value
```

### 10.2 When to use `->` and when to use `.`

Section 5 of `Notes_cpp_core.md` has the full rule for every type. For map iterators:
- If it **points to** the entry (an iterator or a pointer), use `->`: `it->second`.
- If it **is** the thing (the map, a `pair`, a node), use `.`: `m.size()`, `p.second`.

| On the left                                                  | Use                            | Example                          |
|--------------------------------------------------------------|--------------------------------|----------------------------------|
| an iterator, from `find`, `begin`, `rbegin` or `lower_bound` | `->`                           | `it->first`, `m.find(k)->second` |
| the entry itself: `*it`, or `p` in `for (auto& p : m)`       | `.`                            | `(*it).second`, `p.second`       |
| the map itself                                               | `.`                            | `m.find(k)`, `m.size()`          |
| the pair that `insert` returns                               | `.`, then `->` on its iterator | `m.insert({k, v}).first->second` |
| a node from `extract`                                        | `.`                            | `node.key()`, `node.mapped()`    |

- **Trap:** `it.first` does not compile: the iterator has no member `first`, only the entry it points to has one. Write `it->first` or `(*it).first`.
- **Trap:** `*it.first` does not compile either. `.` binds tighter than `*`, so it means `*(it.first)`.
- **Trap:** the opposite mistake, `p->first` inside `for (auto& p : m)`, does not compile: `p` is the pair itself, so write `p.first`.
- Structured bindings need neither: after `auto& [key, value] = *it;`, `key` and `value` are plain names.

### 10.3 What you can change through an iterator

| Iterator                                           | Key (`it->first`) | Value (`it->second`) |
|----------------------------------------------------|-------------------|----------------------|
| `iterator`, from a non-`const` map                 | no, read-only     | yes                  |
| `const_iterator`, from `cbegin()` or a `const` map | no                | no                   |

Through a normal iterator:
```cpp
it->second = 10;                 // OK: changes the value inside the map
it->second++;                    // OK
it->first = "z";                 // does not compile: the key is const
```
**Why the key is read-only:** the key decides where the entry lives: its place in `map`'s sorted tree, or its bucket in `unordered_map`. A key changed in place would sit in the wrong place, and lookups would miss it. The value plays no part in the position, so it can change freely.

To change a key, take the entry out and put it back under the new key:
```cpp
int v = it->second;              // copy the value first: erase(it) makes it invalid
m.erase(it);
m["z"] = v;
```
C++17 `extract` does the same without copying the value:
```cpp
auto node = m.extract(it);       // takes the entry out of the map
node.key() = "z";                // outside the map, the key can be changed
m.insert(std::move(node));       // puts it back under the new key
```
- A `set` element is read-only for the same reason: the whole element is the key, so `*it = 5` does not compile.

### 10.4 Looping over every key and value

Two ways:
```cpp
for (auto& [key, value] : m)       // C++17: key is read-only, value can be changed
    value *= 2;

for (auto& p : m)                  // before C++17: p.first is the key, p.second the value
    cout << p.first << " " << p.second << "\n";
```
- `map` gives the keys in ascending order. `unordered_map` gives them in no particular order.
- **Trap:** `for (auto [key, value] : m)`, without `&`, copies each pair, so changing `value` does not change the map. For copies vs references, see section 5.
- **Trap:** inside a loop over `m`, `m[newKey]` inserts a key. In `unordered_map` an insert can make the table grow and move every key, and then the loop's iterator is invalid, so continuing is undefined. In `map` the new key may be visited later in the same loop. Use `find` or `count` inside the loop (section 6).

---

## 11. `map` only: using the sorted keys

`unordered_map` has none of these, because its keys have no order. Examples on this map:
```cpp
map<int, string> m = {{10, "a"}, {20, "b"}, {30, "c"}};
```
```
m.begin()->first           -> 10         (smallest key)
m.rbegin()->first          -> 30         (largest key)
m.lower_bound(20)->first   -> 20         (first key >= 20)
m.upper_bound(20)->first   -> 30         (first key > 20)
m.lower_bound(25)->first   -> 30
m.lower_bound(35)          -> m.end()    (no key >= 35: do not dereference)
```
- What `lower_bound` and `upper_bound` mean, and why to check `end()`: section 2 of `CplusNotes.md`.
- `rbegin`, and removing the largest key with `m.erase(prev(m.end()))`: section 4.
- `m.erase(m.begin(), m.lower_bound(x))` removes every key below `x`.

Largest key `<= x` (floor) and smallest key `>= x` (ceiling):
```cpp
auto ceilIt = m.lower_bound(x);                                 // smallest key >= x, or m.end()
auto after = m.upper_bound(x);                                  // first key > x
auto floorIt = (after == m.begin()) ? m.end() : prev(after);    // largest key <= x, or m.end()
```
```
keys {10, 20, 30}
x = 25   -> floor 20, ceiling 30
x = 30   -> floor 30, ceiling 30
x = 5    -> no floor, ceiling 10
x = 35   -> floor 30, no ceiling
```
**Practice:** 1 Two Sum, 380 Insert Delete GetRandom O(1), 523 Continuous Subarray Sum, 846 Hand of Straights, 981 Time Based Key-Value Store.

---

## 12. Related notes

- [`Notes_stl_internals.md`](Notes_stl_internals.md): how each container stores its elements
- [`Notes_heap.md`](Notes_heap.md): `priority_queue`
