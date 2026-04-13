# HardCoded

**100% human-written code**

**HardCoded** is an experiment implementing a minimal subset of the *C89/C90 standard library* for Linux in RISC-V assembly, using only *GNU Binutils*.

The project focuses on simplicity, determinism, and full control at the lowest level-without relying on external compilers or runtime abstractions.

Currently includes partial implementations of `stdio`, `stdlib`, `string`, and `unistd`.


## Design Principles

* **No compiler reliance** - assembly and *GNU Binutils* only
* **Deterministic behavior** - no unbounded memory operations
* **Minimal surface area** - only essential functionality
* **Explicit control** - no hidden runtime abstractions


## Implemented functions (C89/C90 + POSIX subset)

```
lib/
|-- stdio
|   |-- fputc
|   |-- fputs
|   |-- printf (under development)
|   |-- putc
|   |-- putchar
|   `-- puts
|-- stdlib
|   `-- exit
|-- string
|   |-- strcmp
|   `-- strlen_bounded (fixed maximum scan length enforced at assembly time)
`-- unistd
    |-- constants
    `-- getopt
```


## Examples and Utilities

The project includes standalone programs built on top of the library, demonstrating practical usage in real scenarios.

### POSIX `echo`

A fully functional implementation of the `echo` utility, written entirely in RISC-V assembly.

> This serves as a proof-of-concept that non-trivial userland utilities can be built directly on top of a minimal assembly-based libc.

* Argument parsing implemented from scratch
* Compatible with POSIX-style behavior
* Built using only the internal library and *GNU Binutils*

```
examples/echo/
|-- Makefile
`-- src/
    |-- main.s
    |-- parse_args.s
    `-- program.s
```

Includes test coverage:

```
tests/test_echo.sh
```
