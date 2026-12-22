---
title: "Bit Usage and Data Structures: Flags, Bit Enums, and Bitmaps"
date: 2026-12-22
categories:
  - Learning Notes
  - Miscellaneous
tags: [Bits, Bitwise Operators, Flags, Enums, Bitmap, C, Data Structures]
---

## 1. Using Bits as Flags

A flag represents a boolean condition: enabled or disabled, active or inactive, present or absent.

Instead of using a separate variable for every condition, we can represent multiple boolean states using individual bits in a single integer.

For example, imagine a file with these properties:

- Read permission
- Write permission
- Execute permission

We can represent all three properties using three bits:

```text
Bit:       2       1       0
         Execute  Write   Read
```

Each bit represents an independent boolean property.

### Defining flags in C

```c
#define FLAG_READ     (1u << 0)  // 0001
#define FLAG_WRITE    (1u << 1)  // 0010
#define FLAG_EXECUTE  (1u << 2)  // 0100
```

We can combine flags using bitwise OR:

```c
unsigned int permissions = FLAG_READ | FLAG_WRITE;
```

The resulting value is:

```text
FLAG_READ      0001
FLAG_WRITE     0010
-------------------
permissions    0011
```

Both read and write permissions are enabled.

### Setting a flag

Use OR (`|`) to enable a bit without modifying other bits:

```c
permissions |= FLAG_EXECUTE;
```

Result:

```text
0011 | 0100 = 0111
```

### Checking a flag

Use AND (`&`) to determine whether a bit is set:

```c
if (permissions & FLAG_READ) {
    // Read permission is enabled
}
```

The expression evaluates to a nonzero value when the flag is enabled.

### Clearing a flag

Use AND with the inverted mask:

```c
permissions &= ~FLAG_WRITE;
```

This clears the write bit while preserving the other bits.

### Toggling a flag

Use XOR (`^`) to invert a particular bit:

```c
permissions ^= FLAG_EXECUTE;
```

If execute was enabled, it becomes disabled, and vice versa.

### Flag operations summary

| Operation | Expression | Purpose |
|---|---|---|
| Set | `flags |= MASK` | Enable a flag |
| Check | `flags & MASK` | Check whether enabled |
| Clear | `flags &= ~MASK` | Disable a flag |
| Toggle | `flags ^= MASK` | Invert a flag |

### Why use bit flags?

Suppose we have 32 independent boolean properties.

Using 32 separate boolean variables may require considerably more storage and management. Using a 32-bit integer allows us to represent all 32 properties in a single value.

Bit flags are especially useful when:

- Several independent options must be passed to a function.
- A structure contains many boolean properties.
- A hardware register contains multiple control bits.
- A protocol defines multiple independent features.

For example, Linux system calls and APIs often use flag arguments to combine options into one integer.

---

## 2. Bits as Enums

An enumeration represents a set of named values.

However, there is an important difference between an ordinary enum and a bit-based enum.

### Ordinary enum

Consider a device with three possible states:

```c
enum device_state {
    DEVICE_OFF,
    DEVICE_IDLE,
    DEVICE_RUNNING
};
```

These values represent mutually exclusive states.

A device cannot normally be both `DEVICE_IDLE` and `DEVICE_RUNNING` at the same time.

Conceptually:

```text
OFF → IDLE → RUNNING
```

An ordinary enum represents one selected value.

### Bit-based enum

Sometimes we want multiple named options to be combined.

We can assign each enum member a different bit:

```c
enum device_features {
    FEATURE_DMA       = 1u << 0,
    FEATURE_INTERRUPT = 1u << 1,
    FEATURE_COHERENT  = 1u << 2
};
```

Now we can combine multiple features:

```c
unsigned int features =
    FEATURE_DMA | FEATURE_INTERRUPT;
```

We can check them independently:

```c
if (features & FEATURE_DMA) {
    // DMA is supported
}

if (features & FEATURE_INTERRUPT) {
    // Interrupts are supported
}
```

This is sometimes called a **bitmask enum** or **flags enum**.

### Ordinary enum vs bitmask enum

| Property | Ordinary enum | Bitmask enum |
|---|---|---|
| Represents | One selected value | Multiple independent options |
| Values | Usually distinct integers | Powers of two |
| Combination using OR | Usually meaningless | Supported |
| Example | Device state | Device capabilities |

The distinction is about semantics, not just the C syntax.

An ordinary enum is suitable for mutually exclusive alternatives. A bitmask enum is suitable for independent properties that can coexist.

---

## 3. Bitmaps

A bitmap is a data structure that represents a collection of boolean values using individual bits.

Each bit corresponds to one item or resource.

For example, suppose we manage eight disk blocks:

```text
Block:    0 1 2 3 4 5 6 7
Bitmap:   1 0 1 1 0 0 1 0
```

We can define:

- `1`: Block is allocated.
- `0`: Block is free.

In this example:

- Blocks 0, 2, 3, and 6 are allocated.
- Blocks 1, 4, 5, and 7 are free.

A single byte can represent the allocation state of eight blocks.

### Why use a bitmap?

Imagine a filesystem with one million blocks.

Using one byte per block would require:

\[
1,000,000 \text{ bytes}
\]

Using one bit per block requires:

\[
\frac{1,000,000}{8} = 125,000 \text{ bytes}
\]

A bitmap uses eight times less space than a byte-per-item representation.

This makes bitmaps useful for managing large collections of resources.

### Implementing a bitmap in C

We can use an array of bytes to represent a bitmap.

```c
#include <stdint.h>
#include <stddef.h>

#define BITMAP_SIZE 16

uint8_t bitmap[BITMAP_SIZE] = {0};
```

Each byte contains eight bits, so this bitmap can represent:

\[
16 \times 8 = 128 \text{ items}
\]

#### Setting a bit

```c
void bitmap_set(size_t index)
{
    size_t byte_index = index / 8;
    size_t bit_index = index % 8;

    bitmap[byte_index] |= (uint8_t)(1u << bit_index);
}
```

For example, setting bit 10:

```text
byte_index = 10 / 8 = 1
bit_index  = 10 % 8 = 2
```

We access the second byte and set its third bit (counting from zero).

#### Checking a bit

```c
int bitmap_test(size_t index)
{
    size_t byte_index = index / 8;
    size_t bit_index = index % 8;

    return (bitmap[byte_index] >> bit_index) & 1u;
}
```

#### Clearing a bit

```c
void bitmap_clear(size_t index)
{
    size_t byte_index = index / 8;
    size_t bit_index = index % 8;

    bitmap[byte_index] &= (uint8_t)~(1u << bit_index);
}
```

In production code, these functions should also validate that `index` is within the bitmap's capacity.

### Finding a free resource

One common bitmap operation is finding the first zero bit.

For example, a memory allocator or filesystem may need to find an available resource:

```text
Bitmap:  1 1 1 0 1 0 0 1
                 ↑
             First free bit
```

A simple implementation can scan the bitmap:

```c
int bitmap_find_free(uint8_t *bitmap, size_t bits)
{
    for (size_t i = 0; i < bits; i++) {
        size_t byte_index = i / 8;
        size_t bit_index = i % 8;

        if (!(bitmap[byte_index] & (1u << bit_index))) {
            return (int)i;
        }
    }

    return -1;
}
```

This is a simple linear search. More advanced implementations can use machine instructions, word-sized operations, or hierarchical bitmaps to find free bits faster.

---

## 4. Real-World Uses of Bitmaps

Bitmaps are widely used in operating systems and storage systems.

### Filesystem block allocation

A filesystem needs to track which disk blocks are allocated and which are free.

A bitmap can represent this information:

```text
Disk blocks:  0 1 2 3 4 5 6 7
Bitmap:       1 1 0 0 1 0 1 0
```

When a file needs more storage, the filesystem searches for free blocks and marks their corresponding bits as allocated.

When a file is deleted, its blocks can be marked free again.

### Memory page allocation

Operating systems manage physical memory using pages.

A bitmap can represent the allocation state of physical page frames:

```text
Page frame:  0 1 2 3 4 5 6 7
Bitmap:      1 1 0 1 0 0 1 1
```

Each bit describes whether a corresponding page frame is allocated.

Real Linux memory management uses more sophisticated mechanisms, including buddy allocators and per-page metadata, rather than relying on one global bitmap for all physical memory.

### Process and resource tracking

Bitmaps can also represent:

- Available CPU cores.
- Allocated identifiers.
- Used network resources.
- Supported hardware capabilities.
- Active connections or features.

---

## 5. Important Considerations

### Bit numbering

Always define which end of a byte represents bit zero.

In our examples, bit zero is the least significant bit:

```text
Bit index:  7 6 5 4 3 2 1 0
Value:      0 0 0 0 0 0 0 1
```

The order in which bits are stored or transmitted can differ depending on the protocol or hardware interface.

### Atomicity and concurrency

Consider two threads updating different bits in the same bitmap byte:

```c
bitmap[0] |= (1u << 2);
bitmap[0] |= (1u << 3);
```

These operations are read-modify-write operations. Without synchronization, concurrent updates can overwrite each other.

For shared bitmaps, use appropriate locking or atomic operations.

Operating systems often provide atomic bit operations for this reason.

### Storage efficiency vs complexity

Bitmaps save memory, but accessing or modifying an individual bit requires calculating its byte and bit positions.

They are particularly effective when managing large collections of boolean states.

---

## 6. Summary

| Concept | Purpose | Example |
|---|---|---|
| Bit flags | Represent independent boolean properties | Read/write/execute permissions |
| Bitmask enum | Define named, combinable options | Hardware capabilities |
| Bitmap | Represent the state of many individual resources | Filesystem block allocation |

The central idea is that a bit is not limited to representing a numeric value. It can represent a boolean property, a feature, a resource state, or an entry in a large collection.

These techniques allow systems software to represent and manipulate state efficiently at the hardware level.