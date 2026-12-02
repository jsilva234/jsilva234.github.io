---
title: Async
topic: Programming
subtopic: Rust
order: 22
---

### Async (TODO: look into async vs sync)

```rust
// Cargo.toml: tokio = { version = "1", features = ["full"] }

async fn double(n: i32) -> i32 {      // async fn returns a Future, not an i32
    n * 2
}

#[tokio::main]                        // runtime (executor) that drives futures
async fn main() {
    let f = double(1);                // lazy: nothing runs yet
    let a = f.await;                  // .await runs it and gives the i32: 2

    let b = async { 3 };              // async block: an anonymous future
    let (x, y) = tokio::join!(double(4), b);  // run both concurrently: x = 8, y = 3

    println!("{a} {x} {y}");
}
```
