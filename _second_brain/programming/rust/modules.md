---
title: Modules
topic: Programming
subtopic: Rust
order: 10.5
---

A module is a named namespace that groups items (functions, structs, other modules).  
Items inside are private by default.

### mod

```rust
mod greetings {
    fn hello() {}   // private, only visible inside `greetings`
}
```

### pub

```rust
mod greetings {
    pub fn hello() {            // pub makes it visible outside
        println!("hello");
    }
}

fn main() {
    greetings::hello();
}
```

### Paths

```rust
mod a {
    pub fn f() {}

    pub mod b {
        pub fn g() {}
    }
}

fn main() {
    a::f();         // relative path
    a::b::g();      // nested
    crate::a::f();  // absolute path, starts at the crate root
}
```

### self and super

```rust
mod a {
    pub fn f() {}

    pub mod b {
        pub fn g() {
            super::f();   // super: the parent module
            self::h();    // self: this module
        }
        fn h() {}
    }
}
```

### Privacy direction

```rust
mod a {
    fn private() {}

    mod b {
        fn child() {
            super::private();   // a child sees its parent's private items
        }
    }
}
// the parent can't see b's private items
```

### use

```rust
mod a {
    pub fn f() {}
}

use a::f;   // brings `f` into scope

fn main() {
    f();
}
```

### use as

```rust
mod a {
    pub fn f() {}
}

use a::f as g;   // renames it locally

fn main() {
    g();
}
```

### Nested use

```rust
mod a {
    pub fn f() {}
    pub fn g() {}
}

use a::{f, g};   // several items from one path

fn main() {
    f();
    g();
}
```

### Glob use

```rust
mod a {
    pub fn f() {}
    pub fn g() {}
}

use a::*;   // every public item

fn main() {
    f();
    g();
}
```

### use super::*

```rust
fn f() {}

mod child {
    use super::*;   // a child doesn't inherit the parent's names, this imports them

    fn g() {
        f();
    }
}
```

### pub use

```rust
mod a {
    pub mod b {
        pub fn f() {}
    }
}

pub use a::b::f;   // re-export: others can call `f` without knowing the path
```

### File modules

```
src/
├── main.rs
└── greetings.rs
```

```rust
// main.rs
mod greetings;   // loads src/greetings.rs

fn main() {
    greetings::hello();
}
```

```rust
// greetings.rs
pub fn hello() {}
```

### mod.rs

`mod.rs` is the entry file of a folder module.  
The folder name is the module name.

```
src/
├── main.rs
└── greetings/
    ├── mod.rs        // the body of `greetings`
    └── english.rs    // loaded by `mod english;` inside mod.rs
```

```rust
// main.rs
mod greetings;   // loads src/greetings/mod.rs
```

```rust
// greetings/mod.rs
pub mod english;   // loads src/greetings/english.rs
```

### Folder module without mod.rs

Same as `mod.rs`, but the entry file sits next to the folder and carries its name.  
Preferred, since many files named `mod.rs` are hard to tell apart in an editor.

```
src/
├── main.rs
├── greetings.rs      // the body of `greetings`
└── greetings/
    └── english.rs    // loaded by `mod english;` inside greetings.rs
```

```rust
// main.rs
mod greetings;   // loads src/greetings.rs
```

```rust
// greetings.rs
pub mod english;   // loads src/greetings/english.rs
```

Using both layouts for the same module is a compile error.
