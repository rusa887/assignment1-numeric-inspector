# Assignment 1 — Numeric Data Inspector

## 1. Project and setup

The goal of this task was to understand how numbers are stored and processed in assembly. I used SASM with NASM in x64 mode. The program works with registers and memory, so it does not need keyboard input or console output.

The .data section stores initial values, .bss reserves space for results, and .text contains instructions. The main label marks the start of the main function.

## 2. Data and number systems

Binary uses base 2, decimal uses base 10 and hexadecimal uses base 16. For example, 42 = 00101010 in binary = 0x2A in hexadecimal.

The directives db, dw, dd and dq define initialized values of 1, 2, 4 and 8 bytes (8, 16, 32 and 64 bits). A variable has a memory location, but a constant such as MULTIPLIER equ 3 is defined at assembly time.

The byte, word, doubleword and quadword values are 0x2A, 0x1234, 0x12345678 and 0x1122334455667788. The other values are 125, 8 and -37, all stored as quadwords.

Unsigned numbers cannot be negative. Signed numbers use two's complement. To represent a negative number, invert the bits of its positive value and add 1. For example, -37 is 0xFFFFFFFFFFFFFFDB in 64 bits.

x86-64 uses little-endian byte order, inherited from earlier x86 processors. The least significant byte comes first in memory. For the quadword in this task, the byte order is 88 77 66 55 44 33 22 11.

## 3. Registers and instructions

Registers are small storage locations inside the CPU. Memory stores values at addresses. RIP points to the next instruction, and general-purpose registers store data, addresses and results. MOV copies a value. MOVZX copies a smaller value and fills the upper bits with zeros. Loading ECX also clears the upper half of RCX.

## 4. Testing and results

I checked the registers and memory in the SASM debugger. RAX = 42, RBX = 4660, RCX = 305419896, RDX = 0x1122334455667788, RSI = 125 and RDI = 8 after loading the values. The saved values matched the original values.

ADD, SUB and IMUL perform addition, subtraction and multiplication. Before DIV, RDX is cleared and RAX contains 125. The divisor is 8. The quotient is stored in RAX and the remainder in RDX.

| Operation | Expected | Observed |
|---|---:|---:|
| 125 + 8 | 133 | 133 |
| 125 - 8 | 117 | 117 |
| 125 × 8 | 1000 | 1000 |
| 125 / 8 (quotient) | 15 | 15 |
| 125 / 8 (remainder) | 5 | 5 |
| -37 + 8 | -29 | -29 |

The signed result -29 is 0xFFFFFFFFFFFFFFE3. All listed results match the expected values.

## 5. How to run

Open src/numeric_i1nspector.asm in SASM. Select NASM and x64 in the settings, then build and run. Start debugging and step through the instructions. Check the register and memory windows before the program finishes.

## 6. Reflection

This was my first time working with assembly language. The most difficult part was understanding the code and how instructions such as ADD, SUB, IMUL and DIV work. I learned that registers such as RAX, RBX and RDX can hold values and intermediate results, while memory can store data and the final results.

I think assembly is an important language to study because it helps us understand how computers work at a lower level. Using the SASM debugger helped me understand the program better. I still do not understand everything completely, so I need more practice with registers, memory and assembly instructions.
