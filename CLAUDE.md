# C++ DSA Notes

Revision notes for SDE 2 DSA interviews in C++. This folder is published on GitHub as its own repo, `cpp-notes`.

## Formatting

[`Notes-Formatting.md`](../Notes-Guide/Notes-Formatting.md) is the source for how notes are written and formatted. Follow it for every change. The next line loads it into every session:

@../Notes-Guide/Notes-Formatting.md

## Files

- `Notes_cpp_core.md`: C++ basics, pointers, classes, OOP
- `Notes_memory.md`: memory layout, `new` / `delete`, RAII, smart pointers
- `Notes_stl_internals.md`: how each STL container stores its elements
- `Notes_containers.md`: container usage, iterators, invalidation, `map` usage
- `Notes_heap.md`: `priority_queue`
- `Notes_strings.md`, `Notes_bits.md`, `Notes_math.md`: strings, bit tricks, modulo and overflow
- `MultiThreading.md`: threads, data races, condition variables
- `LLD-Concepts-cpp.md`: notification request lifetime, thread arguments, shared ownership and HTTP controllers
- `CplusNotes.md`: algorithms, sections 1 to 14, then Related notes

## Folder rules

- **Where a topic lives:** C++ and STL facts go in a `Notes_*.md` file: memory in `Notes_memory.md`, container layout in `Notes_stl_internals.md`, container usage in `Notes_containers.md`, general C++ in `Notes_cpp_core.md`. `CplusNotes.md` is for algorithms only.
- **Traps:** `Notes_bits.md` and `Notes_heap.md` keep a Traps section as the only place for warnings. The other files put traps inline.
- **Sub-headings:** `###` headings are numbered `N.M` and listed in the contents in core, memory, stl_internals, containers, `MultiThreading.md` and `CplusNotes.md`. A new one continues the numbering. `Notes_bits.md`, `Notes_heap.md`, `Notes_math.md` and `Notes_strings.md` are not numbered yet.
- **File end:** the last section is `## N. Related notes` (in `Notes_memory.md` it is merged with the further reading).
- **Stable section numbers:** other files cite sections here by number or name: `../DSA/Array-Strings/` (`My_DSA_Mistake_Bank.md`, `DSA_Techniques.md`, `DSA_Approach_Framework.md`), `../DSA/README.md` (maps topics to `CplusNotes.md` sections 1 to 14), and the `Notes_*.md` files themselves. After a renumbering or rename, search this folder and `../DSA/` and update the links.
- **`README.md`:** keep its file list and its topic table for `CplusNotes.md` in step with this folder.
- **Checklist:** the problem checklist is `../DSA/Array-Strings/Checklist_String_Array.md`.
- **Scratch files:** `code.cpp` and `out.file` are the user's. Do not edit them.
