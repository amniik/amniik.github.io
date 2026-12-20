---
title: "The C Compilation Process"
categories:
  - Learning Notes
  - Miscellaneous
tags: [C, Compilation, Compiler, Assembler, Linker, ELF, GCC]
---

## 1. Introduction

C is a compiled programming language. Unlike interpreted languages, C source code is not executed directly by the CPU. It must first be transformed into machine instructions that the target processor can understand.

This transformation happens through a sequence of stages known as the **C compilation process**:

1. Preprocessing
2. Compilation
3. Assembly
4. Linking

Each stage transforms the input into a different representation, gradually moving from human-readable source code toward an executable binary.

## 2. Overview of the Compilation Pipeline

Consider a simple C program:

```c
#include <stdio.h>

#define MESSAGE "Hello, World!"

int main(void)
{
    printf("%s\n", MESSAGE);
    return 0;
}
```

The compilation pipeline looks like this:

```text
              main.c
                |
                v
        +----------------+
        | Preprocessing  |
        +----------------+
                |
                v
              main.i
                |
                v
        +----------------+
        |   Compilation  |
        +----------------+
                |
                v
              main.s
                |
                v
        +----------------+
        |    Assembly    |
        +----------------+
                |
                v
              main.o
                |
                v
        +----------------+
        |    Linking     |
        +----------------+
                |
                v
             Executable
```

GCC and Clang provide compiler drivers that orchestrate these stages.

For example:

```bash
gcc main.c -o main
```

This single command performs the entire pipeline.

## 3. Preprocessing

The preprocessor processes directives beginning with `#` before the actual compilation starts.

Its primary responsibilities include:

- Header file inclusion.
- Macro expansion.
- Conditional compilation.
- Removal of comments.
- Processing other preprocessing directives.

### 3.1 Header File Inclusion

Consider:

```c
#include <stdio.h>
```

The preprocessor locates the requested header and inserts its contents into the translation unit.

Conceptually, this makes declarations such as the following available:

```c
int printf(const char *restrict format, ...);
```

The actual header contains many additional declarations and platform-specific definitions.

An important distinction is that including `stdio.h` does not copy the implementation of `printf()` into the source code. It provides the declaration needed by the compiler to understand calls to that function.

### 3.2 Macro Expansion

Consider:

```c
#define BUFFER_SIZE 1024

int buffer[BUFFER_SIZE];
```

The preprocessor replaces occurrences of `BUFFER_SIZE` with its replacement text:

```c
int buffer[1024];
```

Function-like macros work similarly:

```c
#define SQUARE(x) ((x) * (x))

int result = SQUARE(5);
```

After preprocessing:

```c
int result = ((5) * (5));
```

### 3.3 Conditional Compilation

Conditional directives allow different source code to be included depending on compile-time conditions.

```c
#ifdef DEBUG
    printf("Debug mode\n");
#else
    printf("Release mode\n");
#endif
```

For example:

```bash
gcc -DDEBUG main.c -o main
```

The `-DDEBUG` option defines the `DEBUG` macro, so the debug branch is included.

### 3.4 Inspecting Preprocessor Output

You can execute only the preprocessing stage using:

```bash
gcc -E main.c -o main.i
```

The generated `main.i` file contains the preprocessed C source.

```bash
less main.i
```

Notice that it will generally be much larger than the original source because header contents have been expanded.

## 4. Compilation

The compilation stage transforms preprocessed C source code into assembly language.

This stage performs most of the language-level analysis and code generation.

Typical responsibilities include:

- Lexical analysis.
- Syntax analysis.
- Semantic analysis and type checking.
- Intermediate representation (IR) generation.
- Code optimization.
- Machine-specific code generation.

### 4.1 Lexical Analysis

The compiler converts source characters into tokens.

For example:

```c
int result = 10 + 20;
```

Can be represented as:

```text
KEYWORD(int)
IDENTIFIER(result)
OPERATOR(=)
INTEGER(10)
OPERATOR(+)
INTEGER(20)
SEMICOLON
```

### 4.2 Syntax Analysis

The parser checks whether the tokens follow the grammar of C.

It builds an internal representation, commonly an Abstract Syntax Tree (AST).

For example:

```c
int result = 10 + 20;
```

Conceptually, the syntax tree represents a declaration containing an initialization expression with an addition operation.

### 4.3 Semantic Analysis

The compiler checks whether the program makes sense according to C language rules.

For example:

```c
int number = "hello";
```

This produces a diagnostic because the types are incompatible.

Other checks include:

- Type compatibility.
- Variable declarations.
- Function argument types.
- Scope and identifier resolution.
- Return type consistency.

### 4.4 Intermediate Representation

Modern compilers generally do not translate C directly into machine instructions.

Instead, they transform source code into one or more intermediate representations.

An IR provides a representation that is easier to analyze and optimize independently of the source language and target architecture.

For example, LLVM uses LLVM IR, while GCC uses its own intermediate representations, including GIMPLE and RTL.

Conceptually, this C function:

```c
int add(int a, int b)
{
    return a + b;
}
```

Could be represented in a simplified LLVM IR form as:

```llvm
define i32 @add(i32 %a, i32 %b) {
    %result = add i32 %a, %b
    ret i32 %result
}
```

### 4.5 Optimization

The compiler can optimize the IR to generate more efficient machine code.

Consider:

```c
int calculate(void)
{
    int a = 10;
    int b = 20;
    return a + b;
}
```

An optimizing compiler may simplify this to:

```c
int calculate(void)
{
    return 30;
}
```

This is an example of constant folding.

Other common optimizations include:

- Dead code elimination.
- Function inlining.
- Loop optimization.
- Constant propagation.
- Common subexpression elimination.
- Register allocation.

Optimization levels can be controlled through compiler options:

```bash
gcc -O0 main.c -o main
gcc -O1 main.c -o main
gcc -O2 main.c -o main
gcc -O3 main.c -o main
```

### 4.6 Machine Code Generation

Finally, the compiler generates assembly instructions for the target architecture.

For example, on x86-64, a simple function might generate assembly resembling:

```asm
add:
    lea eax, [rdi + rsi]
    ret
```

The actual instructions depend on the target architecture, ABI, compiler, and optimization level.

### 4.7 Inspecting Compilation Output

You can execute only the compilation stage:

```bash
gcc -S main.c -o main.s
```

This generates an assembly source file without assembling it.

The generated assembly is architecture-specific. For example, x86-64 and ARM64 produce different assembly instructions for the same C program.

## 5. Assembly

The assembler transforms assembly language into machine code.

Assembly is a human-readable representation of machine instructions. The assembler converts those instructions into their corresponding binary encodings.

For example:

```asm
mov eax, 10
add eax, 20
ret
```

The assembler translates these instructions into machine code understood by the processor.

### 5.1 Object Files

The output of assembly is generally an object file.

```bash
gcc -c main.c -o main.o
```

The `-c` option tells GCC to stop after producing the object file.

On Linux, GCC commonly generates ELF relocatable object files.

You can inspect the file:

```bash
file main.o
```

Example output:

```text
main.o: ELF 64-bit LSB relocatable, x86-64
```

An object file contains more than machine instructions.

Its important components include:

| Component | Purpose |
|---|---|
| `.text` | Executable machine instructions |
| `.data` | Initialized global and static variables |
| `.bss` | Uninitialized global and static variables |
| `.rodata` | Read-only data, such as string literals |
| `.symtab` | Symbol table |
| `.strtab` | String table |
| Relocation sections | Information needed to resolve addresses |
| Debug sections | Optional debugging information |

You can inspect object file sections using:

```bash
readelf -S main.o
```

And inspect its symbols:

```bash
nm main.o
```

### 5.2 Why Do We Need Object Files?

A large C application is usually divided into multiple source files.

Consider:

```text
project/
├── main.c
├── math.c
└── math.h
```

`math.h`:

```c
int add(int a, int b);
```

`math.c`:

```c
int add(int a, int b)
{
    return a + b;
}
```

`main.c`:

```c
#include <stdio.h>
#include "math.h"

int main(void)
{
    printf("%d\n", add(10, 20));
    return 0;
}
```

Each C source file can be compiled independently:

```bash
gcc -c main.c -o main.o
gcc -c math.c -o math.o
```

At this point, `main.o` contains a reference to `add()`, but its actual implementation is in `math.o`.

The assembler does not need to know where the implementation will eventually reside. It leaves relocation information for the linker.

This separation allows individual source files to be compiled independently and reused.

## 6. Linking

The linker combines object files and libraries into a final executable or shared library.

Its primary responsibilities include:

1. Symbol resolution.
2. Relocation.
3. Combining sections.
4. Producing the final binary.

### 6.1 Symbol Resolution

A symbol represents a named entity such as a function or global variable.

For example:

```c
int add(int a, int b);
```

The declaration tells the compiler that a function named `add` exists.

However, its implementation is located in another object file.

When compiling `main.c`, the compiler can generate a call to `add` without knowing its final address.

The object file records an undefined reference to the symbol.

You can inspect it:

```bash
nm main.o
```

You might see:

```text
                 U add
                 U printf
0000000000000000 T main
```

The letters indicate symbol types:

- `U`: Undefined symbol.
- `T`: Symbol defined in the text section.
- `D`: Symbol in initialized data.
- `B`: Symbol in uninitialized data.

The linker searches the supplied object files and libraries to find definitions for unresolved symbols.

### 6.2 Relocation

When the compiler generates object files, it generally cannot know the final memory addresses of functions and variables.

The linker determines where sections and symbols will be placed and updates references accordingly.

This process is called relocation.

For example, imagine `main.o` contains a call to `add()`.

The machine instruction needs to reference the final location of `add`, but that address is not known during compilation.

The object file contains a relocation entry describing where and how the reference must be updated.

The linker resolves the symbol and applies the required address adjustment.

### 6.3 Static Linking

With static linking, the required library code is incorporated into the executable.

For example:

```bash
gcc -static main.c math.c -o app
```

The executable contains the required linked library code, subject to the availability of static libraries.

Characteristics:

- Larger executable files.
- Library code is included in the executable.
- No runtime dependency on those linked shared-library versions.
- Updating a library generally requires rebuilding the executable to incorporate the new version.

### 6.4 Dynamic Linking

With dynamic linking, the executable contains references to shared libraries rather than incorporating all their implementation code.

For example:

```bash
gcc main.c math.c -o app
```

On a typical Linux system, standard libraries such as glibc are dynamically linked by default.

You can inspect the dynamic dependencies:

```bash
ldd app
```

Example:

```text
linux-vdso.so.1
libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6
/lib64/ld-linux-x86-64.so.2
```

The executable contains information identifying its required shared libraries and the dynamic loader responsible for loading them.

At runtime, the dynamic loader:

1. Locates required shared libraries.
2. Maps them into the process address space.
3. Performs necessary dynamic relocations.
4. Resolves symbols as required.
5. Transfers control to the program's startup code.

This enables multiple processes to share the same library code in physical memory.

### 6.5 Inspecting the Linked Executable

Useful commands include:

```bash
file app
readelf -h app
readelf -S app
readelf -l app
readelf -d app
nm app
```

Each command reveals a different aspect of the executable.

## 7. Putting Everything Together

Let's compile our multi-file project manually, one stage at a time.

**Step 1: Preprocessing**

```bash
gcc -E main.c -o main.i
gcc -E math.c -o math.i
```

**Step 2: Compilation**

```bash
gcc -S main.i -o main.s
gcc -S math.i -o math.s
```

**Step 3: Assembly**

```bash
gcc -c main.s -o main.o
gcc -c math.s -o math.o
```

**Step 4: Linking**

```bash
gcc main.o math.o -o app
```

**Step 5: Execution**

```bash
./app
```

Output:

```text
30
```

The same process can be performed automatically by the GCC driver:

```bash
gcc main.c math.c -o app
```

## 8. Compiler vs Assembler vs Linker

These three tools have different responsibilities.

| Tool | Input | Output | Responsibility |
|---|---|---|---|
| Compiler | C source | Assembly | Translate and optimize source code |
| Assembler | Assembly | Object file | Encode machine instructions |
| Linker | Object files and libraries | Executable or shared library | Resolve symbols and relocate references |

Some commonly used tools:

| Tool | Description |
|---|---|
| GCC | Compiler collection and driver |
| Clang | LLVM-based compiler frontend and driver |
| GNU `as` | GNU assembler |
| GNU `ld` | GNU linker |
| `ar` | Static library archive utility |
| `nm` | Symbol table inspection |
| `readelf` | ELF inspection |
| `objdump` | Object file disassembly and inspection |

## 9. Compiler Driver vs Compiler

When executing:

```bash
gcc main.c -o app
```

You are invoking GCC's driver, not just the C compiler frontend.

The driver orchestrates the entire compilation pipeline, invoking the appropriate tools.

You can see the commands executed internally:

```bash
gcc -v main.c -o app
```

Or print the commands without executing them:

```bash
gcc -### main.c -o app
```

A typical GCC toolchain involves:

- `cc1`: C compiler frontend and code generation.
- `as`: Assembler.
- `collect2` / `ld`: Linking orchestration and linker.

The exact toolchain and invocation details depend on the GCC version and platform.

## 10. Summary

The C compilation process transforms a human-readable source program into an executable binary.

| Stage | Transformation | Main purpose |
|---|---|---|
| Preprocessing | `.c` → `.i` | Expand directives and macros |
| Compilation | `.i` → `.s` | Analyze, optimize, generate assembly |
| Assembly | `.s` → `.o` | Generate machine code and relocation metadata |
| Linking | `.o` → executable | Resolve symbols and relocate references |

The most important conceptual distinction is:

- **Compilation** translates the programming language into architecture-specific instructions.
- **Assembly** encodes those instructions into machine code.
- **Linking** connects independently compiled pieces into a complete program.

Understanding these stages is particularly important in systems programming because it explains how source code becomes an executable, how multiple compilation units interact, how libraries are integrated, and how the operating system eventually loads the resulting binary into a process.
