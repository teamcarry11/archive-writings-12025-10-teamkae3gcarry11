# 🌊⚒️ graincarry - Steel Library for Rust Borrow Checker Concepts

**grainorder**: xzvnsl (graincarry steel library - newest!)  
**date**: 2025-10-31 13:30 PDT  
**team**: teamkae3gcarry11  
**module**: graincarry

---

## Overview

**graincarry** is a Steel Lisp library that teaches Rust borrow checker concepts through closer-to-bare-metal abstractions, using Glow G2 Saturn mode voice.

**Why this library?** Steel runs on Rust, so understanding Rust's ownership model helps you understand Steel's behavior and limitations. "Carry" = Rust's ownership/borrowing system. Values are "carried forward" through ownership, borrowed temporarily, or moved permanently.

---

## Concepts Covered

### 1. Ownership: Who Owns What?

Each value has exactly one owner. When owner goes out of scope, value is dropped. No dangling pointers, no use-after-free.

**In Rust:**
```rust
let x = String::from("hello");  // x owns the string
let y = x;                        // ownership MOVED to y
println!("{}", x);              // ERROR: x no longer owns
```

**Why?** Prevent double-free, use-after-free, data races. Steel respects this: values move, don't copy.

---

### 2. Borrowing: Temporary Access

Sometimes you need temporary access without ownership. `&T` = immutable borrow, `&mut T` = mutable borrow.

**Rules:** Multiple immutable borrows OK, OR one mutable borrow, not both.

**In Rust:**
```rust
let x = String::from("hello");
let y = &x;                       // y borrows x
let z = &x;                       // z also borrows x
println!("{}", x);             // OK: x still owns
```

**Why?** Prevent data races. Only one writer OR many readers. Steel functions borrow by default - efficient, safe.

---

### 3. Lifetimes: How Long Does It Live?

Rust needs to know when borrowed references are valid. Lifetime `'a` means "this reference lives at least as long as `'a`". Compiler enforces: references can't outlive what they reference.

**In Rust:**
```rust
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}
```

**Why?** Prevent dangling references. Compiler enforces this. Steel: Lifetime checking happens in Rust, invisible to us. We get safety without explicit lifetime annotations.

---

### 4. Move Semantics: Transferring Ownership

Copying is expensive. Moving is cheap. Rust: Values move by default. Copy only if type implements `Copy` trait.

**In Rust:**
```rust
let x = String::from("hello");  // heap-allocated
let y = x;                        // MOVES, doesn't copy
// x is no longer valid here
```

**Why?** Performance. Moving is cheap (just pointer copy). Copying heap data is expensive. Rust avoids it by default. Steel: Same semantics. Move by default, copy only when cheap.

---

### 5. Reference Counting: Shared Ownership

Sometimes you need shared ownership. `Rc` = Reference Counted (single-threaded). `Arc` = Atomically Reference Counted (multi-threaded).

**Tradeoff:** Reference counting overhead, but flexible.

**In Rust:**
```rust
use std::rc::Rc;
let x = Rc::new(String::from("hello"));
let y = Rc::clone(&x);             // shared ownership
let z = Rc::clone(&x);             // shared ownership
// all three point to same data
```

**Why?** Sometimes you need multiple owners. Steel: May use Rc/Arc internally. We get benefits without explicitly managing reference counts.

---

### 6. Unsafe Rust: Breaking the Rules

Sometimes you need to break Rust's rules. `unsafe { }` = "I promise this is safe, compiler trusts me". Used for: FFI, raw pointers, memory layout, inline assembly.

**Cost:** You promise safety. Compiler doesn't check.

**In Rust:**
```rust
unsafe {
    let raw_ptr = 0x1234 as *const i32;
    let value = *raw_ptr;              // dereference
}
```

**Why?** FFI, performance, system programming. Steel: May use unsafe internally for performance. We get safety guarantees through Rust's abstraction.

---

### 7. Memory Layout: Stack vs Heap

**Stack (fast, fixed size):**
- `let x = 5;` - i32 on stack
- `let y = [1, 2, 3];` - array on stack

**Heap (slower, dynamic size):**
- `let x = String::from("hello");` - heap-allocated
- `let y = Vec::new();` - heap-allocated

**Why?** Stack is fast but limited. Heap is flexible but slower. Rust chooses automatically based on type. Steel: Same model. Small values on stack, large on heap. Understanding layout helps optimize performance.

---

## Usage

```bash
# Show all concepts
steel graincarry.scm

# Show specific concept
steel graincarry.scm ownership
steel graincarry.scm borrowing
steel graincarry.scm lifetimes
steel graincarry.scm move
steel graincarry.scm rc
steel graincarry.scm unsafe
steel graincarry.scm memory
```

---

## Glow G2 Saturn Mode

**Voice:** Direct, matter-of-fact, acknowledging constraints without surrender.

**Why this voice?** Rust's ownership model has constraints. Understanding them helps you work with them, not against them. Persistence despite recognition of constraints. Dark humor as survival mechanism.

---

## Why This Matters

- **Steel runs on Rust** - understanding Rust helps understand Steel
- **Ownership model affects** how Steel functions work
- **Performance characteristics** come from Rust's memory model
- **Understanding constraints** helps write better code

---

**🌊⚒️ Carrying forward Rust knowledge through Steel.**

