---
title: "Virtual Addresses, Linker, PIE, and ASLR"
categories:
  - Learning Notes
  - Miscellaneous
tags: [Linux, ELF, Linker, Symbols, Relocation, Virtual Memory, PIE, ASLR]
---

## 1. Who Determines Virtual Addresses?

The linker determines the virtual-address layout of an executable image. This includes both code and static data.

For example, the linker lays out:

| ELF section | Content |
|---|---|
| `.text` | Executable machine instructions |
| `.rodata` | Read-only constants and string literals |
| `.data` | Initialized global and static variables |
| `.bss` | Zero-initialized global and static variables |

The compiler generates machine code and symbol references, while the linker combines object files, resolves symbols, applies relocations, and creates the executable's layout.

However, the linker's layout does not always determine the final runtime addresses.

## 2. Symbols and Symbol Resolution

A **symbol** is a named entity in a program, such as a function or global variable.

For example:

```c
// math.c
int add(int a, int b)
{
    return a + b;
}
```

```c
// main.c
int add(int, int);

int main(void)
{
    return add(10, 20);
}
```

When compiling these files separately, the compiler cannot know the final address of `add()` while compiling `main.c`.

Instead, it creates a symbol reference to `add`.

Object files contain symbol tables that describe symbols, including:

- Symbol name.
- Whether the symbol is defined or undefined.
- Its binding (local, global, or weak).
- Its section and value when defined.

You can inspect symbols with:

```bash
nm main.o
nm math.o
readelf -s main.o
```

For example, `nm` may show:

```text
                 U add
0000000000000000 T main
```

`U` means `add` is undefined in this object file, while `T` means `main` is defined in the text (code) section.

During linking, the linker finds the definition of `add` in another object file or library. This process is called **symbol resolution**.

## 3. Relocation

Even after resolving a symbol, the linker may need to update machine-code instructions or data references with the correct addresses.

This process is called **relocation**.

Consider this instruction conceptually:

```text
call add
```

When the compiler generates `main.o`, it does not yet know the final location of `add`. It therefore emits:

1. An instruction containing an incomplete address or displacement.
2. A relocation entry describing what needs to be updated.
3. A reference to the `add` symbol.

The linker resolves the symbol, calculates the required address or displacement, and patches the instruction or data.

A relocation entry generally contains:

- **Offset:** Where the value must be updated.
- **Type:** How the address or displacement should be calculated.
- **Symbol:** The symbol being referenced.
- **Addend:** An additional value used in the calculation.

Inspect relocations with:

```bash
readelf -r main.o
```

The linker performs these operations as part of creating the final executable. For dynamically linked programs, some relocations may be deferred until runtime and handled by the dynamic loader.

## 4. How Linking, Symbols, and Relocation Fit Together

The linking process can be summarized as:

1. Read object files and their sections.
2. Build a global view of their symbols.
3. Resolve undefined symbols using definitions from other object files and libraries.
4. Combine sections and determine their addresses.
5. Apply relocations to instructions and data references.
6. Generate the final executable or shared library.

In other words:

- **Symbols** identify functions and variables.
- **Symbol resolution** finds their definitions.
- **Relocation** updates references to use the appropriate addresses.
- **Linker layout** determines where sections and symbols belong in the executable image.

## 5. Non-PIE Executables

A traditional non-PIE executable (`ET_EXEC`) generally has fixed virtual addresses assigned by the linker.

Linux normally maps its loadable segments at the addresses specified in the ELF program headers.

For example:

```text
0x400000  ELF headers
0x401000  .text
0x402000  .rodata
0x403000  .data
0x404000  .bss
```

These addresses generally remain the same across executions, even when ASLR is enabled.

## 6. Position Independent Executables (PIE)

A PIE executable (`ET_DYN`) can be loaded at different virtual addresses.

The linker still determines the relative layout of its sections and segments, but Linux selects a runtime load base.

For example, the linker produces this relative layout:

```text
0x0000  ELF headers
0x1000  .text
0x2000  .rodata
0x3000  .data
0x4000  .bss
```

If Linux chooses `0x555555554000` as the load base, the runtime addresses become:

```text
0x555555555000  .text
0x555555556000  .rodata
0x555555557000  .data
0x555555558000  .bss
```

The same load bias is applied to the image's relative addresses.

## 7. ASLR (Address Space Layout Randomization)

ASLR is a security mechanism that randomizes the locations of memory regions in a process.

Depending on the executable and system configuration, Linux can randomize:

- PIE executable load address.
- Shared library load addresses.
- Stack location.
- Memory-mapped regions.
- Heap location.

PIE makes the main executable's code and data eligible for load-address randomization.

## 8. Other Runtime Memory Regions

Not every memory region is determined by the linker.

| Memory region | Created or managed by |
|---|---|
| Code and static data | Linker layout, mapped by kernel |
| Stack | Kernel |
| Heap | Runtime allocator and kernel |
| Shared libraries | Dynamic loader and kernel |
| Memory-mapped files | Process and kernel through `mmap()` |

## 9. Inspecting Runtime Addresses

Consider:

```c
#include <stdio.h>

int global_var = 42;

int main(void)
{
    static int static_var = 10;
    int local_var = 20;

    printf("main:       %p\n", (void *)main);
    printf("global:     %p\n", (void *)&global_var);
    printf("static:     %p\n", (void *)&static_var);
    printf("local:      %p\n", (void *)&local_var);
}
```

Build both executable types:

```bash
gcc -no-pie main.c -o app-nopie
gcc -fPIE -pie main.c -o app-pie
```

Inspect their ELF types:

```bash
readelf -h app-nopie | grep Type
readelf -h app-pie | grep Type
```

Inspect the process memory layout:

```bash
cat /proc/<PID>/maps
```

The output shows the virtual memory regions mapped into the process, including executable segments, shared libraries, heap, and stack.

## 10. Summary

The process involves several responsibilities:

1. **Compiler:** Generates machine code and references to symbols.
2. **Linker:** Resolves symbols, applies link-time relocations, and determines the executable's code and static-data layout.
3. **Kernel:** Creates the process address space and maps executable segments.
4. **Dynamic loader:** Maps shared libraries and performs required dynamic relocations.
5. **CPU/MMU:** Translates virtual addresses into physical addresses during execution.

The important distinction is that the linker determines the image layout, while the kernel can choose its runtime location when loading a PIE executable.