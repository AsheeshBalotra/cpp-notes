## Table of contents

- [[#1. Core definitions|1. Core definitions]]
- [[#2. How they link together|2. How they link together]]
- [[#3. Example: from a variable in code to RAM|3. Example: from a variable in code to RAM]]
- [[#4. Is an allocation always contiguous?|4. Is an allocation always contiguous?]]
- [[#5. Process Memory Layout of a C/C++ Program|5. Process Memory Layout of a C/C++ Program]]
- [[#6. new / delete vs malloc / free|6. new / delete vs malloc / free]]
- [[#7. static, global and extern|7. static, global and extern]]
- [[#8. Memory bugs|8. Memory bugs]]
- [[#9. GDB and stack overflow|9. GDB and stack overflow]]
- [[#10. Struct size and padding|10. Struct size and padding]]
- [[#11. Memory leaks and program crashes|11. Memory leaks and program crashes]]
- [[#12. Using -> and .|12. Using -> and .]]
- [[#13. SDE 2 follow-ups|13. SDE 2 follow-ups]]
- [[#14. Interview lines|14. Interview lines]]
- [[#15. My questions, short answers|15. My questions, short answers]]
- [[#Reference|Reference]]
---
---
## 1. Core definitions

##### 1.1 <ins>RAM (physical memory)</ins>
The real memory hardware in the machine, where a running program's code and data are held. It is fast, limited in size, and emptied when the power goes off.
##### 1.2 <ins>Byte: the blocks of RAM</ins>
RAM is a long row of small boxes, each **1 byte** (8 bits). A byte is the smallest thing that has its own address.

A value bigger than one byte takes several boxes **next to each other**. An `int` is usually 4 bytes, so it gets 4 boxes:
```cpp
int x = 0x12345678;
```
```
address:   0x1000  0x1001  0x1002  0x1003
          +-------+-------+-------+-------+
value:    |  78   |  56   |  34   |  12   |
          +-------+-------+-------+-------+
           ^
           &x points to the first box
```
- `&x` is the address of the first box. The type `int` says to read 4 boxes from there.
- **Byte order:** the low byte comes first on a little-endian machine such as x86.
- **Alignment:** an `int` normally starts at an address divisible by 4. This is why structs have padding.
- **Pointer arithmetic:** for an `int* p`, `p + 1` moves 4 boxes.
- 4 bytes is typical, not guaranteed. Check with `sizeof(int)`.
##### 1.3 <ins>Physical address</ins>
The number of a byte in RAM: where it really is. Your program never sees it.
##### 1.4 <ins>Process</ins>
A running program. Each process gets its own virtual memory.
##### 1.5 <ins>Virtual memory</ins>
A **memory management technique** used by the operating system (with the CPU's help) that gives each process the appearance of a **large, continuous block of memory** of its own, even though RAM is limited and the process's data needn't be contiguous in it.
- A program doesn't need to be fully loaded to run: **only the needed parts are loaded** into RAM (demand paging).
- So a program can be **bigger than the RAM** in the system.
- It uses **both RAM and disk**: parts not needed now can stay on disk.
- This lets the system **run more programs at once** and use memory efficiently.

The large memory is an illusion, not extra RAM. It is a **private range of addresses**, a layer between your program and RAM.
##### 1.6 <ins>Virtual address</ins>
An address inside virtual memory. Every address your code can see, such as `&x` or the value of a pointer, is a virtual address. It has to be translated to a physical address before RAM can be read or written.
##### 1.7 <ins>Page</ins>
A **fixed-size block of virtual memory**, usually **4 KB** (4096 bytes). Virtual memory is mapped to RAM one whole page at a time, not byte by byte.

A page is not the size of your variable or array. Many small variables share one page, and a big array spreads over several: **12 KB of data covers 3 pages** of 4 KB.
##### 1.8 <ins>Frame</ins>
A **block of RAM** of the same size as a page. A frame is the physical slot that holds one page.

| | Page | Frame |
|---|---|---|
| Belongs to | Virtual memory | RAM |
| Size | Usually 4 KB | Same as the page |
| Order | Pages of one array are next to each other | Their frames can be anywhere |
##### 1.9 <ins>Page table</ins>
A table the OS keeps **for each process**, saying which frame holds each page: page number → frame number.
##### 1.10 <ins>MMU (memory management unit)</ins>
The hardware in the CPU that translates each virtual address to a physical one, using the page table.
##### 1.11 <ins>TLB (translation lookaside buffer)</ins>
A small, fast cache inside the CPU holding recent translations, so the page table isn't read on every access.
##### 1.12 <ins>Page fault</ins>
What happens when the CPU asks for a page that currently isn't mapped to a frame. It pauses the program and hands over to the OS. It isn't always an error (section 3).
##### 1.13 <ins>Swap</ins>
Space on disk where the OS can move pages when RAM is short, freeing their frames.

---
---
## 2. How they link together

### How virtual memory works
- It uses **both hardware and software** to manage memory: the **MMU** translates addresses, and the **OS** keeps the page tables and handles page faults.
- A running program uses **virtual addresses**, not real memory locations.
- The system converts each virtual address into a **physical address** (the actual location in RAM) **while the program runs**.
### The mapping
> A program uses **virtual addresses**. Virtual memory is cut into **pages**, RAM is cut into **frames**, and the **page table** records which frame holds each page.
```
Process (virtual)         Page table            RAM (physical)
  page 0   ───────────►   0 → frame 5   ───►    frame 2: page 2
  page 1   ───────────►   1 → frame 7   ───►    frame 5: page 0
  page 2   ───────────►   2 → frame 2   ───►    frame 7: page 1
```
The pages are in order. The frames are scattered. The program doesn't notice.

**Why have it?**
- **Isolation:** one process can't touch another's memory unless they share it on purpose.
- **Contiguous view:** an array looks continuous even if its frames are scattered.
- **More than RAM:** unused pages can wait on disk.
- **Sharing:** many processes use one copy of a shared library's code.
### Paging and swapping
| Term | Meaning |
|---|---|
| **Paging** | Dividing virtual memory into fixed-size pages and mapping them to frames. It happens all the time, even with no swap |
| **Swapping** | Moving pages out of RAM to the **swap area** on disk, and bringing them back when needed (also called **page out** and **page in**) |
```
RAM is short:    page in frame 7  ── page out ──►  swap area on disk     frame 7 is now free
Page used again: page fault       ◄── page in ───  swap area             it may get a different frame
```
- When RAM runs short, the OS moves out pages that haven't been used recently. Linux may start before RAM is completely full.
- The swap area is a **swap file** or a **swap partition**. Windows calls its file the page file.
- Not every page removed from RAM goes to swap. Pages holding **values your program created or changed** do. An unchanged page loaded from a file, such as program code, is simply dropped and read from the file again.
- Disk is far slower than RAM. If the system keeps moving pages in and out and does little real work, that is **thrashing**.
---
---
## 3. Example: from a variable in code to RAM

> A variable's address in your code is a **virtual address**. Its page is mapped to a frame, and the value physically sits in that frame in RAM.
```cpp
#include <iostream>

int g = 7;                  // global variable

int main() {
    int x = 42;             // local variable
    int* p = new int(99);   // p is a local pointer; the int it points to comes from new
    std::cout << &g << " " << &x << " " << p << "\n";   // three virtual addresses
    delete p;
}
```
### Split each address
A 4 KB page is `0x1000` bytes, so the **last 3 hex digits (12 bits) are the offset** and the rest is the **page number**. The addresses and frame numbers are examples.

| Variable | Virtual address | Page number | Offset | Frame | Physical address |
|---|---|---|---|---|---|
| `g` | `0x404028` | `0x404` | `0x028` | `0x52` | `0x52028` |
| `x` | `0x7ffd3a2b1c4c` | `0x7ffd3a2b1` | `0xc4c` | `0x9A` | `0x9AC4C` |
| `*p` | `0x1a3f2b0` | `0x1a3f` | `0x2b0` | `0x17` | `0x172B0` |

Physical address = frame number × `0x1000` + offset. **The offset never changes**; only the page number is swapped for a frame number.
### The whole picture
```
CODE          VIRTUAL MEMORY               PAGE TABLE             RAM

int x  ───►   page 0x7ffd3a2b1   ──►  → frame 0x9A  ──►  frame 0x9A: [.. 42 ..]
*p     ───►   page 0x1a3f        ──►  → frame 0x17  ──►  frame 0x17: [.. 99 ..]
int g  ───►   page 0x404         ──►  → frame 0x52  ──►  frame 0x52: [.. 7 ..]
```
`x` fills offsets `0xc4c` to `0xc4f`: four consecutive bytes in that frame.
### What happens at `x = 42`
1. The compiler has already decided where `x` sits inside the function's memory.
2. The CPU forms the **virtual address**.
3. The **MMU** looks up the page number in the **TLB**, or in the **page table** if it isn't cached.
4. It joins the **frame number** to the same **offset**.
5. The value goes to that **physical address**. It may wait in the CPU cache before reaching RAM.

If the page has no frame, a **page fault** occurs:
- **Valid page, not in RAM yet:** the OS assigns a frame (loading from disk or swap if needed), and the program carries on.
- **Invalid address:** the OS sends `SIGSEGV`, a segmentation fault.
---
---
## 4. Is an allocation always contiguous?

**In virtual addresses, yes. In RAM, not necessarily.** The program gets one unbroken run of virtual addresses. A 12 KB array covers three 4 KB pages (four if it doesn't start on a page boundary). Those pages are next to each other in virtual memory, and their frames can be anywhere, so **scattered free RAM is not a problem**.

Scattered free space **inside the memory `malloc` hands out from** is different, because those are gaps in virtual addresses:
```
memory:  [used][free 100][used][free 100][used]

malloc(150)  ->  200 bytes are free, but neither gap fits
```
This is **external fragmentation**. One request is never split across two gaps. The allocator:
1. looks for another free block that is big enough,
2. otherwise asks the OS for more memory (`brk` or `mmap`),
3. and if that fails, `malloc` returns `nullptr` and `new` throws `std::bad_alloc`.

So an allocation can fail with enough total free memory. That is rare on 64-bit and more of a risk on 32-bit or small embedded systems.

| Structure | Layout |
|---|---|
| Array, `vector` | One contiguous block |
| `deque` | Several fixed-size blocks, linked by a table of pointers |
| `list`, `map` | A separate allocation per node, joined by pointers |
---
---
## 5. Process Memory Layout of a C/C++ Program

A process's virtual memory is organised into areas, each holding one kind of thing. That arrangement is the memory layout.
The memory layout of a program shows how its data is stored in memory during execution. It helps developers understand and manage memory efficiently.

Why it matters: when a program crashes or keeps growing, knowing the area points to the cause.
### The five areas
```
high   +---------+
       | Stack   |   local variables; grows down
       |    ↓    |
       |         |
       |    ↑    |
       | Heap    |   memory from new / malloc; grows up
       +---------+
       | BSS     |   globals and statics that start at zero
       +---------+
       | Data    |   globals and statics that start with a non-zero value
       +---------+
       | Text    |   compiled code and string literals (read only)
low    +---------+
```
### Text
The read-only area holding the compiled code (machine instructions) and the string literals.
```cpp
void greet() { }        // its instructions are in text
"hello"                 // the characters are in text
```
- It can be read and run, but writing to it usually crashes the program.
### Data
Global and static variables that start with a non-zero value. They last for the whole program.
```cpp
int visits = 100;                   // global
static int limit = 5;               // static, even inside a function
const char* message = "hello";      // the pointer is here; the characters are in text
```
### BSS
Global and static variables that start at zero, whether you write `= 0` or give no value. They last for the whole program.
```cpp
int errors;                 // global with no value: starts as 0
static int calls = 0;       // static starting at zero
```
- Why separate from data? Data values must be stored in the program file. For BSS the file records only the size, and the memory is zeroed at load. So `int big[1000000];` adds almost nothing to the file, while `int big[1000000] = {1};` adds about 4 MB.
### Heap
Memory you request while the program runs, with `new` or `malloc`. It stays until you release it with `delete` or `free`.
```cpp
int* marks = new int[count];    // the 3 ints are on the heap
delete[] marks;                 // release them
```
- Use it when data must outlive the function, is large, or has a size known only at run time.
- Forgetting to release it is a memory leak.
### Stack
Memory for function calls. Each call adds a block called a stack frame, which is removed automatically when the function returns.

What a stack frame stores:

| Item            | Meaning                                                             |
| --------------- | ------------------------------------------------------------------- |
| Local variables | Numbers, arrays, objects and pointers declared in the function      |
| Parameters      | Values passed to the function (often kept in CPU registers instead) |
| Return address  | Where to continue when the function finishes                        |
| Saved registers | The caller's CPU values, restored on return                         |
| Temporaries     | In-between results the compiler needs to store                      |
```cpp
int add(int a, int b) {             // a, b: parameters
    int sum = a + b;                // local: stack
    return sum;
}

void greet() {
    int count = 3;                  // local: stack
    int* marks = new int[count];    // the pointer marks: stack. The ints: heap
    char copy[] = "hi";             // local array: stack
    std::vector<int> v(100);        // v itself: stack. Its 100 ints: heap
    delete[] marks;
}                                   // count, marks, copy and v are gone
```
```
| greet's frame: count, marks, copy, v |   added on call, removed on return
| main's frame                         |
```
- Allocating is very fast: it only moves the stack pointer.
- The size of a local must be known when compiling.
- It is small, typically 8 MB for the main thread on Linux.
- Endless recursion or a huge local array causes a stack overflow.
- Don't return the address of a local: it is gone after the return.
### One program, all five areas
```cpp
int visits = 100;                       // data
int errors;                             // BSS
const char* message = "hello";          // message: data. "hello": text

void greet() {                          // the compiled code of greet: text
    int count = 3;                      // stack
    static int calls = 0;               // BSS
    static int limit = 5;               // data
    int* marks = new int[count];        // marks: stack. The 3 ints: heap
    char copy[] = "hi";                 // copy: stack (its own 3 characters)
    calls++;
    delete[] marks;
}

int main() {
    greet();
    greet();                            // calls is now 2
}
```
### Writing to a string literal
Writing to a string literal is undefined behaviour and usually crashes. Undefined behaviour means C++ promises nothing: it may crash, seem to work or behave strangely. The usual crash is a segmentation fault, because the literal is in read-only memory.

You never do it on purpose. It happens when a pointer hides that you are pointing at a literal:
```cpp
char* p = "hello";
p[0] = 'H';                 // bug: writes to the literal

char s[] = "hello";
s[0] = 'H';                 // fine: s is your own copy
```
```
p  ───►  "hello"                   in text, read only
s  =    [h][e][l][l][o][\0]        your copy (on the stack inside a function)
```
It also sneaks in through a function that changes the string you pass:
```cpp
void capitalise(char* s) { s[0] = 'H'; }
capitalise("hello");       // bug

char* line = "10,20,30";
strtok(line, ",");          // bug: strtok overwrites each separator with '\0'
```
- C allows `char* p = "hello";`. C++11 and later don't, but compilers often only warn.
- Fix: write `const char* p`, so that `p[0] = 'H';` becomes a compile error. To modify the text, use a `char` array or `std::string`.
---
---
## 6. new / delete vs malloc / free

`malloc` and `free` come from C and handle only memory. 
`new` and `delete` belong to C++ and handle objects: memory plus construction and destruction. 
All of them manage heap memory.

A constructor is the function that sets up a new object. A destructor is the function that cleans it up.
### Side by side
|                            | `malloc` / `free`            | `new` / `delete`                        |
| -------------------------- | ---------------------------- | --------------------------------------- |
| What they are              | Library functions            | C++ operators                           |
| Constructor and destructor | Not called                   | Called                                  |
| Size                       | You give it in bytes         | Worked out from the type                |
| Return type                | `void*`, needs a cast in C++ | Pointer of the right type               |
| If memory runs out         | Returns `nullptr`            | Throws `std::bad_alloc`                 |
| Starting value             | Garbage                      | Set by the constructor, if there is one |
| Resizing                   | `realloc`                    | No equivalent (use `vector`)            |
| Customising                | Not part of the language     | Overload `operator new`                 |
```cpp
int* a = static_cast<int*>(malloc(sizeof(int)));
if (a == nullptr) return 1;     // check for failure
*a = 5;
free(a);

int* b = new int(5);            // allocate and set to 5
delete b;
```
`new int` leaves the value as garbage, while `new int()` sets it to 0.
### Matching pairs
Mixing pairs is undefined behaviour, such as `free` on memory from `new`, or `delete` on an array from `new[]`.
### How free knows the size
The allocator stores a small header just before your bytes:
```
        [ header: size ][ your n bytes ................ ]
                        ▲
                        the pointer malloc returns
```
`free(p)` reads the header, marks the block free and joins it with free neighbours.

`new` and `delete` use the same logic underneath, with one extra step each:
```
new     1. get the memory (usually through malloc)
        2. run the constructor

delete  1. run the destructor
        2. release the memory (usually through free, which reads the header)
```
`malloc(n)` only gets `n` bytes of raw memory and records the size in the header. `free(p)` only releases them. Neither runs a constructor or destructor.
### Common bugs and follow-ups
- `delete` vs `delete[]`: `delete[]` destroys every element of the array.
- How does `free` know how much to release? The allocator notes the size next to the block when it hands it out.
- Null pointer: `delete nullptr` and `free(nullptr)` do nothing.
- Deleting twice is undefined behaviour. Setting the pointer to `nullptr` after `delete` protects that pointer, but not other copies of it.
- Which to use? In C++, `new` over `malloc`. Better still, a `vector` or `string`, which releases memory for you.
---
---
## 7. static, global and extern

### What "file" means
Here, a file means one `.cpp` file together with everything it `#include`s. C++ calls this a translation unit.

A header isn't compiled on its own. `#include` pastes its text into the `.cpp` file, and each `.cpp` file is compiled separately. The linker then joins the results.
```
config.h  ──pasted into──►  main.cpp    →  translation unit 1  →  main.o
config.h  ──pasted into──►  config.cpp  →  translation unit 2  →  config.o

main.o + config.o  ──linker──►  program
```
### Lifetime and visibility
- Lifetime: how long the variable exists.
- Visibility: who can use its name.
- Global: a variable declared outside every function and class. It isn't a keyword.

| Variable | Lifetime | Who can use it |
|---|---|---|
| Local | Until the block ends | That block |
| Static local | Whole program | That block |
| Global | Whole program | All files (others declare it with `extern`) |
| Static global | Whole program | Its own file only |
- `static` inside a function makes the variable live longer. Outside functions, it hides the name from other files.
- A static variable is created once, but its value can change. Use `const` for a value that can't.
- Static vs global: same lifetime and memory area (data or BSS). They differ in visibility.
- A `const` global in C++ is visible only in its own file by default.
```cpp
void visit() {
    static int visits = 0;      // created once
    visits++;
    std::cout << visits;
}                               // three calls print 1, 2, 3
```
### Sharing a variable with extern
`extern` declares a variable that is defined somewhere else, so several files can share one.
```cpp
// config.h
extern int logLevel;            // declaration: "it exists somewhere"

// config.cpp
int logLevel = 1;               // definition: the one real variable

// main.cpp
#include "config.h"
int main() { logLevel = 2; }    // changes that same variable
```
| In `config.h` | Result when two `.cpp` files include it |
|---|---|
| `int logLevel = 1;` | Build error: "multiple definition" |
| `static int logLevel = 1;` | Builds, but each file has its own copy |
| `extern int logLevel;` plus the definition in one `.cpp` | One shared variable |

Use shared globals sparingly: any code can change them, functions depend on them without showing it in their parameters, and tests can affect each other. Prefer passing a parameter. A shared `const` is much safer.

---
---
## 8. Memory bugs

Mistakes in how a program uses memory. They are common causes of crashes, and many are undefined behaviour.
### 8.1 Lifetime bugs
Memory leak: memory is never released.
```cpp
void f(bool bad) {
    int* p = new int[100];
    if (bad) return;          // skips delete[]
    delete[] p;
}
```
Use after free: reading or writing memory you released.
```cpp
delete node;
node = node->next;            // bug: node is already gone

Node* next = node->next;      // fix: save it first
delete node;
node = next;
```
Double free: releasing the same block twice.
```cpp
int* a = new int(5);
int* b = a;                   // two pointers, one block
delete a;
delete b;                     // bug
```
Dangling pointer: a pointer to memory that is no longer valid.
```cpp
int* get() {
    int x = 5;
    return &x;                // x disappears when get() returns
}
```
Fix: return the value itself.
### 8.2 Access bugs
Uninitialised read: using a variable before giving it a value.
```cpp
Node* n;                      // holds garbage
if (n) n->val = 1;            // may pass the check and crash
```
Fix: `Node* n = nullptr;`

Out of bounds: going past the end.
```cpp
int a[5];
for (int i = 0; i <= 5; ++i) a[i] = 0;    // a[5] doesn't exist

char s[5];
strcpy(s, "hello");                       // needs 6: no room for '\0'
```
### 8.3 Mismatches
Wrong release: `new[]` with `delete`, `new` with `free`, or `malloc` with `delete`.

Iterator invalidation: a `vector` may move its elements when it grows, so old pointers and iterators stop being valid.
```cpp
std::vector<int> v{1, 2, 3};
int* first = &v[0];
v.push_back(4);               // may move everything
std::cout << *first;          // bug: first may dangle
```
### 8.4 The sizeof trap
An array passed to a function becomes a pointer.
```cpp
void f(int a[]) {
    int n = sizeof(a) / sizeof(a[0]);     // 8 / 4 = 2 on 64-bit, whatever the real length
}
```
Fix: pass the length too, or pass a `vector`.
### 8.5 Finding memory bugs
```
g++ -g -Wall -Wextra -fsanitize=address,undefined x.cpp -o x && ./x
```
- AddressSanitizer reports use after free, double free and out of bounds with the line number. On Linux it also reports leaks.
- Warnings catch many uninitialised variables and returned local addresses. Valgrind helps with leaks and uninitialised reads.
- In gdb, run the program and type `bt` at the crash to see the chain of calls.

When reading code, ask of every pointer: is it initialised, still alive, in range, and released exactly once?

---
---
## 9. GDB and stack overflow

GDB is a debugger: it runs your program under its control, so you can see where it crashed and look at its values. It works on the compiled program, not on the `.cpp` file.
### 9.1 A file that crashes
```cpp
// crash.cpp
void countDown(int n) {
    if (n == 0) return;
    countDown(n - 1);
}
int main() {
    countDown(-1);          // never reaches 0
}
```
### 9.2 From the command line
```bash
g++ -g -O0 crash.cpp -o crash     # build
./crash                           # Segmentation fault
gdb ./crash                       # open it in gdb
```

| Part | Meaning |
|---|---|
| `-g` | Keep names and line numbers for the debugger |
| `-O0` | No optimisation, so the code runs as written |
| `-o crash` | Name of the program to create |

| Syntax | Use |
|---|---|
| `g++ -g main.cpp util.cpp -o app` | Build several files |
| `gdb ./app` | Debug a program |
| `gdb --args ./app 10 abc` | Debug with arguments |
| `gdb -p <pid>` | Attach to a running program, such as a hung one |

### 9.3 Inside gdb
```
(gdb) run                 start the program; it stops at the crash
(gdb) bt 5                the 5 newest calls
(gdb) bt -3               the 3 oldest calls
(gdb) frame 1             switch to call number 1
(gdb) print n             show a value
(gdb) list                show the code around that line
(gdb) quit                leave gdb
```
`bt` means backtrace: the chain of function calls. `#0` is the newest, and the last one is `main`. It needs no input, and works after the program has stopped.

| Command | Use |
|---|---|
| `run 10 abc` | Run with arguments |
| `run < in.txt` | Take input from a file |
| `break countDown` or `break crash.cpp:3` | Pause at a function or line |
| `next` | Run one line, stepping over function calls |
| `step` | Run one line, going into function calls |
| `continue` | Carry on to the next breakpoint |
| `bt full` | Calls with their local variables |

For a hang: `run`, press Ctrl+C, then `bt`. On macOS the usual debugger is `lldb`, where `run` and `bt` also work.
### 9.4 Stack overflow
A stack overflow happens when function calls and local variables need more space than the stack has. It usually causes a segmentation fault.

| Cause | Fix |
|---|---|
| Base case never reached | Correct the condition, such as `n <= 0` |
| Recursion too deep for the input | Use a loop or your own `std::stack` |
| Huge local array | Use a `vector` |

- In `bt`, the sign is the same function repeated thousands of times.
- An infinite loop reuses one frame, so it hangs but doesn't overflow by itself.
- `ulimit -s` in the terminal shows the stack limit in KB (often 8192, which is 8 MB). `ulimit -s 16384` raises it for that terminal session, which only delays endless recursion.
---
---
## 10. Struct size and padding

Alignment means the address of a value must be a multiple of some number: 4 for `int`, 8 for `double`. Padding is the unused bytes the compiler adds to keep members aligned. The CPU reads aligned values efficiently; unaligned ones can be slower, or fault on some processors.

The sizes below are for typical 64-bit systems.
### 10.1 Working out the size
Size = sum of the data members + padding (between them and at the end).

1. Place each member at the next multiple of its alignment.
2. Round the total up to a multiple of the largest alignment in the struct.

```cpp
struct A { char a; int b; char c; };
//         1  +  4  +  1   = 6 bytes of data
//         + 3 after a, + 3 after c = 6 bytes of padding
//         sizeof(A) = 12
```
```
byte:   0    1 2 3    4 5 6 7    8    9 10 11
       [a]  [ pad ]  [   b   ]  [c]  [  pad  ]
```
The padding at the end keeps `b` aligned in an array of `A`.

```cpp
struct C { char a; double d; int i; };
// a: byte 0
// d: next multiple of 8, bytes 8 to 15
// i: bytes 16 to 19
// total 20, rounded up to a multiple of 8 = 24
```
### 10.2 Member order
```cpp
struct B { int b; char a; char c; };    // 8: same members as A, which is 12
```
```
byte:   0 1 2 3    4    5    6 7
       [   b   ]  [a]  [c]  [pad]
```
Put large members first to save space. The compiler won't reorder them for you.

---
---
## 11. Memory leaks and program crashes

### 11.1 What is a memory leak
Memory the program took and never gave back, although it no longer needs it.
```cpp
void handleRequest() {
    char* buffer = new char[1024];     // take 1 KB
    // use it
}                                      // no delete: the 1 KB stays allocated
```
When the function returns, the pointer `buffer` (on the stack) disappears, but the 1 KB on the heap stays. Nobody has its address, so nobody can free it. Every call adds another 1 KB.

A leak can also happen while you still hold a pointer: the memory is reachable but grows without limit.
```cpp
std::vector<std::string> history;                            // never cleared
void log(const std::string& s) { history.push_back(s); }     // grows forever
```
### 11.2 How it affects a program
The OS reclaims memory only when the process ends. Until then, leaked memory stays occupied. A server leaking 1 KB per request, at 1,000 requests a second, loses about 1 MB a second, or about 3.6 GB an hour.

1. The program uses more and more memory.
2. The machine starts swapping, so everything slows down.
3. `new` may fail with `std::bad_alloc`.
4. On Linux, the OOM killer may end a process.

It matters little for a program that runs briefly, though it is still a bug. It is serious for servers, background services and device software that run for months.

| Find | Prevent |
|---|---|
| Watch memory use grow with `top` | `std::vector`, `std::string` |
| `valgrind --leak-check=full ./app` | `unique_ptr` and RAII |
| `-fsanitize=address` (reports leaks on Linux) | Limits on caches and logs |
### 11.3 What happens when a program crashes
1. The program does something illegal, such as touching an address it has no permission for.
2. The CPU raises a fault and the OS sends a signal, usually `SIGSEGV`.
3. If enabled, the OS writes a core dump: a snapshot of the memory for debugging.
4. The OS destroys the process and reclaims its whole virtual memory.

| Area | After the process ends |
|---|---|
| Stack | Released |
| Heap, including leaked memory | Released |
| Data and BSS | Released, and changed values are lost |
| Text | Removed from this process |
| Page tables | Released |

- The same release happens on a normal exit.
- If another process uses the same code or shared library, that physical copy stays in RAM for it.
- The program file on disk isn't changed, so the next run starts with the original values.
### 11.4 Released is not cleaned up
The OS takes the memory back, but in a crash your destructors don't run.

| Resource | After a crash |
|---|---|
| Memory | Returned by the OS |
| Open files and sockets | Closed by the OS |
| Output still in the program's buffer | Lost |
| Shared memory objects and temporary files | Remain |
| A half-written file | Stays half-written |

Releasing memory at a crash is no cure for a leak: the service stops working, and after a restart the leak grows again.
### 11.5 Out-of-bounds access
It is undefined behaviour and doesn't always crash.

| What gets overwritten | Typical result |
|---|---|
| Unmapped or read-only memory | Immediate `SIGSEGV` |
| Another variable | No crash, just wrong results |
| The return address on the stack | Crash when the function returns, or "stack smashing detected" |
| A heap block's header | Crash later, inside `new`, `delete`, `malloc` or `free` |

---
---
## 12. Using -> and .

A pointer holds the address of an object. A reference is another name for an object. `.` takes a member from an object, and `->` takes a member from the object that a pointer points to.
### 12.1 The rule
Look at what is on the left.

| Left side | Use |
|---|---|
| An object | `.` |
| A reference to an object | `.` |
| A pointer to an object | `->` |

`p->val` is a shortcut for `(*p).val`: follow the pointer to the object, then take the member. The brackets matter, because `*p.val` would mean `*(p.val)`.
```cpp
struct ListNode {
    int val;
    ListNode* next;
};

int main() {
    ListNode n{5, nullptr};          // object
    ListNode& r = n;                 // reference to the object
    ListNode* p = &n;                // pointer to the object
    ListNode*& rp = p;               // reference to the pointer
    ListNode** pp = &p;              // pointer to the pointer

    int sum = n.val + r.val + p->val + rp->val + (*pp)->val;     // all read the same 5
    return sum == 25 ? 0 : 1;
}
```

| Declared as | Access |
|---|---|
| `ListNode n` | `n.val` |
| `ListNode& r` | `r.val` |
| `ListNode* p` | `p->val` |
| `ListNode*& rp` | `rp->val` |
| `ListNode** pp` | `(*pp)->val` |
### 12.2 Points to remember
- A reference to a pointer is still a pointer underneath, so use `->`.
- In `head->next->val`, `head->next` is itself a pointer, so `->` is used again.
- A smart pointer uses both: `s->val` reaches the object, and `s.reset()` calls a function of the smart pointer itself.
- Using `->` on a null pointer is undefined behaviour and usually crashes.

---
---
## 13. SDE 2 follow-ups

- **Permissions are per page.** A page can be read-only, writable or executable. Writing to a read-only page crashes the program.
- **Frames come on demand.** After `new int[1000000]`, many pages typically get a frame only when first touched.
- **Overcommit:** on Linux, `malloc` may succeed without the RAM being there. If memory runs out later, the OOM killer ends a process.
- **Same virtual address, different frames.** Two processes can both use `0x404028`. After `fork`, parent and child share frames until one writes (**copy-on-write**).
- **You only see virtual addresses.** They usually change between runs because of address randomisation (ASLR).
- **Not every variable has an address.** An optimised local may live only in a register.
- **An allocation costs more than asked.** `malloc(4)` takes bookkeeping and a minimum block (typically 32 bytes in 64-bit glibc).
- **The page table has levels.** x86-64 typically uses 4 levels with 4 KB pages, so a TLB miss costs several memory reads.
- **Page size trade-off:** bigger pages (2 MB huge pages) mean fewer TLB misses but more wasted space inside a page.
- **Check the size:** `getconf PAGESIZE`. It is 4096 on x86-64 Linux and **16384 on this Mac**, so the offset is wider there.
---
---
## 14. Interview lines

- **`->` and `.`:** "I use `.` on an object or a reference, and `->` on a pointer. `p->val` is short for `(*p).val`."
- **Memory leak:** "Memory that is allocated and never released although it is no longer needed. The OS reclaims it only when the process exits, so in a long-running program usage keeps growing. I prevent leaks with RAII and find them with Valgrind or sanitizers."
- **Crash:** "When a process crashes, the OS reclaims its whole address space, including the stack, heap and globals, and closes its file descriptors. Destructors don't run, so unflushed data can be lost and external objects such as shared memory may remain."
- **Struct padding:** "Each member is aligned to its own requirement, and the struct's size is rounded up to the largest alignment, so member order affects size. I order members from large to small."
- **GDB:** "I build with `-g`, run the program in gdb, and use `bt` at the crash to find the failing call, then `frame` and `print` to inspect values. For a hang I interrupt or attach, then take a backtrace."
- **Stack overflow:** "Endless or very deep recursion adds a frame per call until the stack runs out. An infinite loop doesn't. I confirm it with a backtrace and fix the base case or use iteration."
- **Memory bugs:** "The main ones are leaks, use after free, double free, dangling pointers, uninitialised reads and out-of-bounds access. I prevent them with containers that manage their own memory, and find them with AddressSanitizer or Valgrind."
- **Bytes:** "Memory is byte-addressable. A 4-byte `int` occupies four consecutive addresses, usually aligned to 4, and its address is that of the first byte."
- **Contiguity:** "An allocation is contiguous in virtual memory. Paging lets the physical pages be scattered. Fragmentation can still make a large request fail."
- **Virtual memory:** "It gives each process its own address space. It's divided into pages, which the page table maps to frames in RAM. The MMU translates, the TLB caches translations, and a page fault brings in a missing page."
- **An address in code:** "`&x` is a virtual address. Its upper bits select a page, which the page table maps to a frame, and the lower 12 bits are the offset within it."
- **Memory layout:** "A process has five areas. Text holds the compiled code and string literals and is read-only. Data holds globals and statics with a non-zero value, and BSS those starting at zero. The heap holds memory from `new`, which I release. The stack holds function frames with local variables and is freed automatically."
- **Static vs global:** "Both last for the whole program and live in data or BSS. They differ in visibility."
- **`static` and `extern`:** "`static` controls lifetime inside a function and visibility at file scope, where a static global has internal linkage. `extern` lets files share one global defined elsewhere. I limit mutable globals because they make code harder to debug and test."
- **Read-only data:** "It has its own section, `.rodata`. It's often grouped with text, though modern Linux usually loads it separately."
- **String literal:** "Writing through a pointer to a literal is undefined behaviour and usually segfaults. I declare it `const char*`, or use a `char` array or `std::string` if I need to modify it."
- **`new` vs `malloc`:** "`malloc` and `free` are C functions that allocate and release raw bytes. `new` and `delete` are C++ operators that also call the constructor and destructor. `new` is type safe and throws on failure, while `malloc` returns `void*` and gives `nullptr`. The pairs must never be mixed."
---
---
## 15. My questions, short answers

Q1. Is RAM divided into 1-byte boxes, and does an `int` get 4?  
Yes: 4 consecutive bytes, as `sizeof(int)` is usually 4.

Q2. Is allocation always in continuous blocks?  
In virtual memory, yes. In RAM, no.

Q3. What if only scattered blocks are free?  
Scattered frames are fine through paging. Scattered gaps in virtual addresses can't serve one request.

Q4. What is virtual memory?  
A private address space per process, mapped page by page to frames.

Q5. How do virtual memory, pages, frames, RAM and a variable's address connect?  
The address of a variable is virtual. Its page is looked up in the page table, which gives the frame in RAM holding the value, at the same offset.

Q6. Is moving pages to disk called paging?  
Paging is the whole scheme of pages mapped to frames. Moving a page to disk and back is swapping (page out, page in).

Q7. What is a virtual address space, and how is memory given to two programs running at once?  
It is the private set of addresses a process can use. Each process has its own page table, and frames are handed out page by page as needed. The same virtual address in two processes can lead to different frames.

Q8. Is read-only data its own segment, or part of text?  
It is its own section (`.rodata`), often grouped with text. In the five-area model, string literals are under text.

Q9. What does "writing to a string literal is undefined behaviour and usually crashes" mean?  
The literal is in read-only memory. C++ promises nothing if you write to it, and in practice you usually get a segmentation fault.

Q10. When would I ever write to a string literal?  
By accident: through a `char*` that points at it, by passing it to a function that modifies its argument, or to `strtok`.

Q11. Apart from function calls, what does the stack hold?  
Everything on it belongs to a call: local variables, parameters, the return address, saved registers and temporaries. On Linux, command-line arguments and environment variables sit at the top too.

Q12. Can nothing be allocated dynamically from the stack?  
Not in standard C++. `alloca` and variable length arrays are non-standard; `new` and `malloc` use the heap.

Q13. How are `new`, `delete`, `malloc` and `free` linked?  
All manage heap memory. `new` gets memory through `operator new`, which usually calls `malloc`, then runs the constructor. `delete` runs the destructor, then releases the memory, usually through `free`.

Q14. What is the difference between `new` and `malloc`, and between `delete` and `free`?  
`new` and `delete` construct and destroy objects. `malloc` and `free` only allocate and release raw bytes.

Q15. `global` isn't a C++ keyword, so what is a global?  
A variable declared outside every function and class (namespace scope).

Q16. Does a static variable stay the same throughout the program?  
It exists for the whole program, but its value can change. `const` is what stops changes.

Q17. Is `extern` beneficial?  
Yes, when files must share one variable. Mutable globals should still be used sparingly.

Q18. What does "file" mean: the header or the source file?  
One `.cpp` file with everything it includes: a translation unit.

Q19. What are `run`, `bt` and `ulimit -s`?  
`run` starts the program inside gdb and `bt` lists the active function calls. `ulimit -s` is a terminal command showing the stack size limit in KB.

Q20. Does `bt` mean backtrack, and does it need input?  
It means backtrace. It needs no input; an optional number limits how many calls are shown.

Q21. Is the size of a struct the sum of all its variables plus padding?  
Yes, for a plain struct: the data members plus the padding between them and at the end.

Q22. After a crash or an out-of-bounds access, is the stack and heap memory released?  
Yes. When the process ends, the OS reclaims all its memory. An out-of-bounds access is undefined behaviour and doesn't always cause a crash.

Q23. Are the text, BSS and static data released automatically too?  
Yes, the whole virtual memory of the process goes. Shared code stays in RAM only if other processes use it, and the program file on disk is unchanged.

Q24. If a crash releases memory, what is a memory leak and how does it affect the program?  
Memory that is never released while the program runs. It keeps growing until the program or machine slows down or runs out of memory.

Q25. When do I use `->` and when `.`, given pointers and references?  
Use `->` when the left side is a pointer, and `.` when it is an object or a reference to one. A reference to a pointer still uses `->`.

---
---
## Reference

- Prepared notes: [[Cpp-Fundamentals]] section 1, [[Linux-OS]] section 3
- [Virtual memory in operating systems (GeeksforGeeks)](http://geeksforgeeks.org/operating-systems/virtual-memory-in-operating-system/)
- [Memory layout of a C program (GeeksforGeeks)](https://www.geeksforgeeks.org/c/memory-layout-of-c-program/)
