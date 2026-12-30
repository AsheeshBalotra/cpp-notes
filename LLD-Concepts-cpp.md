# LLD concepts in C++ (interview notes)

## Table of contents

- [1. What threads share](#1-what-threads-share)
- [2. What crosses a thread boundary](#2-what-crosses-a-thread-boundary)
- [3. Three ways to use shared_ptr](#3-three-ways-to-use-shared_ptr)
- [4. Why the current request belongs to one call](#4-why-the-current-request-belongs-to-one-call)
- [5. HTTP request and response through NotificationController](#5-http-request-and-response-through-notificationcontroller)
- [6. Member access and inheritance](#6-member-access-and-inheritance)
- [7. My questions, short answers](#7-my-questions-short-answers)
- [8. Related notes](#8-related-notes)

---

## 1. What threads share

An order request for user 101 arrives while a payment request for user 202 is running. A server can dispatch them to two workers in the same process. A worker can later handle another request, so a request and a thread have different lifetimes.

**Virtual address space** is the set of memory addresses a process can use. Both workers use the same address space. Starting a thread creates a new execution context within it.

```
One process, typical layout during two calls

Worker A registers and PC          Worker B registers and PC
          |                                  |
          v                                  v
Stack A                            Stack B
  request handle a                   request handle b
          |                                  |
          v                                  v
Heap      Request{101}                       Request{202}

Data/BSS  globals and ordinary static variables
Code      one copy of the instructions for sendMessage()
```

- Each thread has its own registers, program counter (PC), stack and instances of `thread_local` variables. A thread-local value can survive across requests on a reused worker.
- Each invocation gets its own ordinary local variables. The compiler can keep values in registers. Another thread can access a live local through a pointer or reference, so stack location alone gives no protection.
- All threads can access heap allocations, globals and ordinary static variables through valid addresses. A service created on the main thread's stack can also be shared by passing a reference to it.

---

## 2. What crosses a thread boundary

Calling `service.sendMessage(request)` directly runs on the calling thread. Starting `std::thread(worker, arg)` stores a callable and argument for execution on another thread. The new thread receives access through those arguments, captures and shared state. The caller's stack and register values stay with the caller.

| Argument or capture | What the worker gets |
|---|---|
| `request` by value | A copy for an lvalue. Pointer members can still refer to shared data. |
| `std::move(request)` | A move when supported. The original object remains alive in its moved-from state. |
| `&request` | A copied address. The caller must keep the object alive. |
| `std::ref(request)` or `std::cref(request)` | A wrapper that lets the worker borrow the original by reference. |
| `shared_ptr<Request> p` passed by value | A separate owner of the same request. |
| Lambda `[p]` or `[&p]` | The first copies the handle. The second borrows the handle variable itself. |

A worker parameter of type `const Request&` can bind to the thread's stored copy. Use `std::cref(request)` to borrow the original explicitly. Join the worker before that original goes out of scope.

---

## 3. Three ways to use shared_ptr

A `shared_ptr` is a handle. Its **control block** tracks ownership. The **managed object** holds the request data. A local handle typically lives on the stack. A member handle lives inside its containing object. `make_shared` typically allocates the object and control block together.

```
1. make_shared once per call       a --> Request 101     b --> Request 202
2. Copy one handle twice           a --+
                                       +--> Request 101
                                   b --+
3. Share one service member        A --+
                                       +--> service.current --> one request
                                   B --+
```

In case 2, resetting one copy leaves the other owners intact. In case 3, replacing the member changes what both workers see on their next read.

This example checks the difference between copying a request, borrowing it and copying its owner. Each join keeps the lifetime and ownership counts predictable.

```cpp
#include <cassert>
#include <functional>
#include <memory>
#include <thread>

struct Request { int userId; };

int main() {
    auto owner = std::make_shared<const Request>(Request{101});
    const Request* original = owner.get();

    std::thread copy([original](const Request& r) {
        assert(&r != original && r.userId == 101);
    }, *owner);
    copy.join();

    std::thread borrow([original](const Request& r) {
        assert(&r == original);
    }, std::cref(*owner));
    borrow.join();

    std::thread share([original](std::shared_ptr<const Request> p) {
        assert(p.get() == original);
        p.reset();  // Release only this worker's ownership.
    }, owner);
    share.join();
    assert(owner.use_count() == 1 && owner->userId == 101);
}
```

Separate handles can safely update their shared ownership count concurrently. Concurrent writes to the request data still need synchronization. Reading and replacing the same handle variable concurrently also requires synchronization.

The last strong owner releases the managed object. A weak pointer can keep the control block alive after the object is destroyed.

---

## 4. Why the current request belongs to one call

Suppose one shared service stores `shared_ptr<Request> current`. Even if each individual read and assignment takes a lock, this sequence is possible.

```
Worker A                            Worker B
current = request for 101
wait for profile 101
                                    current = request for 202
profile 101 arrives
read current -> 202
send message 202 using profile 101
```

Without synchronization, conflicting accesses to the member cause a C++ data race and undefined behaviour. A mutex around the whole operation would serialize requests while the profile service responds. An atomic shared pointer would protect the individual loads and stores but still allow the mix-up above.

Keep the sender and status manager as long-lived dependencies. Give each call its own request, profile and notification ID. Shared dependencies must support concurrent calls or synchronize their mutable state.

| Delivery model | Request lifetime |
|---|---|
| Synchronous call | Controller owns a local request. Service borrows it through `const Request&` until it returns. |
| One queued job | Move a request value into the queue so it survives the HTTP handler. |
| Independent background jobs | Give each job a copy of a `shared_ptr<const Request>` when they need the same immutable data. |

---

## 5. HTTP request and response through NotificationController

At startup the HTTP server registers a callback for the POST route. The controller and service must outlive all callbacks that use them.

```
POST /notifications  {"userId":101,"message":"Order confirmed","channels":["SMS"]}
  -> HTTP server matches method and path
  -> NotificationController::createNotification parses and validates the JSON
  -> NotificationService::sendMessage(request) assigns N1001
  -> status manager records SMS as PENDING
  -> sender fetches user 101's preferences and phone number
  -> SMS provider returns success in this synchronous example
  -> status manager saves SENT for (N1001, SMS)
  <- controller returns HTTP 201 {"id":"N1001","status":{"SMS":"SENT"}}
```

Invalid input can return HTTP 400 before invoking the service. The request object expires when the handler finishes. A later `GET /notifications/N1001` reads the saved status by ID. With multiple channels, each gets its own result under the same ID.

---

## 6. Member access and inheritance

**Member access** controls who can use a field or method directly. Suppose `SmsProvider` inherits publicly from `Provider`.

| Caller                              | `public` | `protected` | `private` |
|-------------------------------------|----------|-------------|-----------|
| Provider member or friend           | Yes      | Yes         | Yes       |
| SmsProvider member through `this`   | Yes      | Yes         | No        |
| Outside caller using a Provider     | Yes      | No          | No        |

**Protected access depends on the object too.** Inside an SmsProvider method, you can read an inherited protected field through yourself or another SmsProvider. A plain Provider reference gives too little information, even if it refers to an SmsProvider at runtime.

```cpp
class Provider {
public:
    int timeoutMs = 500;
protected:
    int retryLimit = 3;
private:
    int failures = 0;
};

class SmsProvider : public Provider {
public:
    int maxRetries() const { return retryLimit; }

    bool sameLimit(const SmsProvider& other) const {
        return retryLimit == other.retryLimit;  // Both allowed
        // A const Provider& parameter would make other.retryLimit illegal.
    }
};

void example() {
    SmsProvider sms;
    int timeout = sms.timeoutMs;    // 500
    int retries = sms.maxRetries(); // 3 through a public method
    // sms.retryLimit = 10;         // Outside caller cannot write it
    // sms.failures = 0;            // Only Provider and its friends can
}
```

**Inheritance access** controls how the derived class exposes inherited members. Read across a row to see what changes when you replace `public Provider` with `protected Provider` or `private Provider`.

| Base member | Public inheritance | Protected inheritance | Private inheritance |
|-------------|--------------------|-----------------------|---------------------|
| Public      | Public             | Protected             | Private             |
| Protected   | Protected          | Protected             | Private             |
| Private     | No direct access   | No direct access      | No direct access    |

With protected inheritance, `sms.timeoutMs` becomes inaccessible to outside callers. A further subclass can still use it. The field stays an `int`, and callers can still read it on a plain Provider object. The derived class's own public method `maxRetries()` stays public.

**Interview takeaway.** Use public inheritance when the notification service should accept an SmsProvider wherever it expects a Provider reference. Protected inheritance also prevents outside callers from making that implicit conversion.

---

## 7. My questions, short answers

Q1. Does every request get its own thread and virtual memory?  
A worker pool reuses threads. Threads in one process share its virtual address space.

Q2. Does heap allocation give every thread the same request?  
Two calls to make_shared create distinct objects. Copying one owner gives both callers access to the same object.

Q3. Can each request pass its own shared_ptr to one shared service?  
Yes. Passing by value gives the service call its own handle. A synchronous call can also borrow the controller's local request.

Q4. What goes wrong with one current request member?  
Another call can replace it during a wait. The resumed call can then combine one user's preferences with another user's message.

Q5. How can an outside caller read a protected field?  
Expose a public method such as maxRetries() that returns the value.

Q6. Does protected inheritance change the type of a base variable?  
Its type stays the same. Public and protected base members become protected through the derived class.

Q7. What does public inheritance preserve?  
Public members stay public and protected members stay protected. Private base members remain accessible to the base class and its friends.

---

## 8. Related notes

- [Notes_memory.md](Notes_memory.md) covers memory layout and smart pointer ownership.
- [MultiThreading.md](MultiThreading.md) covers thread creation, joining and data races.
