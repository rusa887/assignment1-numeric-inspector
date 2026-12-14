# Assignment 1 — Numeric Data Inspector

## A. Project Overview
This project demonstrates integer representation, register operations, memory access and arithmetic in x86-64 NASM. The program loads predefined values, copies them to memory and calculates sums, differences, products and division results. No keyboard input or console output is required.

## B. Environment and Program Structure
- Windows, SASM IDE, NASM assembler, x86-64 mode, Intel syntax.
- `.data` contains initialized variables.
- `.bss` reserves storage for copied values and results using `resq 1`.
- `.text` contains executable instructions.
- `global main` exports the entry function and `main:` labels its beginning.

Registers are fast storage locations inside the CPU. Memory locations are addressed storage outside the registers. RIP identifies the next instruction; general-purpose registers hold operands, addresses and results during execution.

## C. Data Representation
| Variable | Directive | Bytes | Bits | Initial value |
|---|---|---:|---:|---|
| byte_value | db | 1 | 8 | 0x2A |
| word_value | dw | 2 | 16 | 0x1234 |
| dword_value | dd | 4 | 32 | 0x12345678 |
| qword_value | dq | 8 | 64 | 0x1122334455667788 |
| first_number | dq | 8 | 64 | 125 |
| second_number | dq | 8 | 64 | 8 |
| signed_number | dq | 8 | 64 | -37 |

The directives db, dw, dd and dq define initialized storage of different widths. A variable occupies memory and can be changed. MULTIPLIER equ 3 defines an assembly-time constant without reserving memory.

### Analysis questions
1. Binary uses base 2, decimal uses base 10, and hexadecimal uses base 16 (digits 0–9 and A–F).
2. Decimal 42 equals binary 00101010 and hexadecimal 0x2A.
3. A byte has 8 bits, a word 16, a doubleword 32 and a quadword 64.
4. Unsigned integers represent nonnegative values. Signed two's-complement integers can also represent negative values. For 8 bits the ranges are 0–255 and -128–127 respectively.
5. To represent a negative integer, invert the bits of its positive magnitude and add one within the selected width. For example, -37 in 64 bits is 0xFFFFFFFFFFFFFFDB.
6. x86-64 follows the little-endian convention inherited from earlier x86 processors. The least significant byte occupies the lowest address. For qword_value, the bytes from lowest to highest address are: 88 77 66 55 44 33 22 11.
7. A register is internal CPU storage; a memory location is accessed by its address.
8. MOVZX copies a smaller unsigned value into a larger register and fills the remaining upper bits with zeros.
9. MOV copies data at the specified operand width; MOVZX explicitly zero-extends a smaller operand. Writing ECX also clears the upper 32 bits of RCX in x86-64.
10. RIP tracks instruction execution. General-purpose registers hold data, addresses and intermediate results.

## D. Implementation and Results
MOVZX loads byte_value and word_value. MOV loads the other values and stores the register contents into separate memory locations. Brackets indicate memory operands, while register names without brackets refer to registers.

| Register | Expected | Observed in SASM |
|---|---|---|
| RAX | 0x2A | 0x2A |
| RBX | 0x1234 | 0x1234 |
| RCX | 0x12345678 | 0x12345678 |
| RDX | 0x1122334455667788 | 0x1122334455667788 |
| RSI | 125 | 125 |
| RDI | 8 | 8 |

The saved memory values matched the loaded values. ADD adds, SUB subtracts and IMUL multiplies. Before unsigned DIV, RAX contains 125 and RDX is cleared with XOR. DIV uses RDX:RAX as the dividend and RDI as the divisor. RAX receives the quotient and RDX the remainder. Signed addition uses ADD with the two's-complement representation of -37.

| Result | Expected | Observed | Hexadecimal |
|---|---:|---:|---|
| res_add | 133 | 133 | 0x85 |
| res_sub | 117 | 117 | 0x75 |
| res_imul | 1000 | 1000 | 0x3E8 |
| res_div_quot | 15 | 15 | 0xF |
| res_div_rem | 5 | 5 | 0x5 |
| res_signed_add | -29 | -29 | 0xFFFFFFFFFFFFFFE3 |

The SASM debugging session completed. Screenshot evidence is pending upload to docs/screenshots.

## E. Instructions to Assemble and Run
1. Open SASM and select NASM and x64 in the build settings.
2. Open numeric_i1nspector.asm.
3. Build and run the program.
4. Start debugging and use F10 to step through instructions.
5. Inspect registers after loading values. Open the memory panel and add the saved and result variables as quadwords.
6. Compare decimal and hexadecimal results before continuing to program completion.

## F. Reflection
Suggested reflection to personalize before submission: This exercise demonstrates how assembly instructions explicitly move data between registers and memory. Unlike Python, assembly requires attention to operand widths and register contents. Debugging helps reveal intermediate results that are normally hidden in high-level languages.

The main practical challenges were setting up memory inspection, understanding zero extension and preparing RDX:RAX for division. Checking the negative result in both decimal and hexadecimal illustrates how the same bit pattern can have different interpretations.
