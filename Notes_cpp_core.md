# C++ Core Notes

## Table of contents

- [1. Compiling and debugging](#1-compiling-and-debugging)
	- [1.1 The compilation pipeline (`a.cpp` -> `a`)](#11-the-compilation-pipeline-acpp---a)
	- [1.4 Debugging with GDB](#14-debugging-with-gdb)
- [2. Truthiness: what counts as true or false](#2-truthiness-what-counts-as-true-or-false)
- [3. Pointers vs references](#3-pointers-vs-references)
- [4. The `&` operator: three meanings](#4-the--operator-three-meanings)
- [5. Choosing between `->` and `.`](#5-choosing-between---and-)
- [6. Enum, struct and class](#6-enum-struct-and-class)
	- [6.4 Struct vs class](#64-struct-vs-class)
- [7. Virtual functions, vTable and vPtr](#7-virtual-functions-vtable-and-vptr)
	- [7.2 Virtual function](#72-virtual-function)
	- [7.7 Virtual destructor](#77-virtual-destructor)
	- [7.8 vTable (virtual table)](#78-vtable-virtual-table)
- [8. Classes: constructors, copying, moving and the rule of 3, 5 and 0](#8-classes-constructors-copying-moving-and-the-rule-of-3-5-and-0)
	- [8.3 Initialiser list](#83-initialiser-list)
	- [8.6 Copy constructor and copy assignment](#86-copy-constructor-and-copy-assignment)
	- [8.9 Move constructor](#89-move-constructor)
	- [8.10 Rule of three](#810-rule-of-three)
	- [8.11 Rule of five](#811-rule-of-five)
	- [8.12 Rule of zero](#812-rule-of-zero)
	- [8.13 Which classes need these rules](#813-which-classes-need-these-rules)
- [9. Class and OOP keywords](#9-class-and-oop-keywords)
	- [9.16 `noexcept`](#916-noexcept)
- [10. Initialisation of variables](#10-initialisation-of-variables)
	- [10.4 Narrowing](#104-narrowing)
- [11. The four OOP ideas, one sentence each](#11-the-four-oop-ideas-one-sentence-each)
- [12. My questions, short answers](#12-my-questions-short-answers)
- [13. Related notes](#13-related-notes)

---

**Abbreviations**
- **GDB:** GNU Debugger
- **OOP:** object-oriented programming

---

## 1. Compiling and debugging

### 1.1 The compilation pipeline (`a.cpp` -> `a`)

1. **Preprocessing** (`g++ -E`): expands `#include`, `#define` and `#ifdef`, and strips comments. Output: plain C++ text (`.i`).
2. **Compilation** (`g++ -S`): parses, type-checks, optimises, and lowers the code to human-readable assembly (`.s`).
3. **Assembly** (`g++ -c`): converts the assembly to binary machine code, packaged as an object file with unresolved symbols (`.o`).
4. **Linking** (`g++ a.o -o a`): resolves symbols against libraries (the C++ standard library and `libc`) and merges everything into one runnable binary.
5. **Running** (`./a`): the OS loader maps the binary into memory and jumps to the entry point. The CPU runs native machine code directly, with no runtime translation.

### 1.2 Compile and run

```bash
g++ -std=c++17 code.cpp -Wall -g -O0 -o out
./out
```
### 1.3 Flags

| Flag         | Meaning                                                                                                 |
|--------------|---------------------------------------------------------------------------------------------------------|
| `-std=c++17` | `std` is short for "standard". Compiles the code using the C++17 standard.                              |
| `-g`         | Adds debug info, so the debugger can show file names, line numbers and variables.                       |
| `-o out`     | `o` is for "output". Names the executable `out`. Without it, the name is `a.out`.                       |
| `-Wall`      | `W` is for "warning". Enables many common warnings, but not all of them.                                |
| `-O0`        | Letter O, then zero. Turns off optimisation, which makes debugging easier and runs the code as written. |

Build several files into one program: `g++ -g main.cpp util.cpp -o app`. Flags for threads: section 1 of `MultiThreading.md`.

### 1.4 Debugging with GDB

GDB is a debugger: it runs your program under its control, so you can see where it crashed and look at its values. It works on the compiled program, not on the `.cpp` file.

Build with `-g -O0`, run the program to see the crash, then open it in gdb. `crash.cpp` is the stack overflow file in section 9 of `Notes_memory.md`:
```bash
g++ -g -O0 crash.cpp -o crash     # build
./crash                           # Segmentation fault
gdb ./crash                       # open it in gdb
```
Ways to start gdb:

| Syntax                    | Use                                             |
|---------------------------|-------------------------------------------------|
| `gdb ./app`               | Debug a program                                 |
| `gdb --args ./app 10 abc` | Debug with arguments                            |
| `gdb -p <pid>`            | Attach to a running program, such as a hung one |

Commands at the `(gdb)` prompt:

| Command                                          | Use                                                           |
|--------------------------------------------------|---------------------------------------------------------------|
| `run`, `r`                                       | Start the program; it stops at the crash                      |
| `run 10 abc`                                     | Run with arguments                                            |
| `run < in.txt`                                   | Take input from a file                                        |
| `break countDown`, `break crash.cpp:3`, `b main` | Pause at a function or a line                                 |
| `next`, `n`                                      | Run one line, stepping over function calls                    |
| `step`, `s`                                      | Run one line, going into function calls                       |
| `continue`, `c`                                  | Carry on to the next breakpoint                               |
| `print n`, `p ans`                               | Show a value                                                  |
| `list`                                           | Show the code around that line                                |
| `bt`                                             | Show the backtrace: the chain of function calls that led here |
| `bt 5`                                           | The 5 newest calls                                            |
| `bt -3`                                          | The 3 oldest calls                                            |
| `bt full`                                        | Calls with their local variables                              |
| `frame 1`                                        | Switch to call number 1                                       |
| `info threads`                                   | List all threads                                              |
| `quit`, `q`                                      | Leave gdb                                                     |

- `bt` means backtrace. `#0` is the newest call, and the last one is `main`. It needs no input, and works after the program has stopped.
- To find the cause of a crash, type `run`, wait for the program to stop, then type `bt`.
- For a hang: `run`, press Ctrl+C, then `bt`.
- Build on the machine where you run gdb: an executable built on one OS will not run on another.
- `lldb`, the debugger of the LLVM toolchain, also accepts `run` and `bt`.

---

## 2. Truthiness: what counts as true or false

- `0` (all bits 0) is false. **Any** non-zero value (1, -1, 42, ...) is true, not just 1.
- This applies to ints, pointers (`nullptr` is false) and floats in `if`, `while`, `&&` and `||` conditions.
- Bugs this causes: `if (m[key])` in section 7 of `Notes_containers.md`, `if (s.find(...))` in section 6 of `Notes_strings.md`, and `isupper(c) == true` in section 8 of `Notes_strings.md`.

---

## 3. Pointers vs references

**Pointer** (`int* p = &x;`): holds the address of `x`. `*p` dereferences to the value, and `&x` is the address-of operator.

**Reference** (`int& r = x;`): another name (an alias) for `x`. It must be bound when it is declared. Use `r` directly, with no `*`, and `&r == &x`.

| Property   | Pointer                                          | Reference                      |
|------------|--------------------------------------------------|--------------------------------|
| Reassign   | yes: `p = &y`                                    | no: bound once, at declaration |
| Null       | yes                                              | no                             |
| Arithmetic | yes: `p++`, `p + 1` move by `sizeof(type)` bytes | no: `r++` increments the value |
| Access     | needs explicit `*` (and `->`)                    | use `r` directly               |

- **Pointer pros:** nullable (works as "optional"), reassignable (iterators, linked structures), arithmetic (walking a buffer), required for `new` / `delete` and C APIs.
- **Pointer cons:** can be null or dangling (segfault, undefined behaviour), easy to leak memory, verbose (`*` and `->` everywhere), no guarantee it points to a valid object.
- **Reference pros:** never null (safer), clean syntax, the idiomatic way to pass parameters (`void f(vector<int>& v)` avoids a copy), and a `const` reference avoids the copy while blocking changes.
- **Reference cons:** must be initialised when declared (no "declare now, bind later"), cannot be reseated (less flexible for re-pointing in linked lists and trees), no arithmetic.

A pointer and a reference to the same memory:
```cpp
int val = 100;
int* p = &val;          // p holds the address of val
int& ref = val;         // ref is just another name for val, with no separate address

// &val, p and &ref are all the same address: ref is an alias, not a new object
ref = 200;              // now val == 200 and *p == 200 too: same memory location
```
- **Key point:** a reference has no address of its own to inspect. `&ref` always equals the address of the thing it refers to.

- `->` and `.` on pointers, references and iterators: section 5.

---

## 4. The `&` operator: three meanings

1. **Address-of:** `int* p = &val;`. Applied to an existing variable or expression, it produces a pointer.
2. **Reference declarator:** `int& ref = val;`, `void f(vector<int>& v);`. It appears in a type, right after the type name, and only in declarations.
3. **Bitwise AND:** `int r = a & b;`. It sits between two integer values in an expression (section 1 of `Notes_bits.md`).

**How to tell them apart:** `&` right after a type name (`int&`, `T&`) is a reference type. `&` before an existing variable in an expression (`&val`) is address-of.

---

## 5. Choosing between `->` and `.`

A pointer holds the address of an object, and a reference is another name for an object (section 3). `.` takes a member from an object, and `->` takes a member from the object that a pointer points to.

**The rule:** look at what is on the left. Use `.` on an object or a reference to one, and `->` on a pointer or an iterator.
- `p->val` is short for `(*p).val`: follow the pointer, then take the member.
- A **reference** is another name for an object, so it uses `.`. A reference to a **pointer** still uses `->`.
- An **iterator** behaves like a pointer, so a map entry is read with `it->first` and `it->second`.
- In `head->next->val`, `head->next` is itself a pointer, so `->` is used again.

| Left side                     | Example                 |
|-------------------------------|-------------------------|
| Object                        | `n.val`, `nodes.size()` |
| Reference                     | `r.val`, `entry.second` |
| Pointer                       | `p->val`                |
| Iterator                      | `it->second`            |
| Pointer stored in a container | `nodes[0]->val`         |
| Reference to a pointer        | `rp->val`               |
| Pointer to a pointer          | `(*pp)->val`            |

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
    Node*& rp = p;                                // reference to a pointer
    Node** pp = &p;                               // pointer to a pointer
    int a = n.val + r.val + p->val;               // object, reference, pointer
    a += rp->val + (*pp)->val;                    // still ->; a pointer to a pointer needs (*pp)->

    std::map<std::string, int> age{{"Asha", 25}};
    auto it = age.find("Asha");
    if (it != age.end()) a += it->second;         // iterator: ->

    for (auto& entry : age) a += entry.second;    // reference to a pair: .

    std::vector<Node*> nodes{p};
    a += nodes[0]->val;                           // the element is a pointer: ->
    a += nodes.back()->val;                       // . on the vector, -> on the element
    return a == 85 ? 0 : 1;
}
```

### 5.1 Traps with `->` and `.`

- **Trap:** `*p.val` means `*(p.val)`, not `(*p).val`. Use `p->val`.
- **Trap:** `it->second` on `end()` is undefined behaviour. Check `it != m.end()` first.
- **Trap:** `->` on a null pointer is undefined behaviour and usually crashes.
- A smart pointer uses both: `s->val` reaches the object, and `s.reset()` acts on the smart pointer.

**Practice:** 206 Reverse Linked List, 203 Remove Linked List Elements.

---

## 6. Enum, struct and class

C++ lets you define your own types. An enum is a type for a fixed set of choices. A struct and a class group related data with the functions that work on it.

### 6.1 Enum

An enum is a type that can hold one of a fixed set of named values.

The problem it solves: in `int state = 2;` nothing says what 2 means, or stops someone storing 57. An enum gives each choice a name.
```cpp
enum class State { Idle, Running, Failed };
State s = State::Running;
```
Behind each name is a whole number. The first is 0 and each next one is one more. If you set a value, counting continues from it.
```cpp
enum class Code { Ok, Created = 200, Accepted, NotFound = 404, Gone };
//                0       200         201          404        405
```
- Values can only be whole numbers. Characters and build-time constant expressions such as `1 << 2` are allowed; decimals and strings aren't.
- A local enum variable isn't set automatically. `State s{};` gives 0, so it is clearest to write a named value.

|                   | `enum`   | `enum class`     |
|-------------------|----------|------------------|
| Write a value as  | `Red`    | `State::Idle`    |
| Converts to `int` | Silently | Only with a cast |
| Name clashes      | Possible | No               |

```cpp
enum Light { Red, Green };
int a = Green;                              // allowed: silently becomes 1

enum class State { Idle, Running };
int b = static_cast<int>(State::Running);   // a cast is needed
```
Use `enum class` by default. To get text for a value, write a function:
```cpp
const char* name(State s) {
    switch (s) {
        case State::Idle:    return "idle";
        case State::Running: return "running";
    }
    return "unknown";
}
```
- With `-Wall`, the compiler can warn when a `switch` misses a value, as long as there is no `default:`.
- `static_cast<State>(57)` isn't checked, so validate numbers that come from outside.
- `enum class State : std::uint8_t` stores each value in 1 byte (`<cstdint>`).

### 6.2 Struct

A struct is a type that groups related values under one name, so they can be passed around together. It can have functions and constructors too. Its members are public by default.
```cpp
struct Point {
    int x;
    int y;
};

int main() {
    Point p{2, 3};
    p.x = 5;                 // members are public by default
}
```
A struct can also use `private` and `protected`:
```cpp
struct Counter {
    void add() { ++count_; }                 // public
    int count() const { return count_; }
private:
    int count_ = 0;
};
```

### 6.3 Class

A class groups data with the functions that work on it. Its members are private by default, so outside code uses the public functions, and those can protect the data.
```cpp
class Account {
public:
    void deposit(int amount) { if (amount > 0) balance_ += amount; }
    int balance() const { return balance_; }
private:
    int balance_ = 0;        // rule: changes only through deposit
};
```
Section 8 covers classes in detail.

### 6.4 Struct vs class

In C++ the two can do the same things. Only the defaults differ.

|                                            | `struct` | `class` |
|--------------------------------------------|----------|---------|
| Default for members                        | Public   | Private |
| Default for inheritance                    | Public   | Private |
| Functions, constructors, virtual functions | Yes      | Yes     |
| Can use `public`, `protected`, `private`   | Yes      | Yes     |

| Use      | When                                                      | Example                                        |
|----------|-----------------------------------------------------------|------------------------------------------------|
| `struct` | Plain data, where any value of each member is acceptable  | A point, a linked list node, a settings record |
| `class`  | There are rules to protect, so the data should be private | An account, a buffer that owns memory          |

Both are common in C++ code. The choice tells the reader what to expect.

For the size of a struct and its padding, see section 10 of `Notes_memory.md`.

---

## 7. Virtual functions, vTable and vPtr

### 7.1 Inheritance

Inheritance lets one class, the derived class, receive the members of another, the base class, and add or replace behaviour. It models an "is a" relationship: a dog is an animal. It lets code be reused, and lets a base pointer or reference work with any derived object.
```cpp
#include <iostream>

struct Animal {                                          // base class
    void eat() const { std::cout << "eats "; }
};
struct Dog : Animal {                                    // derived class: syntax is ": Base"
    void bark() const { std::cout << "woof"; }
};

int main() {
    Dog d;
    d.eat();                 // inherited from Animal
    d.bark();                // Dog's own
}
```
- A derived object contains a base part and its own part.
- `final` on a class stops it from being inherited.

### 7.2 Virtual function

A member function of a base class, marked `virtual`, that a derived class can replace. Through a base pointer or reference, the object's real type decides which version runs. This is dynamic polymorphism.
```cpp
struct Base {
    virtual void greet() const {}                 // syntax: virtual, then the function
};
struct Derived : Base {
    void greet() const override {}                // the replacement
};
```
Constructors can't be virtual. Destructors can.

### 7.3 Polymorphism

Polymorphism means the same name behaving in different ways.

Compile-time polymorphism: the compiler chooses the function while building, through function overloading or operator overloading.
```cpp
#include <iostream>
#include <string>

void print(int)                { std::cout << "number "; }
void print(const std::string&) { std::cout << "text "; }     // function overloading

struct Point {
    int x, y;
    Point operator+(const Point& o) const { return {x + o.x, y + o.y}; }   // operator overloading
};

int main() {
    print(5);                                  // print(int)
    print(std::string("hi"));                  // print(string)
    Point p = Point{1, 2} + Point{3, 4};       // {4, 6}
    std::cout << p.x << ' ' << p.y;
}
```
Run-time polymorphism: the object's real type chooses the function while the program runs, through inheritance and virtual functions.
```cpp
#include <iostream>

struct Shape {
    virtual void draw() const { std::cout << "shape "; }
};
struct Circle : Shape {
    void draw() const override { std::cout << "circle "; }
};

void render(const Shape& s) { s.draw(); }      // chosen at run time

int main() {
    render(Shape{});      // shape
    render(Circle{});     // circle
}
```

### 7.4 Pure virtual function and abstract class

A pure virtual function is a virtual function declared with `= 0`. It says that derived classes must provide their own version.

An abstract class has at least one pure virtual function. You can't create an object of it, but you can use pointers and references to it. Its role is to define what every derived class must be able to do.
```cpp
struct Shape {
    virtual double area() const = 0;          // pure virtual
    virtual ~Shape() = default;
};
struct Square : Shape {
    double side = 2;
    double area() const override { return side * side; }
};

Shape s;                    // error: Shape is abstract
Square sq;                  // fine
const Shape& ref = sq;      // fine: ref.area() returns 4
```
- A derived class that doesn't replace every pure virtual function is also abstract.
- An interface is an abstract class with only pure virtual functions and a virtual destructor.

### 7.5 `override` and `final`

`override` is written in a derived class, after the parameter list and any `const`. It asks the compiler to check that the function really replaces a base virtual function.
```cpp
struct Base {
    virtual void greet() const {}
    virtual ~Base() = default;
};
struct Wrong : Base {
    void greet() {}                     // const missing: a new function, no error
};
struct Safe : Base {
    void greet() override {}            // error: nothing in Base matches
};
struct Right : Base {
    void greet() const override {}      // replaces Base::greet
};
```
`final` stops further changes:

| Syntax                         | Meaning                                   |
|--------------------------------|-------------------------------------------|
| `void greet() const final;`    | No class further down can replace `greet` |
| `struct Leaf final : Base {};` | No class can inherit from `Leaf`          |

### 7.6 Construction and destruction order

```cpp
#include <iostream>

struct Base {
    Base()          { std::cout << "Base constructor\n";    hello(); }
    virtual ~Base() { std::cout << "Base destructor\n"; }
    virtual void hello() const { std::cout << "Base hello\n"; }
};
struct Derived : Base {
    Derived()  { std::cout << "Derived constructor\n"; }
    ~Derived() { std::cout << "Derived destructor\n"; }
    void hello() const override { std::cout << "Derived hello\n"; }
};

int main() {
    Base* p = new Derived();
    delete p;
}
```
Output:
```
Base constructor
Base hello
Derived constructor
Derived destructor
Base destructor
```
- Construction runs the base first, then the derived class, because the derived part is built on top of the base.
- Destruction is the reverse: derived first, then base.
- A virtual call inside a constructor or destructor runs the version of the class being built or destroyed, here `Base hello`.
- Calling a pure virtual function this way is undefined behaviour.

### 7.7 Virtual destructor

A destructor runs automatically when an object is destroyed, to release what it took. A derived object has a base part and a derived part, so both destructors must run.
```cpp
#include <iostream>

struct Base {
    virtual ~Base() { std::cout << "Base destroyed\n"; }
};
struct Derived : Base {
    int* marks = new int[100];
    ~Derived() { delete[] marks; std::cout << "Derived destroyed\n"; }
};

int main() {
    Base* p = new Derived();     // base pointer, derived object
    delete p;
}
```

| `~Base` is  | `delete p` runs          | Result                                        |
|-------------|--------------------------|-----------------------------------------------|
| Not virtual | Typically only `~Base`   | `marks` leaks; officially undefined behaviour |
| `virtual`   | `~Derived`, then `~Base` | Everything is released                        |

Why: for a non-virtual destructor, the pointer's type (`Base*`) decides which one is called. `virtual` lets the object's real type decide.

Rule: a base class whose derived objects are deleted through a base pointer needs a virtual destructor.

### 7.8 vTable (virtual table)

Must read for better understanding: [vTable and vPtr in C++ (GeeksforGeeks)](https://www.geeksforgeeks.org/cpp/vtable-and-vptr-in-cpp/)

The vTable and vPtr are how compilers typically implement virtual functions; the C++ standard doesn't require them.

A table of function pointers that the compiler creates for each class that has or inherits a virtual function. It has one entry for each virtual function, pointing to the most derived version for that class. There is one table per class, shared by all its objects.

An abstract class typically still has a vTable. The entry for a pure virtual function points to an error handler.

### 7.9 vPtr (virtual pointer)

A hidden pointer that the compiler adds to each object of such a class. It points to the vTable of the object's class. A class with no virtual functions, of its own or inherited, gets no vPtr.

During construction and destruction, the vPtr points to the vTable of the class being built or destroyed, so virtual calls there don't reach the derived version.

### 7.10 Example: a virtual call through a base pointer

```cpp
#include <iostream>

struct Animal {
    virtual void sound() const { std::cout << "..."; }
    virtual void move() const  { std::cout << "walks"; }
    void sleep() const         { std::cout << "sleeps"; }   // not virtual: in no vTable
};
struct Dog : Animal {                                       // replaces both
    void sound() const override { std::cout << "woof"; }
    void move() const override  { std::cout << "runs"; }
};
struct Fish : Animal {                                      // replaces only move
    void move() const override  { std::cout << "swims"; }
};

int main() {
    Animal a;
    Dog d1, d2;
    Fish f;
    const Animal* zoo[] = {&a, &d1, &d2, &f};
    for (const Animal* x : zoo) {
        x->sound();
        std::cout << ' ';
        x->move();
        std::cout << '\n';
    }
}
```
Output, although every pointer has the same type, `Animal*`:
```
... walks        a
woof runs        d1
woof runs        d2
... swims        f
```
One vTable per class:
```
Animal's vTable          Dog's vTable             Fish's vTable
[0] Animal::sound        [0] Dog::sound           [0] Animal::sound    (not replaced)
[1] Animal::move         [1] Dog::move            [1] Fish::move
```
One vPtr per object:
```
a   [ vPtr ] ──►  Animal's vTable
d1  [ vPtr ] ──►  Dog's vTable
d2  [ vPtr ] ──►  Dog's vTable       (d1 and d2 share it)
f   [ vPtr ] ──►  Fish's vTable
```
For `x->sound()` when `x` points to `f`, the program:
1. Follows `x` to the object `f`.
2. Reads its vPtr, which leads to Fish's vTable.
3. Takes entry `[0]`, the one for `sound`.
4. Calls the function found there, `Animal::sound`.

### 7.11 Cost of virtual functions

- Memory: one vPtr per object (8 bytes on 64-bit), so `sizeof(Animal)` is 8 although it has no data. One vTable per class.
- Speed: an extra indirect call, and the function usually can't be inlined.

---

## 8. Classes: constructors, copying, moving and the rule of 3, 5 and 0

A class groups data and the functions that work on it into your own type. An object is one variable of that type.

### 8.1 Public and private

```cpp
#include <string>

class Account {
public:                                       // usable from outside
    Account(std::string owner, int start) : owner_(owner), balance_(start) {}
    void deposit(int amount) { if (amount > 0) balance_ += amount; }
    int balance() const { return balance_; }
private:                                      // usable only inside the class
    std::string owner_;
    int balance_;
};

int main() {
    Account a("Asha", 100);
    a.deposit(50);          // fine
    // a.balance_ = -500;   // error: private
}
```
- `public` members are usable from outside; `private` ones only inside the class.
- Keeping data private means it changes only through functions that can check it.

### 8.2 Constructor

A constructor runs automatically when an object is created, to give it a valid starting state.
- It has the class's name and no return type.
- A constructor with no arguments is the default constructor.
- Once you write any constructor, the compiler no longer provides a default one.

### 8.3 Initialiser list

The part after `:` in a constructor.

|              | Initialiser list                     | Inside the body                            |
|--------------|--------------------------------------|--------------------------------------------|
| What happens | The member is created with the value | The member is created first, then assigned |
| Extra work   | None                                 | Possibly                                   |

It must be used for `const` members, references, and members or base classes with no default constructor.
```cpp
class Config {
public:
    Config(int id, int& counter) : id_(id), counter_(counter) {}
private:
    const int id_;        // const: can't be assigned later
    int& counter_;        // reference: must be bound at creation
};
```

### 8.4 Initialisation order

Members are initialised in the order they are declared, not the order in the list.
```cpp
#include <cstddef>

class Buffer {
public:
    Buffer(std::size_t n) : size_(n), data_(new int[size_]) {}   // looks right
    ~Buffer() { delete[] data_; }
private:
    int* data_;            // declared first, so initialised first
    std::size_t size_;     // still garbage at that moment
};
```
Here `data_` is created using a `size_` that has no value yet. Fix: declare `size_` above `data_`. The compiler warns about this with `-Wall`.

### 8.5 Construction and destruction order

```cpp
#include <iostream>

struct Vehicle { Vehicle() { std::cout << "Vehicle "; } ~Vehicle() { std::cout << "~Vehicle "; } };
struct Engine  { Engine()  { std::cout << "Engine ";  } ~Engine()  { std::cout << "~Engine ";  } };

struct Car : Vehicle {
    Engine engine;
    Car()  { std::cout << "Car "; }
    ~Car() { std::cout << "~Car "; }
};

int main() { Car c; }
```
Output:
```
Vehicle Engine Car ~Car ~Engine ~Vehicle
```
Building runs the base, then the members, then the constructor body. Destruction is the reverse.

### 8.6 Copy constructor and copy assignment

Both copy one object into another of the same class. The copy constructor builds a new object from an existing one. Copy assignment overwrites an object that already exists.

General syntax:
```cpp
class ClassName {
public:
    ClassName(const ClassName& other);                // copy constructor

    ClassName& operator=(const ClassName& other) {    // copy assignment operator
        if (this != &other) {
            // copy other's data into this object
        }
        return *this;
    }
};
```

| Part                       | Meaning                                             |
|----------------------------|-----------------------------------------------------|
| `ClassName&` (return type) | Returns the left-hand object, so `a = b = c` works  |
| `operator=`                | The function that runs for `a = b`                  |
| `const ClassName& other`   | The source, passed without copying and not modified |
| `this != &other`           | Skips self-assignment, `a = a`                      |
| `return *this;`            | Gives back the left-hand object                     |

`a = b` means `a.operator=(b)`, so `this` points to `a` and `other` is `b`. The function has no `const` after the parameter list, because it changes the left-hand object.

### 8.7 Example: a class that owns memory

You need to write both yourself when a class manages something, such as memory from `new`.
```cpp
#include <algorithm>
#include <cstddef>

class Buffer {
public:
    Buffer(std::size_t n) : size_(n), data_(new int[n]()) {}
    // copy constructor
    Buffer(const Buffer& other) : size_(other.size_), data_(new int[other.size_]) {
        std::copy(other.data_, other.data_ + size_, data_);
    }
    // copy assignment
    Buffer& operator=(const Buffer& other) {
        if (this != &other) {
            int* fresh = new int[other.size_];        // 1. allocate first
            std::copy(other.data_, other.data_ + other.size_, fresh);
            delete[] data_;                           // 2. release the old memory
            data_ = fresh;
            size_ = other.size_;
        }
        return *this;
    }
    ~Buffer() { delete[] data_; }
private:
    std::size_t size_;      // declared first, as data_ is sized from the same value
    int* data_;
};

int main() {
    Buffer a(3);
    Buffer b(a);            // copy constructor
    Buffer c = a;           // copy constructor: c is being created, despite the =
    Buffer d(5);
    d = a;                  // copy assignment: d already exists
}
```
- Passing a `Buffer` to a function by value also calls the copy constructor.
- Why a reference? Passing by value would need a copy in order to make the copy, so the compiler rejects it in the constructor.
- Why `const`? The source isn't changed, and temporary objects can be copied too.
- Why allocate before `delete[]`? If `new` throws, the object keeps its old, valid data.

### 8.8 Shallow and deep copy

If you don't write them, the compiler copies member by member. For a raw pointer, only the address is copied.

|                | Shallow copy                          | Deep copy               |
|----------------|---------------------------------------|-------------------------|
| What is copied | The pointer                           | The data it points to   |
| Memory         | Both objects share one block          | Each object has its own |
| Risk           | Double delete when both are destroyed | None from sharing       |

- Rule of three: if you write a destructor, copy constructor or copy assignment operator, you usually need all three.
- To forbid copying, declare both with `= delete`.
- With a `std::vector<int>` member instead of a raw pointer, you don't need to write any of them.

### 8.9 Move constructor

A move constructor builds a new object by taking over the resources of a source that is about to be discarded, instead of copying them. It leaves the source empty.

Syntax of the copy and move functions:
```cpp
class ClassName {
public:
    ClassName(const ClassName& other);                   // copy constructor
    ClassName& operator=(const ClassName& other);        // copy assignment
    ClassName(ClassName&& other) noexcept;               // move constructor
    ClassName& operator=(ClassName&& other) noexcept;    // move assignment
};
```

|                   | Copy constructor                          | Move constructor                                 |
|-------------------|-------------------------------------------|--------------------------------------------------|
| Parameter         | `const ClassName&`                        | `ClassName&&` (rvalue reference)                 |
| Used for          | An lvalue: has a name and is still needed | An rvalue: temporary, or marked with `std::move` |
| What it does      | Duplicates the data                       | Takes the pointer and empties the source         |
| Source afterwards | Unchanged                                 | Safe to destroy or assign to                     |
| Cost for a buffer | Grows with the data size                  | A few assignments, whatever the size             |

### 8.10 Rule of three

Must read: [Rule of three in C++ (GeeksforGeeks)](https://www.geeksforgeeks.org/cpp/rule-of-three-in-cpp/)

If a class needs you to write its destructor, copy constructor or copy assignment operator, it usually needs all three.

Why: you write one of them because the class manages something itself, such as memory from `new`. The compiler's versions of the others copy only the pointer, so they don't know about that ownership.
```cpp
struct Buffer {
    int* data;
    Buffer()  : data(new int[3]{}) {}
    ~Buffer() { delete[] data; }       // only the destructor is written
};

int main() {
    Buffer a;
    Buffer b = a;                      // default copy: both point to one array
}                                      // the array is deleted twice
```

| What you leave out | What goes wrong                                     |
|--------------------|-----------------------------------------------------|
| Destructor         | The memory leaks                                    |
| Copy constructor   | Two objects share one block, which is deleted twice |
| Copy assignment    | The same sharing, and the target's old memory leaks |

What it solves: each object owns its own copy and releases it exactly once, so there are no leaks, double deletes or surprise changes through a shared pointer. Section 8.7 shows all three written out. Alternatively, forbid copying with `= delete`, or use a `std::vector` so that none of the three is needed.

### 8.11 Rule of five

The rule of five extends the rule of three with the move operations added in C++11. If a class defines any of the destructor, copy constructor, copy assignment, move constructor or move assignment, decide all five: write each one, or mark it `= default` or `= delete`.

A move transfers ownership of a resource instead of copying it. `&&` marks a source that may be taken from, such as a temporary or `std::move(a)`.

Why: declaring a destructor or a copy function stops the compiler from creating the move functions, so a move silently becomes a copy. Declaring a move function deletes the default copy functions.

| What it solves                | How                                |
|-------------------------------|------------------------------------|
| Slow, needless copies         | A move only hands over the pointer |
| Double delete after a move    | The source is set to `nullptr`     |
| Surprises from compiler rules | All five are stated explicitly     |

```cpp
#include <algorithm>
#include <cstddef>
#include <utility>

class Buffer {
public:
    explicit Buffer(std::size_t n) : size_(n), data_(new int[n]()) {}

    ~Buffer() { delete[] data_; }                                   // 1. destructor

    Buffer(const Buffer& o) : size_(o.size_), data_(new int[o.size_]) {   // 2. copy constructor
        std::copy(o.data_, o.data_ + size_, data_);
    }
    Buffer& operator=(const Buffer& o) {                            // 3. copy assignment
        if (this != &o) {
            int* fresh = new int[o.size_];
            std::copy(o.data_, o.data_ + o.size_, fresh);
            delete[] data_;
            data_ = fresh;
            size_ = o.size_;
        }
        return *this;
    }
    Buffer(Buffer&& o) noexcept : size_(o.size_), data_(o.data_) {  // 4. move constructor
        o.size_ = 0;
        o.data_ = nullptr;                                          // source gives up the array
    }
    Buffer& operator=(Buffer&& o) noexcept {                        // 5. move assignment
        if (this != &o) {
            delete[] data_;
            data_ = o.data_;
            size_ = o.size_;
            o.data_ = nullptr;
            o.size_ = 0;
        }
        return *this;
    }
private:
    std::size_t size_;
    int* data_;
};

int main() {
    Buffer a(1000);
    Buffer b = a;               // copy constructor
    Buffer c = std::move(a);    // move constructor: a is now empty
    b = c;                      // copy assignment
    b = std::move(c);           // move assignment
}
```
- `noexcept` promises the move won't throw. When a `vector` grows, it moves elements only with this promise, and otherwise copies them if it can.
- A moved-from object must still be safe to destroy or assign to.

### 8.12 Rule of zero

Must read: [The rule of 0, 3 and 5 (Medium)](https://medium.com/@Farhan11637/the-rule-of-0-3-5-2e608a717811)

Design a class so that you write none of the destructor, copy or move functions. Give it members that manage their own resources, such as `std::string`, `std::vector` or smart pointers.
```cpp
#include <cstddef>
#include <string>
#include <utility>
#include <vector>

class Student {
public:
    Student(std::string name, std::size_t count) : name_(std::move(name)), marks_(count) {}
private:
    std::string name_;
    std::vector<int> marks_;
};                                  // no destructor, copy or move functions written

int main() {
    Student a("Asha", 3);
    Student b = a;                  // b gets its own copy of the name and marks
    Student c = std::move(a);       // moving works too
}                                   // everything is released automatically
```
Why it avoids mistakes:
- There is no `new` or `delete` to get wrong, so no leak or double delete from the class.
- Copying and moving are correct automatically.
- A member added later is copied too. A hand-written copy function can easily miss it.
- There is less code to write, test and review.

| Rule  | What it states                                                                    | Mistake it avoids                               |
|-------|-----------------------------------------------------------------------------------|-------------------------------------------------|
| Zero  | Write none of them; use members that manage themselves                            | Errors in hand-written cleanup and copying      |
| Three | If you write the destructor, copy constructor or copy assignment, write all three | Shallow copies, double deletes and leaks        |
| Five  | Also write the move constructor and move assignment                               | Slow copies happening where a move was expected |

Prefer the rule of zero. Use three or five only when the class itself owns a raw resource.

### 8.13 Which classes need these rules

Ask one question: must this class release something when it is destroyed? If yes, it owns a resource, and the rules apply. A pointer member alone doesn't decide it.
```cpp
struct Document {};

class Owner {                       // allocates and releases: apply the rules
public:
    Owner() : data_(new int[100]) {}
    ~Owner() { delete[] data_; }
    Owner(const Owner&) = delete;
    Owner& operator=(const Owner&) = delete;
private:
    int* data_;
};

class Viewer {                      // only looks at it: write nothing
public:
    explicit Viewer(const Document* d) : doc_(d) {}
private:
    const Document* doc_;
};
```
In this example `Owner` forbids copying. Its move functions aren't created either; write them if it must be movable.

Signs that a class needs the rules:
- The destructor releases something: `delete`, `free`, `fclose`, `close` or `unlock`.
- Any function allocates with `new` or `malloc`, and the class is responsible for releasing it.
- It stores a handle to something it must close, such as a file descriptor or socket held as an `int`.
- It already declares one of the five functions. Check the other four.

Containers such as `vector`, `string`, `map` and `set` release their own memory and copy their contents correctly, so use the rule of 0. The exception is a container of raw pointers that your class owns.

Signs that the rule of zero is enough:
- Members are plain values, `std::string`, `std::vector`, other standard containers or smart pointers.
- A pointer or reference only refers to an object owned elsewhere, which must live longer than this one.
- There is no destructor, or it has nothing to release.

| Your class                                          | Apply                                                                      |
|-----------------------------------------------------|----------------------------------------------------------------------------|
| Only values or standard library members             | Rule of zero                                                               |
| A pointer it only looks at                          | Rule of zero                                                               |
| Raw memory it must delete                           | Rule of five, or replace it with a `vector`                                |
| A file, socket or lock it must close                | Rule of five, usually with copying deleted                                 |
| A base class with only `virtual ~Base() = default;` | Declaring it stops move functions being created, so declare them if needed |

Warning signs of a bug:
- A destructor with `delete`, but no copy functions.
- A copy constructor without copy assignment, or the reverse.
- A move that doesn't set the source's pointer or handle to an empty value.

### 8.14 Assignment and `const`

A `const` object can be copied from, but can't be assigned to.
```cpp
const Buffer a(3);
Buffer b(5);
b = a;          // fine: only reads a
a = b;          // error: a is const
```
A class with a `const` member gets no default copy assignment operator, because that member can't change after construction. You can write one that copies the other members:
```cpp
class Device {
public:
    Device(int id, int port) : id_(id), port_(port) {}
    Device& operator=(const Device& other) {
        port_ = other.port_;        // id_ = other.id_; would be an error
        return *this;
    }
private:
    const int id_;
    int port_;
};
```
After `a = b`, `a` keeps its own `id_`, which can surprise the caller. Often it's better not to allow assignment.

---

## 9. Class and OOP keywords

### 9.1 `class`

A type you define that groups data with the functions that work on it. Its members are private by default.

Syntax: `class Account { };`

### 9.2 `struct`

The same as a class in C++, except that its members and inheritance are public by default.

Syntax: `struct Point { int x; int y; };`

### 9.3 `this`

Inside a member function, `this` is the address of the object the function was called on. All objects of a class share the same function code, so `this` is how the function knows whose data to use. `return *this;` hands that object back, which allows chaining such as `a = b = c`.

Syntax: `return *this;`

### 9.4 `static` member

A static member belongs to the class itself, not to any one object. Normally every object gets its own copy of each member, but some information, such as how many objects exist, must be shared. A static member exists once, and all objects see the same one. A static member function can be called without an object, so it has no `this`.

Syntax: `inline static int count = 0;`

### 9.5 `friend`

`friend` gives a named outside function or class permission to use the private members. Some functions, such as `operator<<`, can't be members but still need to read private data. Friendship lets them in without opening the data to everyone.

Syntax: `friend void print(const Account& a);`

### 9.6 `= default`

`= default` asks the compiler to write its usual version of a special function. Writing one function can stop the compiler creating another; for example, writing any constructor removes the free default one. `= default` brings it back.

Syntax: `Point() = default;`

### 9.7 `= delete`

`= delete` forbids a function. Some objects, such as one holding an open file, must not be copied, because two copies would close the same file twice. Deleting the copy functions turns that mistake into a compile error instead of a failure while running.

Syntax: `File(const File&) = delete;`

### 9.8 `explicit`

`explicit` stops C++ from silently converting a value into your type. A one-argument constructor can otherwise be used automatically, so passing `10` where a `Buffer` is expected would quietly create one. With `explicit`, you must write `Buffer(10)`.

Syntax: `explicit File(const char* path);`

### 9.9 `const` member function

`const` after a member function is a promise that it won't change the object. Objects are often passed by `const` reference, and only `const` functions can be called through one. If a getter isn't marked `const`, such code won't compile.

Syntax: `int balance() const;`

### 9.10 `mutable`

`mutable` marks a member that may change even inside a `const` function. Some data is only bookkeeping, such as a read counter or a cache, and updating it doesn't change what the object represents.

Syntax: `mutable int reads_ = 0;`

### 9.11 `virtual`

`virtual` lets the replacement in a derived class run even when called through a base pointer or reference. Without it, the pointer's type decides which function runs. With it, the object's real type decides, while the program is running.

Syntax: `virtual void draw() const;`

### 9.12 `= 0` (pure virtual)

`= 0` means the base class states what must be done and leaves the work to derived classes. It suits cases where the base has no sensible answer, such as the area of a general shape. The class becomes abstract: you can't create an object of it, or of a derived class that doesn't provide the function.

Syntax: `virtual double area() const = 0;`

### 9.13 `override`

`override` says a function is meant to replace a base virtual function, and asks the compiler to check. A small difference, such as a missing `const`, would otherwise silently create a new function, and the base version would keep running. With `override`, it's a compile error.

Syntax: `double area() const override;`

### 9.14 `final`

`final` stops further changes. On a virtual function, no class further down can replace it, which protects behaviour that must stay as it is. On a class, nothing can inherit from it.

Syntax: `void draw() const final;` or `struct Leaf final { };`

### 9.15 `virtual` inheritance

When two classes inherit the same base, and a fourth class inherits both, the fourth gets two copies of that base, so using its members is ambiguous. Declaring the middle classes with `virtual` leaves one shared copy.

Syntax: `struct Printer : virtual Device { };`

### 9.16 `noexcept`

`noexcept` is a promise that a function won't throw an exception. It matters for a move constructor because of `vector`. When a vector runs out of room, it transfers its elements to a bigger block. If a move failed halfway, some elements would be in the old block and some in the new one. So the vector moves them only if the move is promised not to throw; otherwise it copies them, if they can be copied. If a `noexcept` function does throw, the program ends.

Syntax: `int port() const noexcept;` (after `const`, before `override`)

| Where                                                           | Use `noexcept`?                                    |
|-----------------------------------------------------------------|----------------------------------------------------|
| Move constructor, move assignment, `swap`                       | Yes, when they only hand over pointers and numbers |
| Simple getter                                                   | Yes                                                |
| Destructor                                                      | Already `noexcept` by default                      |
| Function that allocates, such as a copy constructor using `new` | No, it can throw `std::bad_alloc`                  |
| Function that reports failure by throwing                       | No                                                 |

You don't have to throw anything. A `noexcept` function reports failure with a return value, such as `bool` or `std::optional`.

---

## 10. Initialisation of variables

Initialisation means giving a variable its first value at the moment it is created. Reading an uninitialised variable is a common bug.

### 10.1 Default initialisation

You give no value.
```cpp
int x;                 // local: an unknown (garbage) value
std::string s;         // class type: its constructor runs, so it is empty
int* p = new int;      // the int is garbage
```

| Variable         | `int x;` gives                                      |
|------------------|-----------------------------------------------------|
| Local            | An unknown value; reading it is undefined behaviour |
| Global or static | 0                                                   |

### 10.2 Value initialisation

Empty braces mean "start at zero or empty".
```cpp
int z{};               // 0
int arr[5]{};          // all five are 0
Point p{};             // struct Point { int x; int y; };  both are 0
int* q = new int{};    // 0, and new int() does the same
```
If you write your own constructor that leaves a member unset, `{}` runs it and the member stays garbage.

Empty round brackets are a trap:
```cpp
int fn();              // declares a function, not a variable
int n{};               // a variable equal to 0
```

### 10.3 Ways to give a value

```cpp
int a = 5;             // copy initialisation
int b(5);              // direct initialisation
int c{5};              // brace initialisation
```

### 10.4 Narrowing

Narrowing is a conversion that can lose information. Braces refuse it.
```cpp
int a = 3.9;           // compiles, a is 3: the .9 is lost silently
int b{3.9};            // error
char c{65};            // fine: the constant fits
char d{300};           // error: doesn't fit
int n = 5;
char e{n};             // error: n is a variable, so it might not fit
double f{n};           // also counted as narrowing
```
If you mean it, say so: `char e{static_cast<char>(n)};`. Some compilers only warn in certain cases.

### 10.5 Braces with containers

```cpp
std::vector<int> v1(3, 7);    // {7, 7, 7}: three sevens
std::vector<int> v2{3, 7};    // {3, 7}: two elements
```
When a type accepts a list, braces mean "these are the contents".

### 10.6 Default member values

```cpp
class Counter {
public:
    Counter() = default;                       // count_ 0, limit_ 100
    explicit Counter(int l) : limit_(l) {}      // the list overrides the default
private:
    int count_{0};
    int limit_{100};
};
```
- Initialise every variable.
- Prefer `{}` to catch narrowing.
- Use `()` when you mean the size of a `vector`.

---

## 11. The four OOP ideas, one sentence each

OOP builds a program from objects that hold data and the functions that work on it.

### 11.1 Encapsulation

Keeps data together with the code that protects it.

### 11.2 Abstraction

Shows what an object does and hides how it does it.

### 11.3 Inheritance

Lets a class build on another class.

### 11.4 Polymorphism

Lets one interface have many behaviours, chosen at compile time or run time.

---

## 12. My questions, short answers

**Q1:** What are `run`, `bt` and `ulimit -s`?

**A:** `run` starts the program inside gdb and `bt` lists the active function calls. `ulimit -s` is a terminal command showing the stack size limit in KB.

**Q2:** Does `bt` mean backtrack, and does it need input?

**A:** It means backtrace. It needs no input; an optional number limits how many calls are shown.

**Q3:** When do I use `->` and when `.`, given pointers and references?

**A:** Use `->` when the left side is a pointer, and `.` when it is an object or a reference to one. A reference to a pointer still uses `->`.

**Q4:** Why do we need a virtual destructor, and what is its role?

**A:** It makes sure the whole object is cleaned up when it is deleted through a base pointer: the derived destructor runs, then the base one.

**Q5:** Does a vTable get created for pure virtual functions and abstract classes?

**A:** In typical compilers, yes. The entry for a pure virtual function points to an error handler.

**Q6:** Does `final` stop the inheritance flow?

**A:** On a class, yes: nothing can inherit from it. On a virtual function, it only stops that function from being replaced; the class can still be inherited.

**Q7:** What is the syntax of a copy constructor and an assignment operator overload for a class?

**A:** `ClassName(const ClassName& other);` for the copy constructor, and `ClassName& operator=(const ClassName& other);` for copy assignment.

**Q8:** What is the general syntax of an assignment operator with a `const` parameter?

**A:** `ClassName& operator=(const ClassName& other)`: skip self-assignment, copy the data, then `return *this;`. A `const` object itself can't be assigned to.

**Q9:** Why are some constructors marked `explicit` and some copy constructors deleted?

**A:** `explicit` stops silent conversions. Deleting the copy functions stops objects that own a unique resource, such as a file, from being duplicated.

**Q10:** Why do we need the rule of three, and what does it solve?

**A:** A class that manages a resource gets a shallow copy by default. Writing all three gives each object its own copy and releases it once.

**Q11:** What is the `noexcept` keyword for?

**A:** It promises that no exception leaves the function. If one does, the program is terminated.

**Q12:** Where should I add `noexcept`, and do I have to throw an error if something goes wrong?

**A:** Add it after the parameter list and `const`, on functions that can't let an exception out, such as move operations and simple getters. Nothing has to be thrown: report failure with a return value.

**Q13:** What is a move constructor?

**A:** A constructor taking `ClassName&&` that takes over the source's resources instead of copying them, and leaves the source empty.

**Q14:** Without `noexcept`, is it still a move constructor?

**A:** Yes, the `&&` parameter makes it one. The difference is that a growing `vector` copies the elements instead, if they can be copied.

**Q15:** Do the rules apply to every class with a pointer or heap memory, and which classes need them?

**A:** Only to classes that own the resource, meaning they must release it. A class that only refers to an object owned elsewhere follows the rule of zero.

**Q16:** Can a struct's member functions be made `private` or `protected`?

**A:** Yes, with the same keywords as in a class. Only the default differs: a struct's members are public.

**Q17:** Should I use classes everywhere instead of structs?

**A:** No. Structs suit plain data, and classes suit types with rules to protect.

**Q18:** What integer values do enum names get by default?

**A:** The first is 0 and each next one is one more than the one before. Setting a value restarts the counting from it.

**Q19:** Can enum values be something other than numbers?

**A:** No, only whole numbers, which includes characters and build-time constant expressions. For text, write a function that translates the value.

---

## 13. Related notes

- [`Notes_memory.md`](Notes_memory.md): the memory model and smart pointers
- [`MultiThreading.md`](MultiThreading.md): threads
