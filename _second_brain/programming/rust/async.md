---
title: Async
topic: Programming
subtopic: Rust
order: 22
---

### async fn

Contrary to Python, there's no coroutine object.  
The `async` body compiles to a state machine that implements `Future`.  
Its only method is `poll`, called by the executor: `Ready(value)` or `Pending`.

```rust
trait Future {
    type Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context) -> Poll<Self::Output>;
}

enum Poll<T> { Ready(T), Pending }
```

### Runtime

`std` has `Future` but no executor, so a runtime (tokio) must drive the futures.

```rust
// Cargo.toml: tokio = { version = "1", features = ["full"] }

#[tokio::main]   // starts the executor and runs main on it
async fn main() {}
```

### .await

Drives a future to its value.  
Pauses the current task, so the executor can run others.

```rust
async fn double(n: i32) -> i32 { n * 2 }

#[tokio::main]
async fn main() {
    let a = double(1).await;   // 2
}
```

ATTENTION: `.await` is not a method or property. It's a language keyword.  
It's postfix, written like a field access, but it's syntax, not a method.  
Unlike JS/Python, where `await` comes first.  
It allows chains left to right with `?` and method calls.

```rust
async fn num() -> Result<i32, String> { Ok(4) }

#[tokio::main]
async fn main() -> Result<(), String> {
    let n = num().await?.pow(2);   // .await, then ?, then a method: 16
    Ok(())
}
```

### async block

An anonymous future, lazy like an `async fn` call.

```rust
#[tokio::main]
async fn main() {
    let b = async { 3 };   // async block, a future that yields 3
    let x = b.await;       // 3
}
```

### join!

Runs futures concurrently, waits for all.  
Only concurrent if they release: a blocking call holds the executor.

```rust
use std::time::Duration;

async fn releases() {
    tokio::time::sleep(Duration::from_secs(1)).await;   // releases: others run
}

async fn blocks() {
    std::thread::sleep(Duration::from_secs(1));         // blocks: nothing else runs
}

#[tokio::main]
async fn main() {
    tokio::join!(releases(), releases());   // ~1s
    tokio::join!(blocks(), blocks());       // ~2s
}
```

### Async usage examples

```rust
use std::time::Duration;
use tokio::sync::mpsc;
use tokio::time::{sleep, timeout};

async fn double(n: i32) -> i32 { n * 2 }

#[tokio::main]
async fn main() {
    // spawn: run as its own task, await the handle for the result
    let h = tokio::spawn(double(4));
    let x = h.await.unwrap();   // 8

    // channel: send between tasks, recv releases until a value arrives
    let (tx, mut rx) = mpsc::channel(8);
    tokio::spawn(async move { tx.send(x).await.unwrap(); });
    let y = rx.recv().await.unwrap();   // 8

    // timeout: give up on a future after a duration
    let r = timeout(Duration::from_secs(1), sleep(Duration::from_secs(5))).await;
    println!("{}", r.is_err());   // true

    // select!: first future to finish wins, the rest are dropped
    tokio::select! {
        _ = sleep(Duration::from_secs(1)) => println!("fast"),   // wins
        _ = sleep(Duration::from_secs(2)) => println!("slow"),   // dropped
    }

    println!("{y}");   // 8
}
```
