---
title: Concepts
topic: Programming
subtopic: Multithreading
order: 1
---

### Thread

An independent flow of execution inside a process.  
A program starts with one (the main thread) and can start more.

```rust
std::thread::spawn(|| println!("hi"));
```

### Process vs thread

A process has its own memory. Threads of the same process share it.  
Sharing is cheap and fast, but it is where the bugs come from.

### Concurrency vs parallelism

Concurrency: multiple flows in progress, taking turns.  
Parallelism: multiple flows running at the same instant, each on its own CPU core.  
Threads give parallelism when there are free cores, concurrency otherwise.

### Join

Blocks the caller until the thread finishes.  
Without it the main thread may end first.

```rust
let h = std::thread::spawn(|| 1);
h.join().unwrap();               // wait here
```

### Context switch

The OS pauses one thread and runs another.  
It can happen between any two instructions, so the order of execution is not predictable.  
Each switch has a cost: the state of the thread must be saved and restored.

### Shared state

Data that more than one thread can read and write.  
Read-only shared data is safe. Writes are the problem.

### Race condition

The result depends on the order the threads happen to run.  
Typical case: `x += 1` is read, add, write. Two threads read the same value, both write back, one update is lost.

### Critical section

The part of the code that touches shared state and must not run in two threads at once.

### Mutex

A lock that only one thread can hold. The others wait until it is released.  
It protects a [critical section](#critical-section).

```rust
let m = std::sync::Mutex::new(0);
*m.lock().unwrap() += 1;         // lock held until the guard is dropped
```

### Deadlock

Threads wait on each other forever.  
Classic case: thread A holds lock 1 and wants lock 2, thread B holds lock 2 and wants lock 1.

### Atomic operation

An operation that other threads cannot see half done.  
Cheaper than a lock, but limited to simple operations (counters, flags).

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

let n = AtomicUsize::new(0);
n.fetch_add(1, Ordering::SeqCst);
```

### Semaphore

A counter of permits. A thread takes one to enter and gives it back on exit.  
When no permits are left, threads wait.  
A mutex is a semaphore with one permit.

### Condition variable

Lets a thread sleep until another thread signals that something changed.  
Avoids looping to check a value.

### Message passing

Threads do not share state, they send each other values through a channel.  
No shared writes, so no locks are needed.

```rust
let (tx, rx) = std::sync::mpsc::channel();
tx.send(1).unwrap();
rx.recv().unwrap();              // blocks until a value arrives
```

### Thread pool

A fixed set of threads that take jobs from a queue.  
Avoids creating a thread per job and caps how many run at once.

### Thread safety

Code is thread safe when it behaves correctly no matter how the threads interleave.  
Not thread safe means it only works if the threads happen not to overlap.

Take a web server counting requests. Every request does `count = count + 1`, which is three steps: read, add, write.  
Not thread safe: two requests read 41, both add one and both write 42. Two requests happened, the counter says one.  
Thread safe: the increment is one indivisible step (an atomic) or happens under a mutex, so the second request always sees the first one's result.

Take a cache shared by all request threads, backed by a plain map.  
Not thread safe: one thread inserts while another reads. If the insert makes the map resize, the reader walks a structure that is half moved and gets garbage or crashes.  
Thread safe: every access takes the same lock, or the map is a concurrent one that handles this internally.

Take a bank transfer: check that the balance covers the amount, then withdraw.  
Not thread safe: with 100 in the account, two threads each withdraw 80. Both run the check before either withdraws, both pass, and the balance ends at -60.  
Thread safe: the check and the withdraw run under one lock, so the second thread checks only after the first one finished.

Take a lazily created singleton: create the object the first time someone asks for it.  
Not thread safe: two threads both see "not created yet" and both create it, so there are two "single" objects.  
Thread safe: the check and the creation are guarded together so it is created exactly once.

Take a log file written by many threads.  
Not thread safe: two threads write at the same time and their text interleaves, so one line contains pieces of two messages.  
Thread safe: writes go through a lock, or through a queue read by a single writer thread.

What the cases have in common is shared state with a gap between looking at it and changing it. Thread safe code closes that gap, either by making the whole step indivisible or by not sharing the state at all.

The failure is intermittent. It needs an unlucky interleaving, so the code passes tests and breaks under load.  
Read-only data is thread safe with no extra work, since nothing changes.  
Making each step safe is not enough. In the bank case "check" and "withdraw" can each be safe on their own and the transfer is still wrong, because the gap between them is open.

## How they relate

- Threads give [concurrency or parallelism](#concurrency-vs-parallelism); a [context switch](#context-switch) is how the OS shares one core between them.
- Threads share memory, so there is [shared state](#shared-state).
- Shared state + writes + unpredictable order = [race condition](#race-condition).
- Fix 1: guard the [critical section](#critical-section) with a [mutex](#mutex) (or a [semaphore](#semaphore) to allow N threads in).
- Fix 2: use an [atomic operation](#atomic-operation) when the critical section is one simple operation.
- Fix 3: avoid sharing with [message passing](#message-passing).
- Locks bring a new problem: [deadlock](#deadlock).
- A [condition variable](#condition-variable) is used with a mutex to wait for a change.
- A [thread pool](#thread-pool) reuses threads, and its jobs come through a queue (message passing).
- [Thread safe](#thread-safety) code is the goal all of the above serve.
