---
title: "Bits, Bytes, and Data Representation"
categories:
  - Learning Notes
  - Miscellaneous
tags: [Bits, Bytes, Memory, Bitwise Operators, Integer Representation, Two's Complement, Floating Point]
---

## 1. Bits and Bytes

A **bit** (binary digit) is the smallest unit of information in a computer. It can have one of two values: `0` or `1`.

A group of 8 bits is called a **byte**.

```text
1 byte = 8 bits

01000001
```

With 8 bits, we can represent \(2^8 = 256\) different values, from 0 to 255 when interpreted as an unsigned integer.

### Byte-addressable memory

Most modern computer architectures use byte-addressable memory. This means each memory address identifies one byte, not one bit.

For example:

```text
Address       Content
0x1000        01000001
0x1001        01000010
0x1002        01000011
0x1003        01000100
```

Each address refers to a separate byte.

If a program reads a 32-bit integer, it typically accesses four consecutive bytes:

```text
Address       Content
0x1000        00000001
0x1001        00000000
0x1002        00000000
0x1003        00000000
```

Together, these four bytes represent a 32-bit value.

Memory is byte-addressable, but CPUs can read and write larger units such as 16-bit, 32-bit, or 64-bit values.

### Endianness

When a value occupies multiple bytes, the system must define the order in which those bytes are stored.

Consider:

```text
Value = 0x12345678
```

**Big-endian:**

The most significant byte is stored at the lowest address.

```text
Address       Byte
0x1000        0x12
0x1001        0x34
0x1002        0x56
0x1003        0x78
```

**Little-endian:**

The least significant byte is stored at the lowest address.

```text
Address       Byte
0x1000        0x78
0x1001        0x56
0x1002        0x34
0x1003        0x12
```

Most modern x86-64 systems use little-endian representation.

Endianness affects how multi-byte values are stored and interpreted. It does not change the numeric value itself.

## 2. Bitwise Operators

Bitwise operators manipulate individual bits of integer values.

Consider:

```text
A = 12 = 1100
B = 10 = 1010
```

### AND (`&`)

A bit is `1` only when both corresponding bits are `1`.

```text
  1100
& 1010
------
  1000
```

Result: `8`

Common uses:
- Checking whether a particular bit is set.
- Masking or extracting selected bits.
- Clearing unwanted bits.

Example:

```c
if (flags & 0x04) {
    // Bit 2 is set
}
```

### OR (`|`)

A bit is `1` when at least one corresponding bit is `1`.

```text
  1100
| 1010
------
  1110
```

Result: `14`

Common use: Setting specific bits without changing other bits.

```c
flags |= 0x04;
```

### XOR (`^`)

A bit is `1` when the corresponding bits are different.

```text
  1100
^ 1010
------
  0110
```

Result: `6`

Common uses:
- Toggling bits.
- Comparing bit patterns.
- Certain low-level algorithms.

```c
flags ^= 0x04;
```

This toggles bit 2: if it was `1`, it becomes `0`; if it was `0`, it becomes `1`.

### NOT (`~`)

NOT flips every bit.

```text
A = 00001100

~A = 11110011
```

The result depends on the width and signedness of the integer type.

### Left shift (`<<`)

Shifts bits to the left, filling the new rightmost positions with zeros.

```text
00001100 << 2

00110000
```

For this example, the result is `48`.

For unsigned integers, shifting left by one position is equivalent to multiplying by two when no significant bits are lost.

### Right shift (`>>`)

Shifts bits to the right.

```text
00001100 >> 2

00000011
```

Result: `3`.

For unsigned integers, zeros are shifted into the leftmost positions. For signed integers, the behavior of right shift is implementation-defined in C, although arithmetic right shift is common.

### Bitwise operator summary

| Operator | Name | Purpose |
|---|---|---|
| `&` | AND | Keep bits set in both operands |
| `\|` | OR | Set bits present in either operand |
| `^` | XOR | Toggle or compare bits |
| `~` | NOT | Invert bits |
| `<<` | Left shift | Shift bits toward higher positions |
| `>>` | Right shift | Shift bits toward lower positions |

## 3. Signed and Unsigned Integers

An unsigned integer uses all its bits to represent non-negative values.

For an 8-bit unsigned integer:

\[
0 \leq x \leq 2^8-1 = 255
\]

```text
00000000 = 0
00000001 = 1
...
11111111 = 255
```

But how can we represent negative numbers?

Modern general-purpose computers commonly use **two's complement** representation for signed integers.

## 4. Two's Complement

In an 8-bit signed integer, the most significant bit is associated with a negative weight.

The bit weights are:

```text
Bit position:  7   6   5   4   3   2   1   0
Weight:      -128 64  32  16   8   4   2   1
```

For example:

```text
00000101 = 5

11111111 = -1

10000000 = -128

01111111 = 127
```

The range of an N-bit signed two's complement integer is:

\[
-2^{N-1} \leq x \leq 2^{N-1}-1
\]

For 8 bits:

\[
-128 \leq x \leq 127
\]

### How to represent a negative number

To calculate the two's complement representation of `-5`:

**Step 1:** Represent positive 5 in binary.

```text
00000101
```

**Step 2:** Invert all bits.

```text
11111010
```

**Step 3:** Add 1.

```text
11111010
+       1
---------
11111011
```

Therefore:

```text
-5 = 11111011
```

### Why use two's complement?

The main advantage is that addition and subtraction can use the same binary arithmetic hardware.

For example, calculate `5 + (-5)`:

```text
  00000101   (5)
+ 11111011   (-5)
-----------
1 00000000
```

The result is zero. The extra carry beyond the 8-bit width is discarded.

This makes integer arithmetic simpler because the CPU does not need completely separate addition hardware for negative numbers.

### Integer overflow

An N-bit integer cannot represent every possible mathematical result.

For example, adding 1 to the largest 8-bit signed integer:

```text
  01111111   (127)
+ 00000001   (1)
-----------
  10000000   (-128)
```

The bit pattern wraps around, but in C, signed integer overflow is undefined behavior. Unsigned integer arithmetic, by contrast, is defined modulo \(2^N\).

## 5. Floating-Point Representation

Integers represent whole numbers exactly within their supported range, but many applications need fractional values.

Computers commonly use the IEEE 754 floating-point standard to represent such numbers.

A floating-point number is represented using three fields:

1. **Sign:** Positive or negative.
2. **Exponent:** Determines the scale of the number.
3. **Fraction (significand):** Represents its significant binary digits.

### IEEE 754 single precision (32-bit)

A 32-bit floating-point value is divided into:

```text
┌───────┬─────────────────┬─────────────────────────────┐
│ Sign  │ Exponent        │ Fraction                    │
│ 1 bit │ 8 bits          │ 23 bits                     │
└───────┴─────────────────┴─────────────────────────────┘
```

For normal values, the mathematical representation is:

\[
(-1)^{sign} \times 1.fraction \times 2^{exponent-127}
\]

The exponent uses a bias of 127.

For example, decimal `5.0` in binary is:

```text
101.0
```

Normalized binary representation:

```text
1.01 × 2²
```

Therefore:

- Sign = `0`
- Exponent = \(2 + 127 = 129\), binary `10000001`
- Fraction = `01000000000000000000000`

The complete representation is:

```text
0 10000001 01000000000000000000000
```

### Double precision (64-bit)

A double-precision value uses:

```text
┌───────┬─────────────────┬─────────────────────────────┐
│ Sign  │ Exponent        │ Fraction                    │
│ 1 bit │ 11 bits         │ 52 bits                     │
└───────┴─────────────────┴─────────────────────────────┘
```

It provides greater precision and a wider range than single precision.

| Type | Total bits | Exponent | Fraction |
|---|---:|---:|---:|
| `float` (typical IEEE 754 binary32) | 32 | 8 | 23 |
| `double` (typical IEEE 754 binary64) | 64 | 11 | 52 |

### Why are floating-point numbers sometimes inaccurate?

Some decimal fractions cannot be represented exactly in binary.

For example, `0.1` has an infinite repeating binary representation, so a floating-point format must store an approximation.

This is why:

```c
#include <stdio.h>

int main(void)
{
    printf("%.20f\n", 0.1 + 0.2);
}
```

May produce something similar to:

```text
0.30000000000000004441
```

This is not necessarily a CPU calculation error. It is a consequence of finite-precision binary representation.

Special IEEE 754 values also include:

- Positive and negative infinity.
- NaN (Not a Number).
- Positive and negative zero.
- Subnormal numbers.

## 6. Summary

| Concept | Main idea |
|---|---|
| Bit | Smallest unit of binary information |
| Byte | Group of 8 bits |
| Byte-addressable memory | Each memory address identifies one byte |
| Endianness | Determines byte ordering for multi-byte values |
| Bitwise operators | Manipulate individual bits |
| Unsigned integer | Represents non-negative values |
| Two's complement | Common representation for signed integers |
| Floating point | Represents fractional values using sign, exponent, and fraction |

Understanding these concepts is essential for systems programming because they explain how data is represented, stored, manipulated, and interpreted by the CPU.