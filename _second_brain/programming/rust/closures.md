---
title: Closures
topic: Programming
subtopic: Rust
order: 24
---

### Closure

Contrary to Python or JS, internal functions don't capture the context they are in and maintain state locally.  
Rust has specific syntax to declare closures.

An anonymous function: `|params| body`.

```rust
fn main() {
    let add = |a, b| a + b;
    println!("{}", add(1, 2));   // 3
}
```

`|a, b|` are the parameters of the closure.

An empty parameter list gives `||`.  
Not the logical OR.

```rust
fn main() {
    let hi = || println!("hi");
    hi();
}
```

### Capture

Uses variables from the surrounding scope, which a `fn` can't.  
Rust picks the lightest capture the body needs:

- a borrow if it only reads
- a mutable borrow if it modifies
- ownership if it consumes the value

```rust
fn main() {
    let n = 10;
    let add_n = |x| x + n;           // borrows n
    println!("{}", add_n(1));        // 11
}
```

```rust
fn main() {
    let mut n = 0;
    let mut inc = || n += 1;         // mutable borrow: the closure must be `mut`
    inc();
    inc();
    println!("{n}");                 // 2
}
```

### move keyword

Forces the closure to take ownership of the captured variables.

```rust
fn main() {
    let random: i32 = 1;               // not used by the closure: not captured
    let s = String::from("hi");
    let f = move || println!("{s}");   // s is moved into the closure
    f();
    // println!("{s}");                // error: s now belongs to the closure
}
```

### As an argument

A function can take a closure as a parameter.

```rust
fn call(f: impl Fn()) {
    f();
}

fn main() {
    call(|| println!("hi"));
}
```

### Reuse

A closure is a value, so it's reused by passing it around or returning it.  
It can't be declared at module level like a `fn`.

```rust
fn apply(f: impl Fn(i32) -> i32) -> i32 {   // takes a closure
    f(1) + f(2)                              // called many times
}

fn make_adder(n: i32) -> impl Fn(i32) -> i32 {   // returns a closure
    move |x| x + n                               // move: n must outlive this function
}

fn main() {
    let add5 = make_adder(5);
    println!("{}", apply(&add5));       // 13
    println!("{}", apply(|x| x * 2));   // 6
}
```
