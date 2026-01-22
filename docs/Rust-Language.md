# Rust Programming Language (Std Library)

The Rust programming language comes with a standard library that provides essential abstractions and functionalities for the broader Rust ecosystem. This document is split into multiple sections, each covering different aspects of Rust's primitives and standard library features.

## Standard Modules (`std::*`)

In Rust, a module is a way to organize code into namespaces; making it easier to manage, reuse and control visibility. The standard library (`std`) contains many built-in modules that provide various functionalities. Below is a list of some of the most commonly used standard modules:

- **alloc**: Memory allocation utilities.

- **any**: Utilities for dynamic typing or type reflection.

- **arch**: Architecture-specific functionalities.SIMD and vendor intrinsics.

- **array**: Utilities for the array primitive type.

- **ascii**: Operations on ASCII strings and characters.

- **backtrace**: Support for capturing a stack backtrace of an OS thread.

- **borrow**: A module for working with borrowed data.

- **boxed**: The `Box<T>` type for heap allocation.

- **cell**: Shared mutable memory locations.

- **char**: Utilities for the char primitive type.

- **clone**: The Clone trait for types that cannot be implicitly copied.

- **cmp**: Utilities for comparing and ordering values.

- **collections**: Collection types.

- **convert**: Traits for conversions between types.

- **default**: The `Default` trait for types with a default value.

- **env**: Inspection and manipulation of the process's environment.

- **error**: Interfaces for working with Errors.

- **f32** and **f64**: Utilities for the f32 and f64 primitive types.

- **ffi**: Utilities related to FFI bindings.

- **fmt**: Utilities for formatting and printing `String`s.

-**fs**: Filesystem manipulation utilities.

- **future**: Asynchronous programming functionalities.

- **hash**: Generic hasing support.

- **hint**: Hints to compiler that affects how code should be emitted or optimized.

- **i8**,**i16**, **i32**, **i64**, and **i128**: Utilities for signed integer primitive types. Soon to be deprecated in favor of `std::primitive`.

- **io**: Traits, helpers and type definitions for core I/O functionality.

- **isize**: Utilities for the isize primitive type. Soon to be deprecated in favor of `std::primitive`.

- **iter**: Utilities for working with iterators.

- **marker**: Primitive traits and types representing basic properties of types.

- **mem**: Basic functions for dealing with memory.

- **net**: Networking primitives for TCP/UDP communication.

- **num**: Additional functionality for numerics.

- **ops**: Overloadable operators.

- **option**: Optional Values.

- **os**: OS-specific functionality.

- **panic**: Utilities for handling panics.

- **path**: Cross-platform path manipulation.

- **pin**: Types that pin data to a location in memory.

- **prelude**: The Rust prelude

- **primitive**: This module re-exports all primitive types.

- **process**: A module for working with processes.

- **ptr**: Manually manage memory through raw pointers.

- **rc**: Single-threaded reference-counting pointers. 'RC' stands for 'Reference Counted'.

- **result**: Error handling with the `Result` type.

- **slice**: Utilities for the slice primitive type.

- **str**: Utilities for the `str` primitive type.

- **sync**: Synchronization primitives for multi-threaded programming.

- **task**: Types and Traits for working with asynchronous tasks.

- **thread**: A module for working with threads.

- **time**: Time-related functionalities.

- **u8**, **u16**, **u32**, **u64**, and **u128**: Utilities for unsigned integer primitive types. Soon to be deprecated in favor of `std::primitive`.

- **usize**: Utilities for the usize primitive type. Soon to be deprecated in favor of `std::primitive`.

- **vec**: A contiguous growable array type with heap-allocated contents, `Vec<T>`.

The following are experimental:

- **assert_matches**: Unstable module containing the unstable `assert_matches!` macro.

- **async_iter**: Unstable module for asynchronous iterators.

- **autodiff**: Unstable module for automatic differentiation.

- **bstr**: Unstable module for byte strings.

- **f16** and **f128**: Utilities for 16-bit and 128-bit floating point primitive types. This is unstable.

- **from**: Unstable module for the `From` trait.

- **intrinsics**: Compiler intrinsics.

- **pat**: Helper module for exporting the `pattern_type` macro.

- **random**: Random value generation.

- **range**: Experimental replacement range types.

- **simd**: Experimental module for SIMD types and operations.

- **unsafe_binder**: Operators used to tuen types into unsafe binders and back.

## Primitive Types

- **array**: A fixed-size array, denoted `[T; N]`, for the element type `T`, and the non-negative compile-time constant size, `N`.

- **bool**: a boolean type

- **char**:  a character type

- **f32** and **f64**: 32-bit and 64-bit floating point types, respectively.

- **fn**: a function pointer type

- **i8**,**i16**, **i32**, **i64**, and **i128**: signed integer types of various sizes.

- **isize**: The pointer-sized signed integer type.

- **pointer**: Raw, unsafe pointers. `*const T`, and `*mut T`.

- **reference**: Safe references. `&T`, and `&mut T`.

- **slice**: A dynamically-sized view into a contiguous sequence, `[T]`.

- **str**: String slice type.

- **tuple**: A finite heterogeneous sequence, `(T, U, ...)`.

- **u8**, **u16**, **u32**, **u64**, and **u128**: unsigned integer types of various sizes.

- **usize**: The pointer-sized unsigned integer type.

The following are experimental primitive types that are not yet stable:

- **f16**: The 16-bit floating point type.

- **f128**: The 128-bit floating point type.

- **never**: The never type, `!`, represents a computation that never resolves to a value.

## Standard Macros

- **assert**: Asserts that a boolean expression is true at runtime.

- **assert_eq**: Asserts that two expressions are equal to each other (using `PartialEq`).

- **assert_ne**: Asserts that two expressions are not equal to each other (using `PartialEq`).

- **cfg**: Evaluates boolean combinations of configuration flags at compile-time.

- **column**: Expands to the column number at which it was invoked.

- **compile_error**: Causes compilation to fail with the given error message when encountered.

- **concat**: Concatenates literals into a static string slice.

- **dbg**: Prints and returns the value of a given expression for quick and dirty debugging.

- **debug_assert**: Asserts that a boolean expression is true at runtime in non-optimized builds.

- **debug_assert_eq**: Asserts that two expressions are equal to each other in non-optimized builds.

- **debug_assert_ne**: Asserts that two expressions are not equal to each other in non-optimized builds.

- **env**: Inspects an environment variable at compile-time.

- **eprint**: Prints to the standard error output.

- **eprintln**: Prints to the standard error output, appending a newline.

- **file**: Expands to the file name in which it was invoked.

- **format**: Creates a `String` using interpolation of runtime expressions.

- **format_args**: Constructs parameters for the other string-formatting macros.

- **include**: Parses a file as an expression or an item according to the context.

- **include_bytes**: Includes a file as a reference to a byte array.

- **include_str**: Inclides a UTF-8 encodede file as a string.

- **is_x86_feature_detected**: A macro to test at runtime whether a CPU feature is available on x86/x86_64 platforms.

- **line**: Expands to the line number on which it was invoked.

- **matches**: Returns whether the given expression matches the provided pattern.

- **module_path**: Expands to a string that represents the current module path.

- **option_env**: Optionally inspects an environment variable at compile-time.

- **panic**: Panics the current thread.

- **print**: Prints to the standard output.

- **println**: Prints to the standard output, appending a newline.

- **stringify**: Stringifies its arguments.

- **thread_local**: Declares a new thread local storage key of type `std::thread::LocalKey`.

- **todo**: Indicates unimplemented code.

- **try (deprecated)**: Tries to extract the success value of a `Result` or returns the error value early.

- **unimplemented**: Indicates unimplemented code.

- **unreachable**: Indicates code that should never be reached.

- **vec**: Creates a `Vec` containing the arguments.

- **write**: Writes formatted data into a buffer.

- **writeln**: Writes formatted data into a buffer, with a new line appended.

The following are experimental macros that are not yet stable:

- **cfg_select**:Selects code at compile-time based on cfg predicates.

- **concat_bytes**: Concatenates literals into a static byte slice.

- **const_format_args**: Same as `format_args!`, but can be used in some const contexts.

- **log_syntax**: Prints passed tokens into the standard output.

- **trace_macros**: Enables or disables tracing functionality used for debugging other macros.

## Language Keywords

- **SelfTy**: The implementing type within a trait or impl block, or the current type within a type definition.

- **as**: Cast between types, rename an import, or qualify paths to associated items.

- **async**: Returns a `Future` instead of blocking the current thread.

- **await**: Suspend execution until the result of a Future is ready.

- **become**: perform a tail-call of a function.

- **break**: exit early from a loop or labelled block.

- **const**: compile-time constants, compile-time blocks, compile-time evaluable functions, and raw pointers.

- **continue**: skip the rest of the current loop iteration and start the next one.

- **crate**: A Rust binary or library.

- **dyn**: A keyword which is used to prefix a trait object type.

- **else** : What expression to evaluate when an if condition evaluates to false.

- **enum**: A type that can be any one of several variants.

- **extern**: Link to or import external code.

- **false**: A value of type bool representing logical false.

- **fn**: A function or function pointer.

- **for**: Iteration with `in`, trait implementation with `impl` or higher-ranked trait bounds with `for<>`.

- **if**: Evaluates a block if a condition holds.

- **impl**: Implementations of functionality for a type, or a type implementing some functionality.

- **in**: Iterate over a series of values with `for`

- **let**: Bind a value to a variable.

- **loop**: Loop indefinitely until explicitly told to stop.

- **match**: Control flow based on pattern matching.

- **mod**: Define a module. Organizes code within a namespace.

- **move**: Campture a closure's environment by value.

- **mut**: A mutable variable binding or reference.

- **pub**: Make an item visible to others.

- **ref**: Bind by reference during pattern matching.

- **return**: Returns a value from a function.

- **self**: The receiver of a method or the current module.

- **static**: A static item is a value which is valid for the entire duration of your program.

- **struct**: A type that is composed of other types.

- **super**: The parent of the current module

- **trait**: A common interface for a group of types.

- **true**: A value of type bool representing logical true.

- **type**: Define an alias for an existing type or associated type.

- **union**: The Rust equivalent of a C union.

- **unsafe**: Code or interfaces whose memory safety cannot be verified by the type system.

- **use**: Import or rename items from other creates or modules, use values under ergonomic clones semantic, or specify precise capturing with `use<..>`

- **where**: Add constraints that must be uphelp to use an item.

- **while**: Loop while a condition holds true.
