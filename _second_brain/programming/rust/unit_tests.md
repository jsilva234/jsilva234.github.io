---
title: Unit Tests
topic: Programming
subtopic: Rust
order: 25
---

Tests are plain functions marked for `cargo test`.  
A test passes if it returns normally and fails if it panics.  
Each test runs in its own thread.

### #[test]

```rust
fn add(a: i32, b: i32) -> i32 {
    a + b
}

#[test]
fn adds() {
    assert_eq!(add(2, 2), 4);   // no panic = pass
}
```

### cargo test

```
cargo test              // runs every test
cargo test adds         // only tests whose name contains "adds"
cargo test -- --nocapture            // shows println! output of passing tests
cargo test -- --test-threads=1       // runs tests one at a time
cargo test -- --ignored              // runs only #[ignore] tests
```

### assert!

```rust
#[test]
fn is_true() {
    assert!(2 > 1);                          // panics if false
    assert!(2 > 1, "math broke: {}", 2);     // custom message, format! style
}
```

### assert_eq! and assert_ne!

```rust
#[test]
fn compares() {
    assert_eq!(1 + 1, 2);        // panics if left != right, prints both
    assert_ne!(1 + 1, 3);        // panics if left == right
}
```

Both sides need `PartialEq` and `Debug`.

### Test module

```rust
fn add(a: i32, b: i32) -> i32 {
    a + b
}

#[cfg(test)]                // compiled only under cargo test
mod tests {
    use super::*;           // brings the parent's items into scope

    #[test]
    fn adds() {
        assert_eq!(add(2, 2), 4);
    }
}
```

### should_panic

```rust
#[test]
#[should_panic]                                  // passes only if it panics
fn panics() {
    panic!("boom");
}

#[test]
#[should_panic(expected = "boom")]               // message must contain "boom"
fn panics_with_message() {
    panic!("boom happened");
}
```

### Result in tests

```rust
#[test]
fn parses() -> Result<(), std::num::ParseIntError> {
    let n: i32 = "5".parse()?;   // `?` works, an Err fails the test
    assert_eq!(n, 5);
    Ok(())
}
```

`#[should_panic]` can't be combined with a `Result` return.

### ignore

```rust
#[test]
#[ignore]                // skipped by default
fn slow() {
    // ...
}
```

### Private functions

```rust
fn secret() -> i32 {
    42
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn tests_private() {
        assert_eq!(secret(), 42);   // a child module can see its parent's private items
    }
}
```

### Integration tests

```
my_crate/
├── src/lib.rs
└── tests/
    └── api.rs        // each file is its own crate
```

```rust
// tests/api.rs
use my_crate::add;     // only the public API is visible

#[test]
fn adds() {
    assert_eq!(add(2, 2), 4);
}
```

No `#[cfg(test)]` needed, `tests/` is only compiled by `cargo test`.  
Binary-only crates (`main.rs`) can't be imported, so put logic in `lib.rs`.
