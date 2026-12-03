# Multithreading Notes

## Table of contents

- [1. Building and debugging thread programs](#1-building-and-debugging-thread-programs)
- [2. Threads and the CPU](#2-threads-and-the-cpu)
	- [2.6 Context switching](#26-context-switching)
- [3. Creating a thread](#3-creating-a-thread)
	- [3.2 What you can pass](#32-what-you-can-pass)
	- [3.3 How arguments are passed](#33-how-arguments-are-passed)
- [4. `join`, `joinable` and `detach`](#4-join-joinable-and-detach)
	- [4.2 `joinable`](#42-joinable)
- [5. Changing local variables from a thread](#5-changing-local-variables-from-a-thread)
	- [5.3 Lambda](#53-lambda)
	- [5.5 When can main read the value](#55-when-can-main-read-the-value)
- [6. What can crash a thread program](#6-what-can-crash-a-thread-program)
- [7. Data race and race condition](#7-data-race-and-race-condition)
	- [7.3 Race condition](#73-race-condition)
	- [7.4 Locking the check and the action together](#74-locking-the-check-and-the-action-together)
	- [7.5 `volatile`](#75-volatile)
- [8. Condition variables](#8-condition-variables)
	- [8.3 Waiting and notifying](#83-waiting-and-notifying)
	- [8.4 Declaration of `wait`](#84-declaration-of-wait)
	- [8.6 The predicate](#86-the-predicate)
	- [8.7 Printing odd and even numbers](#87-printing-odd-and-even-numbers)
- [9. Related notes](#9-related-notes)

---

**Abbreviations**
- **RAII:** resource acquisition is initialisation
- **SMT:** simultaneous multithreading

---

## 1. Building and debugging thread programs

Compile flags and gdb basics: section 1 of `Notes_cpp_core.md`. This section adds what threads need.

### 1.1 Compile with `-pthread`

```bash
g++ -std=c++17 code.cpp -Wall -g -O0 -pthread -o out
./out
```
`-pthread` enables thread support. Some Linux toolchains fail to link or run threaded programs without it.

### 1.2 Threads in gdb

`info threads` lists all threads. Run gdb on Linux, as described in section 1.4 of `Notes_cpp_core.md`.

---

## 2. Threads and the CPU

### 2.1 Basic terms

**Program:** a file of instructions stored on disk, such as the `out` file that the compiler creates. It is passive: it uses no CPU and does nothing until you run it.

**Process:** a program that is running. When you run `./out`, the OS loads it into memory and creates a process for it.
- A process gets its own memory (for the code, global variables, heap and stacks), a process ID, and resources such as open files.
- One process cannot normally read or change another's memory, so a crash in one usually leaves the others running.
- Running the same program twice creates two separate processes, each with its own copy of the variables.

**Thread:** a single sequence of instructions being executed inside a process. It is what actually runs on a CPU core.
- Every process has at least one thread and can create more, so that different parts of the program make progress at the same time. For example, one thread downloads a file while another responds to the user.
- Each thread keeps its own position in the code and its own stack (local variables and function calls).
- All threads of a process share its global variables, heap and open files. This makes sharing data easy, but two threads changing the same data without protection causes bugs.

```
program (file on disk)  --run-->  process (own memory)
                                    ├── thread 1
                                    └── thread 2
```

| Term           | Meaning                                                                                       |
|----------------|-----------------------------------------------------------------------------------------------|
| Scheduler      | The part of the operating system (OS) that decides which thread runs next, and on which core. |
| Multitasking   | The OS running many tasks, such as different programs, by sharing the CPU among them.         |
| Multithreading | One program having more than one thread.                                                      |
| Concurrency    | Several threads making progress by taking turns, which is possible even on one core.          |
| Parallelism    | Several threads running at the same instant, which needs more than one hardware thread.       |

### 2.2 The main thread

`main` is where your own code normally starts, but startup code such as `_start` runs before it, and some embedded platforms use a different entry function.

When the OS starts a program, it creates a process with exactly one thread, called the main thread. That thread runs the startup code, then `main`, then `exit`. More threads exist only if your code, or a library it uses, creates them. The OS multitasks by scheduling threads, and your program becomes multithreaded only when it has a second one.
```cpp
#include <iostream>
#include <thread>

void work() {
    std::cout << "worker thread\n";
}

int main() {
    std::thread t(work);   // now there are 2 threads
    t.join();              // main thread waits for t to finish
    std::cout << "main thread\n";
}
```
Each thread has its own stack, which holds its local variables and function calls. All threads of a process share its global variables and heap memory. Sharing makes communication between threads easy, but it is also why shared data needs protection, such as a lock.

Returning from `main` ends the whole process, not only the main thread:

| Situation                                                          | Result                                                                               |
|--------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| `join()` is called before returning                                | The main thread waits for the other thread, then the program exits cleanly.          |
| A `std::thread` object is destroyed without `join()` or `detach()` | `std::terminate()` is called and the program crashes.                                |
| `detach()` is called, then `main` returns                          | The process ends and the detached thread is cut off, even in the middle of its work. |

A process and a thread differ mainly in isolation. Processes have separate memory, so one crashing usually does not affect the others, but communication between them costs more. Threads are cheaper to create and share data easily, but a segmentation fault in one thread kills the whole process.

On an embedded device with no OS, there is a single flow of execution: the loop in `main`, paused now and then by interrupts (signals from the hardware). On a real-time OS such as FreeRTOS, threads are called tasks, and typically `main` creates them and starts the scheduler.

### 2.3 Hardware cores and Hyper-Threading

- A physical core is a real processing unit on the chip.
- A hardware thread (logical core) is a slot that can run one software thread at a time.
- Hyper-Threading, also called SMT, gives one core 2 hardware threads. They share the core's internal parts, so speed does not double.

| Example CPU               | Cores | Threads running at the same instant          |
|---------------------------|-------|----------------------------------------------|
| AMD Ryzen 9 7900X         | 12    | 24                                           |
| Intel Core i7-13700H      | 14    | 20 (only its 6 performance cores run 2 each) |
| CPU with 12 cores, no SMT | 12    | 12                                           |

### 2.4 How many threads can the system run

- At the same instant: only as many as there are hardware threads.
- In total: often thousands. Memory (each thread needs its own stack) and OS settings set the limit, not the core count. If a thread cannot be created, `std::thread` throws `std::system_error`.

How many to create depends on the work:

| Work type | Meaning                                | Good starting count                   |
|-----------|----------------------------------------|---------------------------------------|
| CPU-bound | Mostly calculating                     | About the number of hardware threads  |
| I/O-bound | Mostly waiting for the network or disk | More, as a waiting thread uses no CPU |

A thread pool creates a fixed set of threads once and gives them tasks from a queue, which avoids creating a new thread for every task.

### 2.5 More threads than cores

With more threads than cores, the OS gives each thread a short turn (a time slice) and then pauses it so another can run (preemption). A new thread therefore does not wait for the others to finish.

Example: 10 cores without Hyper-Threading, where each thread needs 10 seconds of calculation and no I/O.

|                        | 10 threads | 11 threads                                                   |
|------------------------|------------|--------------------------------------------------------------|
| CPU usage              | 100%       | 100%                                                         |
| Running at any instant | 10         | 10                                                           |
| All finish at about    | 10 s       | 11 s (110 s of work / 10 cores), plus a little for switching |

A new thread may have to wait if higher-priority real-time threads hold all the cores, or if the system has no preemption (some small embedded systems).

### 2.6 Context switching

Giving threads turns like this is called time slicing. Each swap of one thread for another is a context switch: the OS saves the state of the current thread, so that it can resume from the same point later, and loads the state of the next one.

A context switch costs a little time, which is why 11 threads take slightly more than 11 seconds. With far more threads than cores, this overhead can slow down CPU-heavy work. Switching between threads of the same process is cheaper than switching between processes, because the memory stays the same.

---

## 3. Creating a thread

### 3.1 Syntax of `std::thread`

General form:
```cpp
#include <thread>

std::thread t(callable, arg1, arg2);   // any number of arguments, including none
```
**Callable:** anything you can put `(...)` after to call it.
- `t` is an object that represents the new thread. The thread starts **immediately**; there is no separate `start()` call.
- From this line on, both threads can run at the same time, so you cannot assume any order between them.
- The constructor is a template, so it accepts any type of callable.
- The callable's return value is thrown away.
- A `std::thread` cannot be copied, only moved.

### 3.2 What you can pass

Function name:
```cpp
void show(int n) { std::cout << n << '\n'; }

std::thread t(show, 1);
t.join();
```
Function pointer:
```cpp
void (*fp)(int) = show;

std::thread t(fp, 2);
t.join();
```
Lambda (a function without a name, written where you need it):
```cpp
std::thread t([](int n) { std::cout << n << '\n'; }, 3);
t.join();
```
Functor (an object of a class that has `operator()`):
```cpp
struct Printer {
    void operator()(int n) const { std::cout << n << '\n'; }
};

std::thread t(Printer{}, 4);
t.join();
```
**Trap:** `std::thread t(Printer());` does not start a thread. C++ reads it as the declaration of a function named `t` (the most vexing parse). Use braces: `std::thread t{Printer{}};`.

Member function (pass the function, then the object, then the arguments):
```cpp
struct Counter {
    int total = 0;
    void add(int n) { total += n; }
};

Counter c;
std::thread t(&Counter::add, &c, 5);   // like calling c.add(5)
t.join();                              // c.total is 5
```
**Trap:** passing `c` instead of `&c` compiles, but the thread updates a copy, so `c.total` stays 0.

`std::function` (an object that can hold any callable with a given signature):
```cpp
#include <functional>

std::function<void(int)> f = show;     // returns void, takes an int

std::thread t(f, 6);                   // the thread copies f
t.join();
```
**Does `show` become a `std::function`?** No. The thread stores a copy of the exact type you pass:

| You pass              | The thread stores                   |
|-----------------------|-------------------------------------|
| Function name `show`  | A function pointer, `void (*)(int)` |
| Function pointer `fp` | A function pointer, `void (*)(int)` |
| Lambda                | The lambda's own type               |
| `std::function`       | A `std::function`                   |

A conversion to `std::function` happens only where a **parameter** is declared as one:
```cpp
void apply(std::function<void(int)> job) { job(7); }

std::thread t(apply, show);   // both are stored as function pointers
t.join();                     // inside the new thread, show is converted into job
```
`std::function` is useful for storing different kinds of callable under one type. It costs an indirect call and sometimes a heap allocation.

### 3.3 How arguments are passed

`std::thread` **copies** the callable and its arguments into storage that belongs to the new thread. This is a safe default, because the thread might outlive the original variables.

To make the thread use the original variable, wrap it in `std::ref` (from `<functional>`) or pass its address:

| Parameter type | You pass          | Result                                             |
|----------------|-------------------|----------------------------------------------------|
| `int v`        | `score`           | The thread changes a copy                          |
| `int& v`       | `score`           | Does not compile                                   |
| `int& v`       | `std::ref(score)` | The thread changes `score`                         |
| `const int& v` | `score`           | Refers to the thread's copy, not to `score`        |
| `int* v`       | `&score`          | The pointer is copied, but still points to `score` |

---

## 4. `join`, `joinable` and `detach`

These are member functions of the thread object: `t.join()`, `t.joinable()` and `t.detach()`.

### 4.1 `join`

`t.join()` means "wait here until thread `t` has finished":
```cpp
std::thread t(show, 1);
t.join();                      // blocks the calling thread until t is done
std::cout << "t is done\n";
```
- After `join()` returns, everything the thread wrote is visible to the thread that joined it.
- A thread can be joined only once. A second `join()` throws `std::system_error`.

### 4.2 `joinable`

`t.joinable()` returns `true` if the object still owns a thread, that is, one that has been neither joined nor detached.

| State of `t`                                | `joinable()` |
|---------------------------------------------|--------------|
| Created with a callable, still running      | `true`       |
| Function finished, but not yet joined       | `true`       |
| After `join()`                              | `false`      |
| After `detach()`                            | `false`      |
| Default constructed: `std::thread t;`       | `false`      |
| Moved from: `std::thread u = std::move(t);` | `false`      |

Check before joining:
```cpp
if (t.joinable()) {
    t.join();                  // safe: never joins twice
}
```
**Destroying a joinable `std::thread` calls `std::terminate()`**, even if its function has already finished. Both silent choices would be bad: waiting could hang the program, and detaching could leave dangling references.

An early `return` or an exception can skip `join()`. The fix is RAII, which means joining in a destructor:
```cpp
class ThreadGuard {
public:
    explicit ThreadGuard(std::thread& t) : t_(t) {}
    ~ThreadGuard() {
        if (t_.joinable()) t_.join();
    }
    ThreadGuard(const ThreadGuard&) = delete;
    ThreadGuard& operator=(const ThreadGuard&) = delete;
private:
    std::thread& t_;
};

std::thread t(show, 1);
ThreadGuard guard(t);          // t is joined however the scope is left
```
C++20 provides `std::jthread`, which joins automatically in its destructor.

### 4.3 `detach`

`t.detach()` lets the thread run on its own. The object no longer owns it, so you can never wait for it. It is risky when the thread refers to variables that may be destroyed before it finishes.

---

## 5. Changing local variables from a thread

### 5.1 Separate stacks, one memory

Each thread has its own stack, but all stacks are in the **same process memory**. "Own stack" means each thread puts its function calls there. It does not block other threads from it. A thread that has a reference or a pointer to a local variable of `main` can read and change it:
```
main thread's stack            worker thread's stack
┌──────────────────┐           ┌──────────────────┐
│ score = 5        │ ◄──────── │ v  (refers to it)│
└──────────────────┘           └──────────────────┘
```
The change reaches `main` only if the **whole path** is by reference. One copy anywhere along the way, and the thread changes the copy.

### 5.2 Plain function

By value, by reference and by pointer:
```cpp
void byValue(int v) { v += 10; }
void byRef(int& v)  { v += 10; }
void byPtr(int* v)  { *v += 10; }

int main() {
    int score = 5;

    std::thread a(byValue, score);             a.join();   // 5:  changed a copy
    std::thread b(byRef, std::ref(score));     b.join();   // 15: original
    std::thread c(byPtr, &score);              c.join();   // 25: original
}
```
`byValue` with `std::ref(score)` still changes only a copy, because the parameter `v` is a plain `int`.

### 5.3 Lambda

**Capture by reference:** the lambda holds a reference to the original, so `std::ref` is not needed:
```cpp
int score = 5, bonus = 100;

std::thread t([&score, &bonus] {
    score += 10;
    bonus += 1;
});
t.join();

std::cout << score << ' ' << bonus;    // 15 101
```
`[&]` captures by reference every local variable that the lambda uses.

**Reference parameter:** this is an argument, and arguments are copied, so `std::ref` is needed:
```cpp
int score = 5;

std::thread t([](int& v) { v += 10; }, std::ref(score));
t.join();                              // score is 15
```
**Capture by value:** the lambda has its own copy. `mutable` is required to change that copy:
```cpp
int score = 5;

std::thread t([score]() mutable { score += 10; });
t.join();                              // score is still 5
```

### 5.4 `std::function`

In `std::function<void()>`, `void` is the return type and `()` is the parameter list.

**Lambda with a `&` capture:** the thread copies `job`, which copies the lambda, and that copy still refers to `score`:
```cpp
int score = 5;

std::function<void()> job = [&score] { score += 10; };
std::thread t(job);
t.join();                              // score is 15
```
Reference parameter:
```cpp
int score = 5;

std::function<void(int&)> job = [](int& v) { v += 10; };
std::thread t(job, std::ref(score));
t.join();                              // score is 15
```
**Trap:** this compiles, but `std::ref` only gets the original as far as the call. The `int` parameter then copies it:
```cpp
int score = 5;

std::function<void(int)> job = [](int v) { v += 10; };    // int, not int&
std::thread t(job, std::ref(score));
t.join();                              // score is still 5
```

### 5.5 When can main read the value

Read it **after `join()` returns**:
```cpp
std::thread t(byRef, std::ref(score));
std::cout << score;      // wrong: t may be writing right now
t.join();
std::cout << score;      // correct
```
The first read is a **data race**: one thread reads while another writes, with nothing coordinating them. In C++ this is undefined behaviour (see section 7).

The variable must also **stay alive** as long as the thread uses it.

How it connects: the thread copies what you pass → a pointer, `std::ref` or a `&` capture still leads to the original → the original must stay alive → `join()` is where the result is safe to read.

---

## 6. What can crash a thread program

A crash in any thread kills the **whole process**.

| Cause                                                                | What happens                                    | Fix                                        |
|----------------------------------------------------------------------|-------------------------------------------------|--------------------------------------------|
| Joinable thread destroyed (missed `join`, early `return`, exception) | `std::terminate`                                | Join on every path, or use RAII            |
| Assigning to a joinable thread: `t = std::thread(work);`             | `std::terminate`                                | Join the old thread first                  |
| `join()` twice, or after `detach()`                                  | Throws `std::system_error`                      | Check `joinable()`                         |
| Exception leaves the thread function                                 | `std::terminate`                                | `try` / `catch` inside the thread function |
| Empty `std::function` as the callable                                | `std::bad_function_call`, then `std::terminate` | Pass one that is set                       |
| Dangling reference or pointer, or a captured `this`                  | Undefined behaviour                             | Make the data outlive the thread           |
| Null pointer, out of bounds, stack overflow                          | Usually a segmentation fault                    | The same care as in any code               |
| Data race, such as two threads calling `push_back` on one `vector`   | Undefined behaviour, often only now and then    | Protect shared data, such as with a lock   |

- With an empty `std::function`, the `std::bad_function_call` is thrown in the new thread, so `std::terminate` runs.
- A captured `this` dangles when the object is destroyed before the thread ends.
- A `try` / `catch` around the thread's creation cannot catch its exception, because an exception travels only up the stack of its own thread.
- A deadlock (threads waiting for each other forever) is not a crash: the program hangs.
- If a thread cannot be created, the constructor throws `std::system_error` in the creating thread.

---

## 7. Data race and race condition

### 7.1 Why `++count` is not one step

**Shared data:** data that more than one thread can reach, such as a global variable.

`++count` looks like one step, but the CPU usually does three: read the value, add one, write it back. A thread can be paused between any of them.

Two threads run `work()`, and the result may be less than 200000:
```cpp
int count = 0;

void work() {
    for (int i = 0; i < 100000; ++i) ++count;
}
```
How an update gets lost:
```
count is 5
Thread A: reads 5
Thread B: reads 5
Thread A: writes 6
Thread B: writes 6        -> two increments, but count is 6, not 7
```

### 7.2 Data race

**Data race:** two threads access the same memory at the same time, at least one writes, and there is no synchronisation (nothing such as a mutex or an atomic coordinates them).
- In C++ it is undefined behaviour, so a wrong count is only one possible result.
- Threads that only read the data are safe.
- Reading `score` before `join()` (section 5.5) and two threads calling `push_back` on one `vector` (section 6) are both data races. In 5.5, `join` is the synchronisation that removes it.

**Mutex:** a lock that only one thread can hold at a time. `std::lock_guard` locks it when created and unlocks it at the end of the scope.

Fix 1, a mutex lets one thread in at a time:
```cpp
std::mutex m;

void work() {
    for (int i = 0; i < 100000; ++i) {
        std::lock_guard<std::mutex> lock(m);
        ++count;
    }
}
```
Fix 2, an atomic makes the read, add and write one indivisible step:
```cpp
std::atomic<int> count{0};

void work() {
    for (int i = 0; i < 100000; ++i) ++count;
}
```

### 7.3 Race condition

**Race condition:** a logic bug where the result depends on the timing of the threads. It can happen even when every access is locked, so a mutex alone does not remove it.

`balance` starts at 100, and `getBalance()` and `take()` each lock the same mutex `m`:
```cpp
void withdraw(int x) {
    if (getBalance() >= x)    // locks, reads, unlocks
        take(x);              // locks again, subtracts
}
```
Two threads call `withdraw(80)`:
```
Thread A: reads 100
Thread B: reads 100
Thread A: takes 80        -> balance 20
Thread B: takes 80        -> balance -60, because its check is stale
```
No lock is held between the check and the action.

### 7.4 Locking the check and the action together

**Fix:** one lock covers both. An atomic `balance` would not help, as the gap would remain.
```cpp
void withdraw(int x) {
    std::lock_guard<std::mutex> lock(m);
    if (balance >= x) balance -= x;
}
```
**Trap:** calling `getBalance()` or `take()` while holding `m` locks it again. This is undefined behaviour, and the program usually hangs.

How it connects: `++count` is three steps, so unprotected threads have a data race → a mutex or an atomic removes it → a race condition can remain if one lock does not cover both the check and the action → locking twice to cover it causes the self-lock trap.

### 7.5 `volatile`

**Optimisation:** the compiler rewriting your code to run faster while keeping the same result. One common trick is to read a variable from memory once, keep it in a CPU register, and reuse that copy.

`volatile` switches that trick off for one variable. It tells the compiler: "this value can change in ways you can't see, so perform **every** read and write exactly as written."

### 7.6 Finding them while debugging

**ThreadSanitizer:** a tool built into GCC and Clang that reports data races while the program runs.

Compile with the flag, then run as usual:
```bash
g++ -std=c++17 -fsanitize=thread -g -pthread code.cpp -o out
./out
```
Main lines of the report for `work()` run by two threads (shortened):
```
WARNING: ThreadSanitizer: data race
  Write of size 4 by thread T2:
    #0 work() code.cpp:4
  Previous write of size 4 by thread T1:
    #0 work() code.cpp:4
  Location is global 'count'
```
`-g` adds the file names and line numbers. The tool only checks code that actually runs, and it slows the program down.

It does not generally find race conditions such as `withdraw`. For those, look for a decision made under one lock and acted on under another.

---

## 8. Condition variables

### 8.1 What a condition variable is

**Condition:** something a thread needs to be true before it continues, such as "the data is ready".

**Condition variable:** `std::condition_variable` (from `<condition_variable>`) lets a thread sleep until another thread signals that the condition may have changed.
- `wait`: put this thread to sleep until the condition holds.
- `notify_one` / `notify_all`: wake one or all of the sleeping threads.

### 8.2 The problem it solves

**Busy waiting:** a thread that keeps checking in a loop, burning CPU while doing nothing useful. A sleeping thread uses none.
```cpp
while (true) {
    std::lock_guard<std::mutex> lock(m);
    if (ready) break;      // checks again and again
}
```

### 8.3 Waiting and notifying

One thread waits, another signals:
```cpp
std::mutex m;
std::condition_variable cv;
bool ready = false;

void waiter() {
    std::unique_lock<std::mutex> lock(m);
    cv.wait(lock, [] { return ready; });     // sleep until ready is true
    std::cout << "go\n";
}

void signaller() {
    {
        std::lock_guard<std::mutex> lock(m);
        ready = true;                        // change the condition under the lock
    }
    cv.notify_one();                         // then wake the waiter
}
```
1. The waiter locks `m` and calls `wait`, which checks `ready`.
2. If it is false, `wait` releases the mutex and sleeps. Otherwise the signaller could never lock `m`.
3. After a notify, the waiter wakes, locks the mutex again and rechecks.
4. It continues only if `ready` is true, still holding the lock.

### 8.4 Declaration of `wait`

Member functions of `std::condition_variable` (simplified):
```cpp
void wait(std::unique_lock<std::mutex>& lock);

template <class Predicate>
void wait(std::unique_lock<std::mutex>& lock, Predicate pred);

void notify_one() noexcept;
void notify_all() noexcept;
```
- The first argument is always a `std::unique_lock<std::mutex>`, passed by reference.
- **Why `unique_lock`:** `wait` has to unlock and relock, which `lock_guard` cannot do.
- The calling thread must already hold the lock, or the behaviour is undefined.
- `pred` is any callable (section 3) that takes no arguments and returns `bool`, usually a lambda.
- `std::condition_variable_any` accepts other lock types, such as `std::shared_lock`.
- `wait_for` and `wait_until` add a time limit. With a predicate, they return its final value.

### 8.5 Why the mutex is needed

Checking `ready` and going to sleep must happen together (see section 7.4). Otherwise the signaller could set `ready` and notify in the gap, and the waiter would sleep forever.

### 8.6 The predicate

**Predicate:** a function that returns whether the condition holds. `cv.wait(lock, pred)` means:
```cpp
while (!pred()) cv.wait(lock);
```
It protects against two problems:
- **Spurious wake-up:** `wait` returns although nobody notified. The loop checks again and goes back to sleep.
- **Lost wake-up:** a notify sent while nobody is waiting is not stored. If the signaller runs first, the predicate is already true, so the waiter does not sleep.

Common bugs:
- Calling `wait` without a predicate.
- Changing `ready` without the lock.
- Forgetting to notify.

### 8.7 Printing odd and even numbers

Two threads print 1 to 10 in order: one prints the odd numbers, the other the even ones. They must take turns, so each waits until it is its turn.
```cpp
#include <condition_variable>
#include <iostream>
#include <mutex>
#include <thread>

std::mutex m;
std::condition_variable cv;
int current = 1;                 // next number to print
const int N = 10;

void print(int parity) {         // 1 = odd thread, 0 = even thread
    while (true) {
        std::unique_lock<std::mutex> lock(m);
        cv.wait(lock, [&] { return current > N || current % 2 == parity; });
        if (current > N) return;             // finished
        std::cout << current << ' ';
        ++current;
        cv.notify_one();                     // tell the other thread
    }
}

int main() {
    std::thread odd(print, 1);
    std::thread even(print, 0);
    odd.join();
    even.join();
}
// 1 2 3 4 5 6 7 8 9 10
```
- `current % 2 == parity` means "it is my turn". `current` is read and changed only while `m` is locked.
- The `unique_lock` is created inside the loop, so it unlocks at the end of each round.

If the even thread starts first:
```
current = 1
even: locks, 1 % 2 != 0          -> sleeps, releasing the lock
odd:  locks, 1 % 2 == 1          -> prints 1, current = 2, notifies
odd:  loop ends, lock released
even: wakes, relocks, 2 % 2 == 0 -> prints 2, current = 3, notifies
```
Why `current > N` appears twice:
- **In the predicate:** after the last number, the thread that printed it waits again, and its turn never comes. The other thread returns without notifying again. Without `current > N`, the waiting thread sleeps forever and `join()` hangs.
- **In the `if`:** it makes a thread return. Without it, the threads keep printing past `N` and never stop.

**Three threads:** with ids 0, 1 and 2, wait for `current % 3 == id` and use `notify_all()`. `notify_one` might wake a thread whose turn it is not, and the right one would stay asleep.

---

## 9. Related notes

- [`Notes_memory.md`](Notes_memory.md): stack and heap
- [`Notes_cpp_core.md`](Notes_cpp_core.md): gdb
