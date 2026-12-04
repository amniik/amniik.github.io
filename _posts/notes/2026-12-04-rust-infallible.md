---
title: "Infallible Operations and the Never Type in Rust"
categories:
  - Learning Notes
  - Rust
tags: [rust, infallible, never-type, result, error-handling, type-system]
---

# Infallible Operations and the Never Type in Rust

Rust has several concepts related to operations that cannot fail or functions that never return normally.

Some of the most important are:

- `Result<T, E>`
- `Infallible`
- The never type (`!`)
- `unwrap()` and `expect()`
- Infallible conversions using `From` and `Into`
- The `?` operator

Understanding these concepts helps you design better APIs, reason about error handling, and write more reliable systems software.

## 1. What does infallible mean?

An operation is called *infallible* when it cannot fail under its defined contract.

For example, consider converting an `i32` into an `i64`:

```rust
let value: i32 = 42;
let converted: i64 = value.into();
```

Every possible `i32` value can be represented by an `i64`, so this conversion cannot fail.

Now consider converting an `i64` into an `i32`:

```rust
let value: i64 = 100_000;

let converted = i32::try_from(value);
```

This conversion can fail because an `i64` may contain a value outside the range of `i32`.

The distinction is:

```text
i32 -> i64       Infallible conversion
i64 -> i32       Potentially fallible conversion
```

In Rust, the type system provides different traits for these situations.

## 2. From and TryFrom

Rust uses `From` and `Into` for infallible conversions.

```rust
pub trait From<T>: Sized {
    fn from(value: T) -> Self;
}
```

The `From` trait represents a conversion that does not need to report failure.

For example:

```rust
let number: i64 = i64::from(42_i32);
```

`Into` is automatically implemented when the destination type implements `From`:

```rust
let number: i64 = 42_i32.into();
```

For potentially fallible conversions, Rust provides `TryFrom` and `TryInto`:

```rust
pub trait TryFrom<T>: Sized {
    type Error;

    fn try_from(value: T) -> Result<Self, Self::Error>;
}
```

Example:

```rust
fn main() {
    let value: i64 = 100_000;

    let result: Result<i32, _> = i32::try_from(value);

    match result {
        Ok(number) => println!("{number}"),
        Err(error) => println!("Conversion failed: {error}"),
    }
}
```

The important difference is that `TryFrom` explicitly represents the possibility of failure.

| Trait | Meaning | Return type |
|---|---|---|
| `From<T>` | Infallible conversion | `Self` |
| `Into<T>` | Infallible conversion | `T` |
| `TryFrom<T>` | Fallible conversion | `Result<Self, Error>` |
| `TryInto<T>` | Fallible conversion | `Result<T, Error>` |

A useful API-design rule is to implement `From` when a conversion is guaranteed to succeed and `TryFrom` when it can fail.

## 3. The Infallible type

Rust provides a special enum named `Infallible`:

```rust
pub enum Infallible {}
```

Notice that it has no variants.

There is no way to construct a value of this type using safe Rust.

It represents an error that can never occur.

For example:

```rust
use std::convert::Infallible;

fn convert(value: i32) -> Result<i64, Infallible> {
    Ok(value.into())
}
```

The function returns a `Result`, but its error type is `Infallible`.

This means the `Err` case cannot occur through safe code.

You can match on it:

```rust
use std::convert::Infallible;

fn handle_result(result: Result<i64, Infallible>) -> i64 {
    match result {
        Ok(value) => value,
        Err(error) => match error {},
    }
}
```

Why does this compile?

Because `error` has type `Infallible`, and there are no possible variants to match.

The empty match is exhaustive because the compiler knows that the error value cannot exist.

### Why use Infallible instead of removing Result?

Sometimes an API needs to return `Result` even when a particular implementation cannot fail.

For example, a generic trait may require an associated error type:

```rust
use std::convert::Infallible;

trait Processor {
    type Error;

    fn process(&self) -> Result<(), Self::Error>;
}

struct SimpleProcessor;

impl Processor for SimpleProcessor {
    type Error = Infallible;

    fn process(&self) -> Result<(), Self::Error> {
        Ok(())
    }
}
```

The trait supports both fallible and infallible implementations without changing its interface.

This is particularly useful in generic programming.

## 4. The Never type (!)

Rust has a special type called the *never type*:

```rust
!
```

It represents computations that never produce a value.

For example:

```rust
fn terminate() -> ! {
    panic!("Application terminated");
}
```

This function never returns normally.

It either panics or unwinds, depending on the panic strategy.

Another example:

```rust
fn forever() -> ! {
    loop {
        // Keep running forever.
    }
}
```

The function has no reachable normal return point.

### Never type versus unit type

These two types are very different:

```rust
fn do_nothing() {
    println!("Hello");
}
```

The return type of this function is `()`.

It returns normally and produces a unit value.

Compare:

```rust
fn never_returns() -> ! {
    panic!("Never returns");
}
```

The function never produces a return value.

| Type | Meaning |
|---|---|
| `()` | A function returns normally with no meaningful data |
| `!` | A function never returns normally |
| `Infallible` | An uninhabited error type used to represent an impossible error |

## 5. Why is the never type useful?

One important property of `!` is that it can coerce into other types.

Consider:

```rust
fn get_number(condition: bool) -> i32 {
    if condition {
        42
    } else {
        panic!("Invalid condition")
    }
}
```

The `if` expression must produce an `i32`.

The first branch produces an `i32`, while the second branch never returns.

Because `!` can coerce into `i32`, the compiler accepts this expression.

Conceptually:

```text
if condition {
    i32
} else {
    !
}
```

The expression has type `i32`.

This behavior is called *never-type coercion*.

It is useful in:

- `panic!()`
- `loop` expressions that never break
- `return`
- `continue`
- `break` in certain expression contexts
- Functions that terminate the process

## 6. The relationship between Infallible and !

Both types are uninhabited, but they serve different purposes.

`Infallible` is an explicit type commonly used to represent an impossible error.

`!` represents a computation that never produces a value.

For example:

```rust
use std::convert::Infallible;

fn impossible_error() -> Result<i32, Infallible> {
    Ok(42)
}

fn never_returns() -> ! {
    panic!("No return")
}
```

Compare their meanings:

```text
Infallible:
    An error value cannot exist.

!:
    A computation cannot produce a normal result.
```

An important distinction: `Result<T, Infallible>` can successfully produce a `T`. It simply cannot produce an error.

By contrast, a function returning `!` cannot return a `T` or any other value normally.

## 7. Result and the ? operator

Rust uses `Result<T, E>` to represent operations that may succeed or fail.

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

For example:

```rust
use std::fs::File;

fn open_config() -> std::io::Result<File> {
    File::open("/etc/example.conf")
}
```

The function can return either:

- `Ok(File)` if the file is opened successfully.
- `Err(std::io::Error)` if the operation fails.

The `?` operator propagates errors to the caller:

```rust
use std::fs::File;
use std::io;

fn read_config() -> io::Result<File> {
    let file = File::open("/etc/example.conf")?;

    Ok(file)
}
```

Conceptually, `?` checks whether the result is `Ok` or `Err`.

If it is `Ok`, it extracts the value.

If it is `Err`, it returns the error from the current function, converting it when an appropriate conversion exists.

This is useful because each function can handle only the errors it actually needs to handle.

## 8. unwrap() and expect()

Sometimes you know that an operation cannot fail in a particular situation.

Rust provides `unwrap()` and `expect()` to extract a value from a `Result` or `Option`.

```rust
let value = "42".parse::<i32>().unwrap();
```

If parsing succeeds, `unwrap()` returns the value.

If parsing fails, it panics.

`expect()` behaves similarly but allows you to provide a custom panic message:

```rust
let value = "42"
    .parse::<i32>()
    .expect("The value must be a valid integer");
```

However, there is an important distinction:

**Calling `unwrap()` does not make an operation infallible.**

It only tells Rust that you want to panic if the operation fails.

For example:

```rust
let value = "hello".parse::<i32>().unwrap();
```

This compiles, but it panics at runtime.

Use `unwrap()` when failure genuinely indicates a programming bug or an invariant violation, not merely because handling errors is inconvenient.

## 9. Infallible APIs in systems programming

These concepts are particularly useful when designing low-level interfaces.

Consider a function that creates a resource:

```rust
fn create_resource() -> std::io::Result<OwnedFd> {
    // The operating system may fail to allocate a descriptor.
}
```

This operation is fallible because the kernel can reject the request.

Now consider transferring an already-owned descriptor into another Rust type:

```rust
let file: std::fs::File = owned_fd.into();
```

This conversion is infallible because `OwnedFd` already guarantees ownership of a valid descriptor.

This distinction is important:

- Operations that interact with external systems often fail.
- Operations that transform already-valid Rust values can often be infallible.

For example:

| Operation | Usually fallible? |
|---|---|
| Opening a file | Yes |
| Allocating a file descriptor | Yes |
| Reading from a file | Yes |
| Converting `OwnedFd` into `File` | No |
| Converting `i32` into `i64` | No |
| Converting arbitrary `i64` into `i32` | Yes |
| Extracting a value from `Some(value)` | No, if the `Option` is known to be `Some` |

## 10. The unreachable!() Macro

Rust provides the `unreachable!()` macro to indicate that a particular point in a program should never be reached during normal execution.

```rust
unreachable!()
```

If execution reaches this macro, the program panics. It is therefore useful for expressing programmer assumptions and detecting violations of expected program invariants.

For example:

```rust
fn process(value: Option<i32>) -> i32 {
    match value {
        Some(number) => number,
        None => unreachable!("None should never occur here"),
    }
}
```

The `unreachable!()` macro has the never type (`!`) because it never returns normally. This allows it to be used in expressions where another type is expected.

```rust
fn get_value(condition: bool) -> i32 {
    if condition {
        42
    } else {
        unreachable!()
    }
}
```

The expression has type `i32` because the `unreachable!()` branch has type `!`, which can coerce into `i32`.

### unreachable!() vs unreachable_unchecked()

Rust also provides `std::hint::unreachable_unchecked()`.

Although both indicate that execution should never reach a particular location, their behavior is fundamentally different.

| Feature | `unreachable!()` | `unreachable_unchecked()` |
|---|---|---|
| Behavior if reached | Panics | Undefined behavior |
| Safety | Safe | Unsafe |
| Return type | `!` | `!` |
| Primary purpose | Detect violated assumptions | Enable optimizations based on proven invariants |

`unreachable_unchecked()` tells the compiler that execution at that location is impossible. The compiler may optimize the program based on this assumption.

If the assumption is incorrect, the program has undefined behavior. Therefore, it should only be used when the impossibility of reaching that location has been rigorously established.

### unreachable!() vs todo!() vs unimplemented!()

These macros all panic when executed, but communicate different intentions:

- `unreachable!()`: Execution should never reach this point.
- `todo!()`: Implementation is intentionally left for future work.
- `unimplemented!()`: This functionality has not been implemented.

### Important: unreachable!() Is Not a Proof

Using `unreachable!()` does not make a condition impossible. It only expresses the programmer's assumption.

For example:

```rust
fn divide(a: i32, b: i32) -> i32 {
    if b == 0 {
        unreachable!("Division by zero should not happen");
    }

    a / b
}
```

If the caller passes zero, the program panics. The macro does not prevent the caller from providing an invalid value.

Prefer `unreachable!()` only when a preceding check, established invariant, or program structure guarantees that the branch cannot be reached.

**The key distinction is that `!` describes a computation that never returns normally, while `unreachable!()` is a runtime assertion that a particular execution path should never occur.**

## 11. Summary

The most important concepts to remember:

| Concept | Meaning |
|---|---|
| Infallible | An operation cannot fail under its contract |
| `From` | Infallible conversion |
| `TryFrom` | Potentially fallible conversion |
| `Infallible` | An impossible error type |
| `!` | Never type; a computation that never returns normally |
| `Result<T, E>` | Represents success or failure |
| `?` | Propagates an error to the caller |
| `unwrap()` | Extracts a value or panics |
| `expect()` | Extracts a value or panics with a custom message |

The central idea is that Rust uses its type system to communicate whether an operation can fail, whether an error can exist, and whether a computation can return a value.

These distinctions help make APIs more expressive and reduce unnecessary runtime error handling.

## References

- [The Rust Reference: Never type](https://doc.rust-lang.org/reference/types/never.html)
- [std::convert::Infallible](https://doc.rust-lang.org/std/convert/enum.Infallible.html)
- [std::convert::From](https://doc.rust-lang.org/std/convert/trait.From.html)
- [std::convert::TryFrom](https://doc.rust-lang.org/std/convert/trait.TryFrom.html)
- [std::result::Result](https://doc.rust-lang.org/std/result/enum.Result.html)
- [The Rust Book: Error Handling](https://doc.rust-lang.org/book/ch09-00-error-handling.html)
