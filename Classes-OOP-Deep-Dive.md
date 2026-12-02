## Table of contents

- [[#1. Enum, struct and class|1. Enum, struct and class]]
- [[#2. Virtual functions, vTable and vPtr|2. Virtual functions, vTable and vPtr]]
- [[#3. Classes|3. Classes]]
    - [[#3.9 Move constructor|3.9 Move constructor]]
    - [[#3.10 Rule of three|3.10 Rule of three]]
    - [[#3.11 Rule of five|3.11 Rule of five]]
    - [[#3.12 Rule of zero|3.12 Rule of zero]]
    - [[#3.13 Which classes need these rules|3.13 Which classes need these rules]]
- [[#4. Class and OOP keywords|4. Class and OOP keywords]]
- [[#5. Initialisation of variables|5. Initialisation of variables]]
- [[#6. OOP in four sentences|6. OOP in four sentences]]
- [[#7. RAII|7. RAII]]
- [[#8. shared_ptr and the control block|8. shared_ptr and the control block]]
- [[#9. weak_ptr and cycles|9. weak_ptr and cycles]]
- [[#10. enable_shared_from_this|10. enable_shared_from_this]]
- [[#11. Interview lines|11. Interview lines]]
- [[#12. My questions, short answers|12. My questions, short answers]]
- [[#Reference|Reference]]
---
---
## 1. Enum, struct and class

C++ lets you define your own types. An enum is a type for a fixed set of choices. A struct and a class group related data with the functions that work on it.
### 1.1 Enum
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

| | `enum` | `enum class` |
|---|---|---|
| Write a value as | `Red` | `State::Idle` |
| Converts to `int` | Silently | Only with a cast |
| Name clashes | Possible | No |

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
### 1.2 Struct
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
### 1.3 Class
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
Section 3 covers classes in detail.
### 1.4 Struct vs class
In C++ the two can do the same things. Only the defaults differ.

| | `struct` | `class` |
|---|---|---|
| Default for members | Public | Private |
| Default for inheritance | Public | Private |
| Functions, constructors, virtual functions | Yes | Yes |
| Can use `public`, `protected`, `private` | Yes | Yes |

| Use | When | Example |
|---|---|---|
| `struct` | Plain data, where any value of each member is acceptable | A point, a linked list node, a settings record |
| `class` | There are rules to protect, so the data should be private | An account, a buffer that owns memory |

Both are common in C++ code. The choice tells the reader what to expect.

---
---
## 2. Virtual functions, vTable and vPtr

### 2.1 Inheritance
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
### 2.2 Virtual function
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
### 2.3 Polymorphism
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
### 2.4 Pure virtual function and abstract class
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
### 2.5 override and final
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

| Syntax | Meaning |
|---|---|
| `void greet() const final;` | No class further down can replace `greet` |
| `struct Leaf final : Base {};` | No class can inherit from `Leaf` |
### 2.6 Construction and destruction order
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
### 2.7 Virtual destructor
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

| `~Base` is | `delete p` runs | Result |
|---|---|---|
| Not virtual | Typically only `~Base` | `marks` leaks; officially undefined behaviour |
| `virtual` | `~Derived`, then `~Base` | Everything is released |

Why: for a non-virtual destructor, the pointer's type (`Base*`) decides which one is called. `virtual` lets the object's real type decide.

Rule: a base class whose derived objects are deleted through a base pointer needs a virtual destructor.
### 2.8 vTable (virtual table)
Must read for better understanding: [vTable and vPtr in C++ (GeeksforGeeks)](https://www.geeksforgeeks.org/cpp/vtable-and-vptr-in-cpp/)

The vTable and vPtr are how compilers typically implement virtual functions; the C++ standard doesn't require them.

A table of function pointers that the compiler creates for each class that has or inherits a virtual function. It has one entry for each virtual function, pointing to the most derived version for that class. There is one table per class, shared by all its objects.

An abstract class typically still has a vTable. The entry for a pure virtual function points to an error handler.
### 2.9 vPtr (virtual pointer)
A hidden pointer that the compiler adds to each object of such a class. It points to the vTable of the object's class. A class with no virtual functions, of its own or inherited, gets no vPtr.

During construction and destruction, the vPtr points to the vTable of the class being built or destroyed, so virtual calls there don't reach the derived version.
### 2.10 Example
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
### 2.11 Cost
- Memory: one vPtr per object (8 bytes on 64-bit), so `sizeof(Animal)` is 8 although it has no data. One vTable per class.
- Speed: an extra indirect call, and the function usually can't be inlined.
---
---
## 3. Classes

A class groups data and the functions that work on it into your own type. An object is one variable of that type.
### 3.1 Public and private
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
### 3.2 Constructor
A constructor runs automatically when an object is created, to give it a valid starting state.

- It has the class's name and no return type.
- A constructor with no arguments is the default constructor.
- Once you write any constructor, the compiler no longer provides a default one.
### 3.3 Initialiser list
The part after `:` in a constructor.

| | Initialiser list | Inside the body |
|---|---|---|
| What happens | The member is created with the value | The member is created first, then assigned |
| Extra work | None | Possibly |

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
### 3.4 Initialisation order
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
### 3.5 Construction and destruction order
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

### 3.6 Copy constructor and copy assignment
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

| Part | Meaning |
|---|---|
| `ClassName&` (return type) | Returns the left-hand object, so `a = b = c` works |
| `operator=` | The function that runs for `a = b` |
| `const ClassName& other` | The source, passed without copying and not modified |
| `this != &other` | Skips self-assignment, `a = a` |
| `return *this;` | Gives back the left-hand object |

`a = b` means `a.operator=(b)`, so `this` points to `a` and `other` is `b`. The function has no `const` after the parameter list, because it changes the left-hand object.
### 3.7 Example: a class that owns memory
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
### 3.8 Shallow and deep copy
If you don't write them, the compiler copies member by member. For a raw pointer, only the address is copied.

| | Shallow copy | Deep copy |
|---|---|---|
| What is copied | The pointer | The data it points to |
| Memory | Both objects share one block | Each object has its own |
| Risk | Double delete when both are destroyed | None from sharing |

- Rule of three: if you write a destructor, copy constructor or copy assignment operator, you usually need all three.
- To forbid copying, declare both with `= delete`.
- With a `std::vector<int>` member instead of a raw pointer, you don't need to write any of them.
### 3.9 Move constructor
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

| | Copy constructor | Move constructor |
|---|---|---|
| Parameter | `const ClassName&` | `ClassName&&` (rvalue reference) |
| Used for | An lvalue: has a name and is still needed | An rvalue: temporary, or marked with `std::move` |
| What it does | Duplicates the data | Takes the pointer and empties the source |
| Source afterwards | Unchanged | Safe to destroy or assign to |
| Cost for a buffer | Grows with the data size | A few assignments, whatever the size |

### 3.10 Rule of three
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

| What you leave out | What goes wrong |
|---|---|
| Destructor | The memory leaks |
| Copy constructor | Two objects share one block, which is deleted twice |
| Copy assignment | The same sharing, and the target's old memory leaks |

What it solves: each object owns its own copy and releases it exactly once, so there are no leaks, double deletes or surprise changes through a shared pointer. Section 3.7 shows all three written out. Alternatively, forbid copying with `= delete`, or use a `std::vector` so that none of the three is needed.
### 3.11 Rule of five
The rule of five extends the rule of three with the move operations added in C++11. If a class defines any of the destructor, copy constructor, copy assignment, move constructor or move assignment, decide all five: write each one, or mark it `= default` or `= delete`.

A move transfers ownership of a resource instead of copying it. `&&` marks a source that may be taken from, such as a temporary or `std::move(a)`.

Why: declaring a destructor or a copy function stops the compiler from creating the move functions, so a move silently becomes a copy. Declaring a move function deletes the default copy functions.

| What it solves | How |
|---|---|
| Slow, needless copies | A move only hands over the pointer |
| Double delete after a move | The source is set to `nullptr` |
| Surprises from compiler rules | All five are stated explicitly |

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
### 3.12 Rule of zero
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

| Rule | What it states | Mistake it avoids |
|---|---|---|
| Zero | Write none of them; use members that manage themselves | Errors in hand-written cleanup and copying |
| Three | If you write the destructor, copy constructor or copy assignment, write all three | Shallow copies, double deletes and leaks |
| Five | Also write the move constructor and move assignment | Slow copies happening where a move was expected |

Prefer the rule of zero. Use three or five only when the class itself owns a raw resource.
### 3.13 Which classes need these rules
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

| Your class | Apply |
|---|---|
| Only values or standard library members | Rule of zero |
| A pointer it only looks at | Rule of zero |
| Raw memory it must delete | Rule of five, or replace it with a `vector` |
| A file, socket or lock it must close | Rule of five, usually with copying deleted |
| A base class with only `virtual ~Base() = default;` | Declaring it stops move functions being created, so declare them if needed |

Warning signs of a bug:

- A destructor with `delete`, but no copy functions.
- A copy constructor without copy assignment, or the reverse.
- A move that doesn't set the source's pointer or handle to an empty value.
### 3.14 Assignment and const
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
---
## 4. Class and OOP keywords

##### 4.1 <ins>class</ins>
A type you define that groups data with the functions that work on it. Its members are private by default.  
Syntax: `class Account { };`
##### 4.2 <ins>struct</ins>
The same as a class in C++, except that its members and inheritance are public by default.  
Syntax: `struct Point { int x; int y; };`
##### 4.3 <ins>this</ins>
Inside a member function, `this` is the address of the object the function was called on. All objects of a class share the same function code, so `this` is how the function knows whose data to use. `return *this;` hands that object back, which allows chaining such as `a = b = c`.  
Syntax: `return *this;`
##### 4.4 <ins>static member</ins>
A static member belongs to the class itself, not to any one object. Normally every object gets its own copy of each member, but some information, such as how many objects exist, must be shared. A static member exists once, and all objects see the same one. A static member function can be called without an object, so it has no `this`.  
Syntax: `inline static int count = 0;`
##### 4.5 <ins>friend</ins>
`friend` gives a named outside function or class permission to use the private members. Some functions, such as `operator<<`, can't be members but still need to read private data. Friendship lets them in without opening the data to everyone.  
Syntax: `friend void print(const Account& a);`
##### 4.6 <ins>= default</ins>
`= default` asks the compiler to write its usual version of a special function. Writing one function can stop the compiler creating another; for example, writing any constructor removes the free default one. `= default` brings it back.  
Syntax: `Point() = default;`
##### 4.7 <ins>= delete</ins>
`= delete` forbids a function. Some objects, such as one holding an open file, must not be copied, because two copies would close the same file twice. Deleting the copy functions turns that mistake into a compile error instead of a failure while running.  
Syntax: `File(const File&) = delete;`
##### 4.8 <ins>explicit</ins>
`explicit` stops C++ from silently converting a value into your type. A one-argument constructor can otherwise be used automatically, so passing `10` where a `Buffer` is expected would quietly create one. With `explicit`, you must write `Buffer(10)`.  
Syntax: `explicit File(const char* path);`
##### 4.9 <ins>const member function</ins>
`const` after a member function is a promise that it won't change the object. Objects are often passed by `const` reference, and only `const` functions can be called through one. If a getter isn't marked `const`, such code won't compile.  
Syntax: `int balance() const;`
##### 4.10 <ins>mutable</ins>
`mutable` marks a member that may change even inside a `const` function. Some data is only bookkeeping, such as a read counter or a cache, and updating it doesn't change what the object represents.  
Syntax: `mutable int reads_ = 0;`
##### 4.11 <ins>virtual</ins>
`virtual` lets the replacement in a derived class run even when called through a base pointer or reference. Without it, the pointer's type decides which function runs. With it, the object's real type decides, while the program is running.  
Syntax: `virtual void draw() const;`
##### 4.12 <ins>= 0 (pure virtual)</ins>
`= 0` means the base class states what must be done and leaves the work to derived classes. It suits cases where the base has no sensible answer, such as the area of a general shape. The class becomes abstract: you can't create an object of it, or of a derived class that doesn't provide the function.  
Syntax: `virtual double area() const = 0;`
##### 4.13 <ins>override</ins>
`override` says a function is meant to replace a base virtual function, and asks the compiler to check. A small difference, such as a missing `const`, would otherwise silently create a new function, and the base version would keep running. With `override`, it's a compile error.  
Syntax: `double area() const override;`
##### 4.14 <ins>final</ins>
`final` stops further changes. On a virtual function, no class further down can replace it, which protects behaviour that must stay as it is. On a class, nothing can inherit from it.  
Syntax: `void draw() const final;` or `struct Leaf final { };`
##### 4.15 <ins>virtual inheritance</ins>
When two classes inherit the same base, and a fourth class inherits both, the fourth gets two copies of that base, so using its members is ambiguous. Declaring the middle classes with `virtual` leaves one shared copy.  
Syntax: `struct Printer : virtual Device { };`
##### 4.16 <ins>noexcept</ins>
`noexcept` is a promise that a function won't throw an exception. It matters for a move constructor because of `vector`. When a vector runs out of room, it transfers its elements to a bigger block. If a move failed halfway, some elements would be in the old block and some in the new one. So the vector moves them only if the move is promised not to throw; otherwise it copies them, if they can be copied. If a `noexcept` function does throw, the program ends.  
Syntax: `int port() const noexcept;` (after `const`, before `override`)

| Where | Use `noexcept`? |
|---|---|
| Move constructor, move assignment, `swap` | Yes, when they only hand over pointers and numbers |
| Simple getter | Yes |
| Destructor | Already `noexcept` by default |
| Function that allocates, such as a copy constructor using `new` | No, it can throw `std::bad_alloc` |
| Function that reports failure by throwing | No |

You don't have to throw anything. A `noexcept` function reports failure with a return value, such as `bool` or `std::optional`.

---
---
## 5. Initialisation of variables

Initialisation means giving a variable its first value at the moment it is created. Reading an uninitialised variable is a common bug.
### 5.1 Default initialisation
You give no value.
```cpp
int x;                 // local: an unknown (garbage) value
std::string s;         // class type: its constructor runs, so it is empty
int* p = new int;      // the int is garbage
```

| Variable | `int x;` gives |
|---|---|
| Local | An unknown value; reading it is undefined behaviour |
| Global or static | 0 |
### 5.2 Value initialisation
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
### 5.3 Ways to give a value
```cpp
int a = 5;             // copy initialisation
int b(5);              // direct initialisation
int c{5};              // brace initialisation
```
### 5.4 Narrowing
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
### 5.5 Braces with containers
```cpp
std::vector<int> v1(3, 7);    // {7, 7, 7}: three sevens
std::vector<int> v2{3, 7};    // {3, 7}: two elements
```
When a type accepts a list, braces mean "these are the contents".
### 5.6 Default member values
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
---
## 6. OOP in four sentences

OOP (object-oriented programming) builds a program from objects that hold data and the functions that work on it.
##### 6.1 <ins>Encapsulation</ins>
Keeps data together with the code that protects it.
##### 6.2 <ins>Abstraction</ins>
Shows what an object does and hides how it does it.
##### 6.3 <ins>Inheritance</ins>
Lets a class build on another class.
##### 6.4 <ins>Polymorphism</ins>
Lets one interface have many behaviours, chosen at compile time or run time.

---
---
## 7. RAII

RAII (Resource Acquisition Is Initialization) means an object takes a resource when it is created and gives it back when it is destroyed. A resource is anything that must be returned, such as memory, a file, a lock or a socket.
### 7.1 Why we need it
Releasing by hand must be remembered on every way out of a function. An early `return` or an exception can skip the `delete` and leak.
```cpp
class IntArray {
public:
    explicit IntArray(int n) : data_(new int[n]) {}   // takes the resource
    ~IntArray() { delete[] data_; }                   // gives it back
    IntArray(const IntArray&) = delete;               // no copies, so no double delete
    IntArray& operator=(const IntArray&) = delete;
private:
    int* data_;
};
```
### 7.2 How C++ guarantees it
When a local object goes out of scope, its destructor runs automatically. This happens at the closing brace, on `return`, `break` or `continue`, and when an exception passes through to a handler (stack unwinding).
```cpp
#include <iostream>
#include <stdexcept>

struct Tracer {
    const char* name;
    ~Tracer() { std::cout << name << " destroyed "; }
};

void work() {
    Tracer a{"a"};
    Tracer b{"b"};
    throw std::runtime_error("failed");       // leaves the function early
}

int main() {
    try {
        work();
    } catch (const std::exception&) {
        std::cout << "caught";
    }
}   // prints: b destroyed a destroyed caught
```
- Objects are destroyed in the reverse order of their creation.
- Destroying an object also destroys its members and base parts.
- If a constructor throws, the members already built are destroyed, but that object's own destructor doesn't run.

It is not guaranteed when:

- `std::exit` or `std::abort` is called, or the program crashes: local objects aren't destroyed.
- An exception is never caught: whether the destructors run depends on the compiler.
- The object was created with `new` and never deleted.
### 7.3 RAII in the standard library

| Type | What it releases |
|---|---|
| `std::vector`, `std::string` | Memory |
| `std::unique_ptr` | The object it owns |
| `std::shared_ptr` | The object, when the last owner is destroyed |
| `std::ifstream`, `std::ofstream` | A file |
| `std::lock_guard` | A lock |

Smart pointers are RAII: the constructor takes ownership and the destructor gives it up. `unique_ptr` deletes its object at once, while `shared_ptr` lowers the owner count and deletes the object when it reaches 0. A `weak_ptr` doesn't own the object, so it never deletes it. A raw pointer isn't RAII, as nothing happens to the object when the pointer goes away.

---
---
## 8. shared_ptr and the control block

A `shared_ptr` is a smart pointer that lets several parts of a program use the same object. Each `shared_ptr` that keeps the object alive is an owner, and the number of owners is the reference count. The control block is a small separate piece of memory on the heap that holds this count.
### 8.1 Why a count is needed
With `unique_ptr` there is one owner, which deletes the object when it goes away. Now suppose several parts of a program use one object and you don't know which will finish last. If the first to finish deletes it, the others point at destroyed memory. If nobody deletes it, it leaks.

The rule we want is: delete the object only when the last user has finished with it. To follow that rule, we have to know how many users there are.
### 8.2 Where the count is stored
Could each `shared_ptr` keep its own copy of the count? Suppose `a` is the only owner and stores 1. Copying it to make `b` should make both store 2. With a third copy, `c`, all three must become 3, but `c` has no way to find `a` and change its number. The copies would disagree.

So there must be exactly one count, in one place that every owner can reach: the control block. Each `shared_ptr` holds two addresses, one of the object and one of the control block.
```
a  [ object address | block address ]
          |                |
          ▼                ▼
     [ Student ]      [ control block: reference count = 1 ]
```
The `shared_ptr` doesn't store the number itself. `a.use_count()` goes to the block and reads it, so all owners give the same answer.
### 8.3 Watching it work
```cpp
#include <iostream>
#include <memory>

struct Student {
    int marks;
    Student(int m) : marks(m) { std::cout << "Student created\n"; }
    ~Student() { std::cout << "Student destroyed\n"; }
};

int main() {
    auto a = std::make_shared<Student>(90);   // line 1
    std::cout << a.use_count() << "\n";
    {
        auto b = a;                           // line 2
        std::cout << a.use_count() << "\n";
        b->marks = 95;
    }                                         // line 3
    std::cout << a.use_count() << "\n";
    std::cout << a->marks << "\n";
    a.reset();                                // line 4
    std::cout << "end\n";
}
```
Output:
```
Student created
1
2
1
95
Student destroyed
end
```
Line 1: `make_shared` creates the `Student` and its control block. `a` is the only owner, so the count is 1.

Line 2: `b = a` doesn't create another student. It copies the two addresses into `b` and adds one to the count in the block, making it 2.
```
a ─────┐
       ├──►  [ Student: 90 ]     [ control block: reference count = 2 ]
b ─────┘
```
Changing `b->marks` to 95 changes the one shared student, which is why `a` later prints 95.

Line 3: `b` goes out of scope and its destructor subtracts one, giving 1. Someone still needs the student, so nothing is deleted.

Line 4: `a.reset()` makes `a` give up its ownership. The count becomes 0, so the student is destroyed. That is why "Student destroyed" appears before "end".

In simplified form, every `shared_ptr` destructor does this:
```
subtract 1 from the reference count
if the count is now 0:
    destroy the object
```
### 8.4 What else the block holds

| Item | Purpose |
|---|---|
| Reference count | The number of owners. At 0 the object is destroyed |
| Weak count | The number of `weak_ptr` watchers |
| Deleter | How to destroy the object, usually plain `delete` |

A `weak_ptr` watches an object without owning it, and later must be able to ask whether the object is still alive. The answer is in the control block. So after the object is destroyed, the block stays while any `weak_ptr` is watching, and is freed when there are no owners or watchers left.
### 8.5 Two control blocks by mistake
```cpp
Student* raw = new Student(90);
std::shared_ptr<Student> x(raw);
std::shared_ptr<Student> y(raw);     // wrong
```
A bare address carries no information about existing owners, so each line creates a new control block with a count of 1. Both `x` and `y` believe they are the only owner, and the student is deleted twice. Write `auto y = x;` instead: copying a `shared_ptr` reuses the same block.

---
---
## 9. weak_ptr and cycles

A `shared_ptr` is a smart pointer that counts the owners of an object and destroys it when the count reaches 0. A `weak_ptr` looks at such an object without owning it, so it doesn't raise the count.
### 9.1 Why we need it
If two objects own each other through `shared_ptr`, their counts never reach 0, so neither is destroyed. This is a cycle, and it leaks memory.
```cpp
#include <iostream>
#include <memory>
#include <string>

struct Person {
    std::string name;
    std::shared_ptr<Person> partner;          // owns the partner
    ~Person() { std::cout << name << " destroyed "; }
};

int main() {
    auto a = std::make_shared<Person>();      // Asha: count 1
    auto b = std::make_shared<Person>();      // Bala: count 1
    a->name = "Asha";
    b->name = "Bala";
    a->partner = b;                           // Bala: count 2
    b->partner = a;                           // Asha: count 2
}                                             // nothing is printed: both leak
```
```
[ Asha ] ───owns───► [ Bala ]
    ▲                    │
    └───────owns─────────┘
count 1              count 1        (after a and b are gone)
```
### 9.2 The fix
Make the link a `weak_ptr`:
```cpp
std::weak_ptr<Person> partner;       // looks, doesn't own
```
Each count now stays 1 and drops to 0 at the end of `main`, so both are destroyed.
### 9.3 Using a weak_ptr
You can't use `*` or `->` on it, because the object may already be gone. Call `lock()` first.
```cpp
std::weak_ptr<int> w;
{
    auto s = std::make_shared<int>(7);
    w = s;
    std::cout << s.use_count();      // 1: w doesn't count
    if (auto p = w.lock())           // p is a temporary shared_ptr
        std::cout << *p;             // 7
}                                    // the int is destroyed
if (!w.lock()) std::cout << "gone";
```

| Call | Gives |
|---|---|
| `w.lock()` | A `shared_ptr`, empty if the object is gone |
| `w.expired()` | `true` if the object is gone |

Use `lock()` rather than checking `expired()` and then using the object: with threads, it could be destroyed in between.
### 9.4 Where it is used

| Case | Owning link | Looking link |
|---|---|---|
| Parent and child | Parent to child: `shared_ptr` | Child to parent: `weak_ptr` |
| Doubly linked list | `next`: `shared_ptr` | `prev`: `weak_ptr` |
| Cache | The users of an item | The cache |

A raw pointer also doesn't own, but it can't tell that the object has been destroyed. A `weak_ptr` can.

---
---
## 10. enable_shared_from_this

`std::enable_shared_from_this` is a base class from `<memory>`. A class that inherits from it can get a `shared_ptr` to its own object, using the control block that already exists. This lets an object make itself stay alive, for example while work it has saved for later is waiting to run.

Inside a class, `this` is only an address. `std::shared_ptr<Task>(this)` would create a second control block, so the object would be deleted twice. The base class keeps a hidden `weak_ptr` to the control block, and `shared_from_this()` creates a new owner from it.
### 10.1 Example: a task that runs later
```cpp
#include <functional>
#include <iostream>
#include <memory>
#include <queue>
#include <string>
#include <utility>

class TaskQueue {                                     // runs saved work later
public:
    void add(std::function<void()> job) { jobs_.push(std::move(job)); }
    void runAll() {
        while (!jobs_.empty()) {
            jobs_.front()();                          // run the oldest job
            jobs_.pop();                              // and throw it away
        }
    }
private:
    std::queue<std::function<void()>> jobs_;
};

class Task : public std::enable_shared_from_this<Task> {
public:
    explicit Task(std::string name) : name_(std::move(name)) {}
    ~Task() { std::cout << name_ << " destroyed\n"; }

    void schedule(TaskQueue& queue) {
        auto me = shared_from_this();                 // one more owner
        queue.add([me] { me->run(); });               // the job keeps the Task alive
    }
    void run() { std::cout << name_ << " running\n"; }
private:
    std::string name_;
};

int main() {
    TaskQueue queue;
    {
        auto task = std::make_shared<Task>("backup");
        task->schedule(queue);
    }                                                 // the caller's pointer is gone
    std::cout << "caller finished\n";
    queue.runAll();
    std::cout << "end\n";
}
```
Output:
```
caller finished
backup running
backup destroyed
end
```
The caller's pointer is gone before the job runs, but the `Task` is still alive because the queued job owns it. It is destroyed when the job is thrown away. Capturing plain `this` instead would leave the job pointing at a destroyed object.
### 10.2 Rules
- Inherit publicly.
- A `shared_ptr` must already own the object. Otherwise `shared_from_this()` throws `std::bad_weak_ptr` (C++17).
- Don't call it in the constructor, as no `shared_ptr` owns the object yet.

---
---
## 11. Interview lines

- **Enum:** "An enum gives names to a fixed set of values. I prefer `enum class` because its names are scoped and it doesn't convert to integers implicitly."
- **Struct vs class:** "They differ only in default access and inheritance. I use a struct for plain data and a class when there are invariants to protect."
- **`enable_shared_from_this`:** "It lets an object create a `shared_ptr` to itself on the existing control block, typically so a callback can keep the object alive."
- **Control block:** "Many owners need one shared count, so it lives in a separate control block, along with the weak count and deleter. Whoever brings the reference count to zero destroys the object."
- **RAII:** "RAII ties a resource to an object's lifetime: the constructor acquires it and the destructor releases it, so it is released when the object goes out of scope, including during stack unwinding."
- **`weak_ptr`:** "Two objects holding `shared_ptr`s to each other form a cycle and are never freed. I make one link a `weak_ptr`, which doesn't add to the owner count, and call `lock()` before using it."
- **Initialisation:** "Local built-in variables are uninitialised by default, while empty braces initialise them to zero. Braces also reject narrowing conversions, though for containers they select the list constructor."
- **Move constructor:** "It takes an rvalue reference, takes over the resources of a source that is about to be discarded and leaves it empty, so there is no deep copy."
- **`noexcept`:** "It promises that no exception leaves the function, or `std::terminate` is called. It matters most on move operations, because a growing `vector` moves its elements only if the move can't throw, and otherwise copies them if it can."
- **When to apply the rules:** "When a class owns a raw resource, meaning its destructor has to release something. A pointer it doesn't own needs nothing."
- **Rule of five:** "A class that owns a raw resource should define the destructor, both copy operations and both move operations. Moves transfer ownership and leave the source empty, and should be `noexcept`."
- **Rule of zero:** "I prefer members that manage themselves, so the class needs no custom destructor, copy or move functions. That removes a whole group of memory bugs."
- **Rule of three:** "If a class manages a resource and needs a custom destructor, copy constructor or copy assignment, it needs all three. Otherwise the default copy shares the resource and releases it twice."
- **Classes:** "A constructor puts an object in a valid state. I use the initialiser list, which is required for const and reference members. Members are initialised in declaration order, after the base class, and destroyed in reverse."
- **Copying:** "The copy constructor builds a new object from another, and copy assignment overwrites an existing one. A class that owns a raw resource needs a deep copy in both, plus a destructor. Assignment handles self-assignment and returns `*this`."
- **Inheritance:** "A derived class receives the members of a base class and can extend or override its behaviour. It models an is-a relationship."
- **Polymorphism:** "Compile-time polymorphism is resolved by the compiler, through function and operator overloading. Run-time polymorphism is resolved while running, through virtual functions."
- **Abstract class:** "A pure virtual function has `= 0` and makes its class abstract, so it can't be instantiated and derived classes must implement it. I use it to define an interface."
- **Construction order:** "The base is constructed first and destroyed last. Virtual calls in a constructor or destructor don't reach the derived version."
- **Virtual destructor:** "Deleting a derived object through a base pointer needs a virtual destructor. Without it the behaviour is undefined, and typically the derived destructor is skipped, so its resources leak."
- **vTable and vPtr:** "Each class with virtual functions typically has a vTable of function addresses, and each object holds a vPtr to it. A virtual call through a base pointer reads the vPtr, picks the entry and calls it, so the object's actual type decides the function."
---
---
## 12. My questions, short answers

Q1. Why do we need a virtual destructor, and what is its role?  
It makes sure the whole object is cleaned up when it is deleted through a base pointer: the derived destructor runs, then the base one.

Q2. Does a vTable get created for pure virtual functions and abstract classes?  
In typical compilers, yes. The entry for a pure virtual function points to an error handler.

Q3. Does `final` stop the inheritance flow?  
On a class, yes: nothing can inherit from it. On a virtual function, it only stops that function from being replaced; the class can still be inherited.

Q4. What is the syntax of a copy constructor and an assignment operator overload for a class?  
`ClassName(const ClassName& other);` for the copy constructor, and `ClassName& operator=(const ClassName& other);` for copy assignment.

Q5. What is the general syntax of an assignment operator with a `const` parameter?  
`ClassName& operator=(const ClassName& other)`: skip self-assignment, copy the data, then `return *this;`. A `const` object itself can't be assigned to.

Q6. Why are some constructors marked `explicit` and some copy constructors deleted?  
`explicit` stops silent conversions. Deleting the copy functions stops objects that own a unique resource, such as a file, from being duplicated.

Q7. Why do we need the rule of three, and what does it solve?  
A class that manages a resource gets a shallow copy by default. Writing all three gives each object its own copy and releases it once.

Q8. What is the `noexcept` keyword for?  
It promises that no exception leaves the function. If one does, the program is terminated.

Q9. Where should I add `noexcept`, and do I have to throw an error if something goes wrong?  
Add it after the parameter list and `const`, on functions that can't let an exception out, such as move operations and simple getters. Nothing has to be thrown: report failure with a return value.

Q10. What is a move constructor?  
A constructor taking `ClassName&&` that takes over the source's resources instead of copying them, and leaves the source empty.

Q11. Without `noexcept`, is it still a move constructor?  
Yes, the `&&` parameter makes it one. The difference is that a growing `vector` copies the elements instead, if they can be copied.

Q12. Do the rules apply to every class with a pointer or heap memory, and which classes need them?  
Only to classes that own the resource, meaning they must release it. A class that only refers to an object owned elsewhere follows the rule of zero.

Q13. What is RAII, and how does C++ guarantee it?  
An object takes a resource when created and releases it in its destructor, which C++ runs automatically when a local object goes out of scope.

Q14. Are shared pointers part of RAII?  
Yes. A `shared_ptr` releases its share in its destructor, and the object is deleted when the last owner goes.

Q15. What is the control block, and does it hold the reference count?  
It is a small piece of memory on the heap shared by all owners of an object. Yes, it holds the reference count, along with the weak count and the deleter.

Q16. Can a struct's member functions be made `private` or `protected`?  
Yes, with the same keywords as in a class. Only the default differs: a struct's members are public.

Q17. Should I use classes everywhere instead of structs?  
No. Structs suit plain data, and classes suit types with rules to protect.

Q18. What integer values do enum names get by default?  
The first is 0 and each next one is one more than the one before. Setting a value restarts the counting from it.

Q19. Can enum values be something other than numbers?  
No, only whole numbers, which includes characters and build-time constant expressions. For text, write a function that translates the value.

---
---
## Reference

- Prepared notes: [[Cpp-Fundamentals]] sections 3 and 6
