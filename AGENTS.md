# Rust Coding Conventions

Rust code in this repository (especially `ipv6-neigh`) follows the conventions below.

## Naming

- Identifiers must be clear, semantically meaningful, and use domain-standard abbreviations and grammatically correct English words. Boolean variables and functions should use positive phrasing.
- Use snake_case for packages, source files, modules, struct fields, union fields, functions, methods, macros, and local variables.
- Use UpperCamelCase for types, traits, enum variants, structs, and unions.
- Use SCREAMING_SNAKE_CASE for statics and constants.
- Use `new` or `with` prefixes for general constructors, and `from` prefixes for conversion constructors.
- Conversion function names must reflect ownership semantics: `as_` for borrow-to-borrow, `to_` for borrow-to-borrow, borrow-to-owned (non-`Copy`), or owned-to-owned (`Copy`), and `into_` for owned-to-owned (non-`Copy`).
- Use short UpperCamelCase names for generic parameters (such as `T`, `U`, `E`, `K`, `V`, `F`, `A`, `R`, `N`, `M`), and lowercase lifetimes such as `'a` and `'b`.

## Formatting and Comments

- Format with the project root `rustfmt.toml`; `max_width = 100`.
- Break lines at structural boundaries such as long argument lists, multi-line imports, and struct definitions. Continuation lines of expressions must start with an operator and be indented by 4 spaces.
- Separate modules, functions, and other logical blocks with blank lines. Use spaces, not tabs, for indentation.
- Add concise, unambiguous, non-redundant comments for functionality and purpose. Update comments when changing code.
- Keep comment language and comment style consistent for the same kind of item within the project.
- Add a `// # Safety` comment inside `unsafe` blocks.
- Document externally used APIs: add `/// # Safety` for `unsafe` functions or traits, `/// # Errors` for functions returning `Result`, and `/// # Panics` for functions that may panic.
- File header comments should ideally include copyright, feature overview, author, creation date, and notes.

## Data Types

- Constants must not use types with interior mutability (such as atomics, `Cell`, `RefCell`, `UnsafeCell`, `Mutex`, `RwLock`, and `OnceLock`).
- Prefer standard library constants for arithmetic (such as `u16::MAX`, `i32::MIN`, and `std::f64::consts::PI`).
- Use boolean variables directly in conditions; avoid `x == true`, `x != false`, and similar expressions.
- Use safe conversions such as `from` and `try_from` for arithmetic conversions. Use `as` only when there is no precision loss and no overflow risk.
- Explicitly declare the type of numeric variables.
- Handle integer overflow with methods prefixed by `checked_`, `saturating_`, `wrapping_`, or `overflowing_`.
- Prefer iterators when traversing slices and arrays. Use `get` for indexed access to avoid out-of-bounds panics; direct `[]` indexing is allowed only when the index is proven in bounds by logic.
- Avoid recursive calls when implementing formatting traits.
- Do not nest smart pointer types with incompatible thread-safety properties or conflicting ownership and interior mutability.

## Expressions and Control Flow

- Prefer combining checks and value extraction, such as `let ... else` or `if let`, instead of checking first and calling `unwrap` later.
- Loops and recursion must have clear, safe exit conditions, and every execution path must terminate or return.
- Parenthesize expressions with multiple operator levels to make evaluation order explicit.

## Functions

- Do not pass large values by copy; pass them by reference.
- Functions with success/failure semantics must return `Result`.
- Add a `#[must_use = "..."]` attribute with a concrete reason to types implementing `Future`, `Iterator`, or other lazy traits, and to other types or functions returning critical information.
- Explicitly specify the ABI when declaring external functions with `extern`.

## Generics and Traits

- Keep comparison semantics consistent when implementing equality, ordering, and hashing traits.
- Traits must have a single responsibility, and each method must implement a single function within that responsibility.
- Default trait implementations must only use the trait's own methods and associated types, supertrait methods and associated types, or standard library methods.
- Add only the supertraits required for a trait's functionality, and add only the trait bounds required by a generic function or type.
- Prefer implementing `From` for type conversions, and use `Into` in generic bounds.

## Error Handling

- Handle `Option` and `Result` explicitly with `match`, `let ... else`, `if let`, `unwrap_or`, or similar.
- Only use `unwrap()` or `expect()` when `None` or `Err` indicates a logic error that makes continuing impossible, and always provide a clear reason. Do not swallow recoverable I/O, configuration, or network errors.

## Modules and Macros

- Import items with module paths or defined aliases; avoid wildcard (`*`) imports. Exceptions are `prelude::*` and commonly used standard library types such as `Arc`, `Rc`, `Cell`, and `HashMap`.
- Keep private identifiers in procedural macros inside an isolated lexical scope.
- Declarative macros must interact with the outside only as needed; pass dynamically adapted identifiers as macro parameters.
- Use absolute paths starting with `::` when a macro references standard library or external crate items.
- Use `#[macro_export]` when a macro is intended for use by other modules. Call same-crate macros with `$crate::macro_name`, and import cross-crate macros with `use crate_name::macro_name`.

## Safety, Concurrency, and Memory

- Use `unsafe` only when safe Rust cannot meet the requirement, and keep `unsafe` blocks as small as possible.
- Mark a function `unsafe` when it performs unsafe operations and does not satisfy their safety preconditions itself. Never introduce `unsafe` merely to bypass compiler checks.
- Do not use `unsafe` to turn an immutable borrow or pointer into a mutable borrow; use proper interior mutability mechanisms such as `UnsafeCell`.
- Do not hide `unsafe` operations behind a safe-looking macro.
- At FFI boundaries, memory must be freed by its creator; validate FFI return values for null pointers and error codes and wrap them safely; manage external resources with RAII; use C-compatible string types; preserve C-compatible memory layout for cross-boundary data; avoid non-reentrant C functions; prefer Rust standard library functions for buffer operations, and validate bounds before using C memory functions.
- Use shared data structures or atomic types for mutable global state; avoid `static mut` and data races.
- Do not implement `Send` or `Sync` for custom types that are not thread-safe.
- Control async scheduling with non-blocking functions: use async APIs for files, networking, and other I/O, and use `spawn_blocking` for synchronous or blocking work.
- Use corresponding atomic types for shared scalar data.
- Validate inputs and return values of memory allocation functions, set reasonable limits, and handle allocation failures.
- Confirm that memory referenced by pointers and addresses is valid; null freed pointers and prevent dangling-pointer use.
- Manage memory with RAII. For sensitive data, use dedicated Rust functions or volatile writes to clear residual memory.
