---
title: Free memory
topic: Programming
subtopic: Rust
order: 5.5
---

### Drop

When the owner of a value goes out of scope, Rust drops the value: it runs its cleanup code and frees it.  
It happens automatically, at the end of the scope.  
A type can define its own cleanup by implementing the `Drop` trait.

```rust
struct Noisy;

impl Drop for Noisy {
    fn drop(&mut self) {
        println!("dropped");             // runs when the value is dropped
    }
}

fn main() {
    let _n = Noisy;
    println!("end of main");             // end of main, then dropped
}
```

### drop function

`drop(x)` gives control to free ("delete") a variable before the end of its scope.  
After that `x` can't be used.

```rust
struct Noisy;

impl Drop for Noisy {
    fn drop(&mut self) {
        println!("dropped");
    }
}

fn main() {
    let n = Noisy;
    drop(n);                             // dropped, right here
    // let m = n;                        // error: use of moved value: `n`
}
```
