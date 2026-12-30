# C++ notes for DSA interviews

Revision notes on C++ and the STL for data structures and algorithms interviews. Each file explains how a feature works in plain words, shows the syntax with examples and their output, and points out the bugs that come up in interview code.

## Files

Every file starts with a table of contents with a link to each section, and ends with a list of related notes.

| File                                               | Covers                                                                                                           |
|----------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| [`Notes_cpp_core.md`](Notes_cpp_core.md)           | compiling, GDB, pointers, `->` vs `.`, enum / struct / class, virtual functions, classes, rule of 0 / 3 / 5, OOP |
| [`Notes_memory.md`](Notes_memory.md)               | memory layout, `new` / `delete`, memory bugs, stack overflow, struct padding, leaks, RAII, smart pointers        |
| [`Notes_stl_internals.md`](Notes_stl_internals.md) | how `vector`, `string`, `deque`, `list`, trees up to red-black, `set` / `map` and hash tables store elements     |
| [`Notes_containers.md`](Notes_containers.md)       | random access by container, `push` vs `insert`, iterators, `swap`, invalidation, `map` / `unordered_map` usage   |
| [`Notes_heap.md`](Notes_heap.md)                   | `priority_queue`: what a heap is, complexity, syntax, top K, heap vs `set`, which structure to use, traps        |
| [`Notes_strings.md`](Notes_strings.md)             | ASCII and case bits, `char` arithmetic, `stoi`, `to_string`, `substr`, `find`, `erase`, number bases, reversal   |
| [`Notes_bits.md`](Notes_bits.md)                   | bit operators, precedence, single-bit operations, tricks, XOR, bitmask subsets, traps, binary, truth table       |
| [`Notes_math.md`](Notes_math.md)                   | modulo: negative remainders, `%` formulas for DSA, overflow and `long long` (`1LL`)                              |
| [`MultiThreading.md`](MultiThreading.md)           | threads: CPU basics, `-pthread`, `std::thread`, `join` / `detach`, crash causes, data races, condition variables |
| [`LLD-Concepts-cpp.md`](LLD-Concepts-cpp.md) | Request lifetime, thread arguments, shared ownership, HTTP controllers and C++ inheritance |
| [`CplusNotes.md`](CplusNotes.md)                   | algorithms in 14 sections: binary search, `lower_bound`, comparators, DP, trees, pointers, BFS, graphs           |

## `CplusNotes.md` by topic

Sections include the common bugs for the topic and how to fix them. The C++ and STL facts that were once in this file are in the `Notes_*.md` files above.

| Topic                       | Sections                                                                                      |
|-----------------------------|-----------------------------------------------------------------------------------------------|
| Searching and sorting       | 1 binary search, 2 `lower_bound` and `upper_bound`, 3 sort comparators                        |
| Recursion and DP            | 4 dynamic programming, 5 recursion direction                                                  |
| Trees                       | 6 ancestors and LCA, 7 tree recursion framework, 8 leaf vs null, 9 inorder and BST validation |
| Pointer and loop techniques | 10 slow and fast pointers, 11 loop off-by-one, 12 majority element                            |
| Graphs                      | 13 BFS: mark visited at push time, 14 adjacency list vs matrix                                |

## Conventions

- Code assumes C++17 and `using namespace std;`.
- Problem numbers, such as 169 Majority Element, are LeetCode problem numbers.
- Warnings sit next to the operation they belong to, as **Trap:** bullets, with a section's main warning in a callout box. `Notes_bits.md` and `Notes_heap.md` collect theirs in a Traps section instead.
- Lines starting with `> TODO` mark topics still to be written up.
