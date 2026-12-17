---
title: Threads
topic: Programming
subtopic: Rust
order: 23
---

`thread::spawn` takes anything callable with no arguments (`FnOnce()`): a closure or a plain `fn`.  
It has no arguments because it can't know what to pass.  
A closure covers this: it captures the data when created, so the thread starts with it inside.  
To call a function with arguments, wrap the call in a closure. There's no `spawn(work, 5)` form.

### Start a thread

```rust
use std::thread;
use std::time::Duration;

fn wait() {
    thread::sleep(Duration::from_secs(2));   // pauses the current thread for 2 seconds
}

fn main() {
    // spawn: starts a new thread and returns a handle
    let h = thread::spawn(wait);             // a plain fn works, no closure needed
    h.join().unwrap();                       // blocks until the thread finishes

    // Builder: same as spawn, but configured first
    let h = thread::Builder::new()
        .name("waiter".into())               // names the thread
        .spawn(wait)                         // returns a Result, creating the thread can fail
        .unwrap();
    h.join().unwrap();
}
```

### Thread handle

When a thread is started a handle (type: `JoinHandle`) is returned.  
It's like a "thread ID", allowing you to keep tabs on the thread.

The thread's [result](#join) can be accessed through the handle.

Handles work like any variable, they are dropped at the end of the scope. Threads continue running after that.

### join

Returns [`Result`](#result-usage) from thread.  
Blocks execution until the thread finishes.

Think of **join** as the flow coming back to the original point.  
It only waits, the thread started right away with `spawn`.

```rust
use std::thread;

fn main() {
    let h = thread::spawn(|| 2 + 2);
    let r = h.join().unwrap();   // 4
}
```

### thread::scope

Implementation of `spawn` that starts a list of threads and blocks until all are finished.  
Because the threads are guaranteed to end before the scope returns, they can borrow instead of [move](#move-keyword).

```rust
use std::thread;

fn main() {
    let v = vec![1, 2, 3];
    thread::scope(|s| {
        s.spawn(|| println!("{v:?}"));          // borrows v, no move
        s.spawn(|| println!("{}", v.len()));    // another thread borrows the same v
    });                                         // all threads joined here
}
```

### Mutex

One thread at a time can access the data.  
`lock()` gives a guard, and the lock is released when the guard is dropped.  
By default that is the end of the statement for a temporary guard, or the end of the scope for a guard kept in a variable.  
`Result`: it fails if a thread panicked while holding the lock.

```rust
use std::sync::Mutex;
use std::thread;

fn increment(m: &Mutex<i32>) {
    let mut guard = m.lock().unwrap();   // locked, the guard lives until the end of the function
    *guard += 1;                         // modified through the guard
}

fn main() {
    let m = Mutex::new(0);
    thread::scope(|s| {                  // scope: threads borrow m
        for _ in 0..4 {
            s.spawn(|| increment(&m));
        }
    });
    println!("{}", m.lock().unwrap());   // 4, no update lost
}
```

### Guard

The guard (`MutexGuard`) holds the lock while it lives.  
To "unlock" use [`drop(guard)`](#drop-function) releasing it early.

```rust
use std::sync::Mutex;
use std::thread;
use std::time::Duration;

fn increment_then_work(m: &Mutex<i32>) {
    let mut guard = m.lock().unwrap();       // lock held
    *guard += 1;
    drop(guard);                             // released before the slow work
    thread::sleep(Duration::from_secs(2));   // the others can lock meanwhile
}

fn main() {
    let m = Mutex::new(0);
    thread::scope(|s| {
        for _ in 0..3 {
            s.spawn(|| increment_then_work(&m));
        }
    });                                      // ~2 seconds total, ~6 without the drop
    println!("{}", m.lock().unwrap());       // 3
}
```

### Arc

Atomically Reference Counted: shared ownership between threads, with an atomic reference count.

```rust
use std::sync::Arc;
use std::thread;

fn main() {
    let a = Arc::new(vec![1, 2, 3]);
    let b = Arc::clone(&a);                              // another owner of the same data
    let h = thread::spawn(move || println!("{b:?}"));    // b is moved into the thread
    h.join().unwrap();
    println!("{a:?}");                                   // a is still valid
}
```

Why it's needed: `spawn` can't borrow, so the data has to be moved into the thread. A move gives it to one thread only.

```rust
use std::thread;

fn main() {
    let v = vec![1, 2, 3];
    thread::spawn(move || println!("{v:?}"));      // v is moved into the first thread
    // thread::spawn(move || println!("{v:?}"));   // error: use of moved value: `v`
}
```

With `Arc`, each thread gets its own clone, and all of them point to the same data.

```rust
use std::sync::Arc;
use std::thread;

fn main() {
    let v = Arc::new(vec![1, 2, 3]);
    let mut handles = Vec::new();
    for i in 0..3 {
        let v = Arc::clone(&v);                    // one clone per thread, same data
        handles.push(thread::spawn(move || println!("thread {i}: {v:?}")));
    }
    for h in handles {
        h.join().unwrap();
    }
}
```

### Arc and Mutex

Shared mutable state: `Arc` shares it, `Mutex` guards it.

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0));
    let mut handles = Vec::new();
    for _ in 0..4 {
        let c = Arc::clone(&counter);                    // one clone per thread
        handles.push(thread::spawn(move || {
            *c.lock().unwrap() += 1;
        }));
    }
    for h in handles {                                   // waits for all threads to finish
        h.join().unwrap();
    }
    println!("{}", counter.lock().unwrap());             // 4
}
```

`thread::scope` doesn't need the `Arc`.  
The compiler doesn't check the data, it checks how long each thread can live compared to the data.  
A spawned thread may outlive the data, so it has to own it, and `Arc` is how several threads own the same data.  
A scope ends all its threads before it returns, so they can't outlive the data and can borrow the `Mutex` directly.

```rust
use std::sync::Mutex;
use std::thread;

fn main() {
    let counter = Mutex::new(0);
    thread::scope(|s| {
        for _ in 0..4 {
            s.spawn(|| *counter.lock().unwrap() += 1);   // borrows counter, no Arc and no clone
        }
    });                                                  // all threads joined here, no handles
    println!("{}", counter.lock().unwrap());             // 4
}
```

### Send and Sync

Marker traits the compiler checks to keep threads safe.  
`Send`: ownership of the value can move to another thread.  
`Sync`: a reference to the value can be shared between threads.  
They're implemented automatically. `Rc` has neither, so the compiler rejects it.

```rust
use std::rc::Rc;
use std::thread;

fn main() {
    let r = Rc::new(1);
    thread::spawn(move || println!("{r}"));   // error: `Rc` cannot be sent between threads safely
}
```

## Use case

CPU-bound work: sum a large range.  
Split it in two halves, one thread each, then add the partial results.

```rust
use std::thread;

fn main() {
    let data: Vec<u64> = (1..=1_000_000).collect();
    let mid = data.len() / 2;

    let total: u64 = thread::scope(|s| {
        let a = s.spawn(|| data[..mid].iter().sum::<u64>());   // first half
        let b = s.spawn(|| data[mid..].iter().sum::<u64>());   // second half
        a.join().unwrap() + b.join().unwrap()                  // wait, then combine
    });

    println!("{total}");   // 500000500000
}
```
