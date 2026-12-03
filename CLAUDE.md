# C++ DSA Notes

Short revision notes for SDE 2 DSA interviews in C++. This folder is published on GitHub as its own repo, `cpp-notes`.

## Formatting

[`Notes-Formatting.md`](../Notes-Formatting.md) is the main source for how notes are written, structured and formatted, and for how to add content. Follow it for every change in this folder. The next line loads it into every Claude Code session started here:

@../Notes-Formatting.md

## Files

| File                     | Covers                                                                                                           |
|--------------------------|------------------------------------------------------------------------------------------------------------------|
| `Notes_cpp_core.md`      | compiling, GDB, pointers, `->` vs `.`, enum / struct / class, virtual functions, classes, rule of 0 / 3 / 5, OOP |
| `Notes_memory.md`        | memory layout, `new` / `delete`, memory bugs, stack overflow, struct padding, leaks, RAII, smart pointers        |
| `Notes_stl_internals.md` | how `vector`, `string`, `deque`, `list`, trees up to red-black, `set` / `map` and hash tables store elements     |
| `Notes_containers.md`    | random access by container, `push` vs `insert`, iterators, `swap`, invalidation, `map` / `unordered_map` usage   |
| `Notes_heap.md`          | `priority_queue`: what a heap is, complexity, syntax, top K, heap vs `set`, which structure to use, traps        |
| `Notes_strings.md`       | ASCII and case bits, `char` arithmetic, `stoi`, `to_string`, `substr`, `find`, `erase`, number bases, reversal   |
| `Notes_bits.md`          | bit operators, precedence, single-bit operations, tricks, XOR, bitmask subsets, traps, binary, truth table       |
| `Notes_math.md`          | modulo: negative remainders, `%` formulas for DSA, overflow and `long long` (`1LL`)                              |
| `MultiThreading.md`      | threads: CPU basics, `-pthread`, `std::thread`, `join` / `detach`, crash causes, data races, condition variables |
| `CplusNotes.md`          | algorithms in 14 sections: binary search, `lower_bound`, comparators, DP, trees, pointers, BFS, graphs           |

## Folder rules

- **Traps:** `Notes_bits.md` and `Notes_heap.md` keep a Traps section as the only place for warnings. The other files put traps inline.
- **Where a topic lives:** C++ and STL facts go in a `Notes_*.md` file (memory topics in `Notes_memory.md`, container layout in `Notes_stl_internals.md`, container usage in `Notes_containers.md`, general C++ and classes in `Notes_cpp_core.md`). `CplusNotes.md` is for algorithms only.
- **File top and bottom:** nothing sits between the title and `## Table of contents`. The Abbreviations block comes right after the table of contents, and pointers to other files go in the last section, `## N. Related notes` (in `Notes_memory.md` it is merged into the last section, with the further reading). The table of contents links to every section with a GitHub anchor, and stays under about 70% of a page: drop minor `###` entries, never `##` entries. Update it when a heading changes.
- **Headings:** each says what the section is for, with the container or topic named. Follow section 2 of `../Notes-Formatting.md`.
- **`README.md`:** the landing page for GitHub readers. Keep its file list and its topic-to-section table for `CplusNotes.md` in step with this folder.
- **Links into this folder:** the files in `../DSA/Array-Strings/` (`My_DSA_Mistake_Bank.md`, `DSA_Techniques.md`, `DSA_Approach_Framework.md`) link to sections here by number or name. `../DSA/README.md` maps topics to the section numbers of `CplusNotes.md` (now 1 to 14). Keep those numbers and section names stable, or update the links.
- **Checklist:** the problem checklist lives in the DSA repo, at `../DSA/Array-Strings/Checklist_String_Array.md`.
- **Scratch files:** `code.cpp` and `out.file` are the user's scratch files. Do not edit them.
