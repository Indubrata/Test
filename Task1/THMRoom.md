Introduction to Reverse Engineering (Task 1)
What is Reverse Engineering?
Reverse engineering is the process of taking a finished product (like compiled software) and analyzing it to understand how it works under the hood. In cybersecurity, the goal is often to find logical flaws, vulnerabilities, or shortcuts taken by developers (like relying solely on client-side encryption without backend validation) so that they can be exploited.

The Complexity of Compilers
When humans write code in high-level languages like C++, a compiler translates it into assembly language so the CPU can execute it. However, compilers use advanced optimization techniques to make the code run as fast as possible. This means the resulting assembly code often looks significantly different from what a human would write, making reverse engineering a challenging but rewarding puzzle.

Number Systems (Task 2)
Base 10 (Decimal)
This is the standard counting system humans use, utilizing digits 0 through 9. It is sometimes denoted with a "d" suffix (e.g., 12d).

Base 2 (Binary)
The fundamental language of computers, utilizing only two digits: 0 and 1. Binary numbers are often denoted with a 0b prefix or a b suffix (e.g., 0b0110).

Base 16 (Hexadecimal)
A system using 16 distinct characters: 0-9 and A-F (where A=10 and F=15). Hexadecimal is heavily used in computing because it provides a shorter, more human-readable way to represent binary data (two hex characters equal one byte). It is typically denoted with a 0x prefix (e.g., 0xFF).

Bits, Bytes, and Data Types (Task 3)
Size Terminology

Bit: A single binary digit (0 or 1).

Nibble: 4 bits.

Byte: 8 bits.

Word: 2 bytes (16 bits).

DWORD (Double Word): 4 bytes (32 bits).

QWORD (Quad Word): 8 bytes (64 bits).

Signed vs. Unsigned Integers

Signed Integers: Can represent both positive and negative numbers. They use one bit (the sign bit) to indicate if the number is negative, which halves their maximum positive value compared to an unsigned integer.

Unsigned Integers: Can only represent positive numbers (minimum is 0), allowing them to reach a maximum value twice as high as a signed integer of the same size.

Offsets
Data in memory is often located relative to a "base address." The distance from that base address to the specific piece of data is called the offset (e.g., BaseAddress + 0x4).

Binary Operations (Task 4)
Computers evaluate logic using Boolean states, where 0 is False and any non-zero value (usually 1) is True.

NOT (!): Flips the bit (1 becomes 0, 0 becomes 1).

AND (&): Results in 1 only if both input bits are 1.

OR (|): Results in 1 if at least one input bit is 1.

XOR (^): Results in 1 if the input bits are different (one is 1, the other is 0).

## General Purpose Registers (Task 5)
Registers are extremely fast, temporary storage locations built directly into the CPU. In 64-bit systems, the main general-purpose registers (GPRs) start with "R" (e.g., RAX), while their 32-bit subsets start with "E" (e.g., EAX).

1. Key Registers and Common Uses:

2. RAX (Accumulator): Often used to store the return value of a function.

3. RCX (Counter): Frequently used as a loop counter.

4. RSP (Stack Pointer): Points to the top of the current stack.

5. RBP (Base Pointer): Points to the bottom (base) of the current stack frame.

6. RIP (Instruction Pointer): A critical register that holds the memory address of the next instruction the CPU needs to execute.

* RAX consists of all 8 bytes which would be bytes 0-7. EAX consists of bytes 4-7, AX consists of bytes 6-7, AH consists of only byte 6, and AL consists of only byte 7 (the final byte).

* YMM0 to YMM15 is used for holding floating point values.

## Common Assembly Instructions (Task 6)
Data Movement:-
1. MOV: Copies data from a source value to a destination register
2. LEA (Load Effective Address): Stored address of another variable
3. PUSH / POP: PUSH puts value on top of the stack and POP removes value from top of stack

Arithmetic:-
1. INC / DEC: Increments or decrements a value by 1.
2. ADD / SUB: Adds or subtracts a source from a destination.
3. MUL / DIV: Multiplication and division operations. The result is sometimes split across the RDX and RAX registers if it is too large but RAX is enough for most times

Flow Control:-
1. CMP: Compares two operands (by subtracting them) and sets the appropriate CPU flags based on the result.
2. JCC (Conditional Jumps):-
For unsigned comparisons:
> JB/JNAE (CF = 1) ; Jump if below/not above or equal
> JAE/JNB (CF = 0) ; Jump if above or equal/not below
> JBE/JNA (CF = 1 or ZF = 1) ; Jump if below or equal/not above
> JA/JNBE (CF = 0 and ZF = 0); Jump if above/not below or equal
For signed comparisons:
> JL/JNGE (SF <> OF) ; Jump if less/not greater or equal
> JGE/JNL (SF = OF) ; Jump if greater or equal/not less
> JLE/JNG (ZF = 1 or SF <> OF); Jump if less or equal/not greater
> JG/JNLE (ZF = 0 and SF = OF); Jump if greater/not less or equal

3. RET: Returns execution to the calling function.

Pointers and Dereferencing: Box brackets are used to dereference a memory address to access the value stored at that address.But when using lea, lea RAX, [RCX+8] will add 8 to address of RCX and store that value in RAX

* ';' is used for commenting in assembly.

## Flags (Task 7)
Flags are indicators that signify the result of a previous operation (like a CMP instruction).

1. Zero Flag (ZF): Set to 1 if an operation results in zero (which implies two values were equal during a comparison).
2. Sign Flag (SF): Set to 1 if an operation results in a negative number.
3. Overflow Flag (OF): Set to 1 if a signed operation results in a value too large for the destination register.
4. Carry Flag (CF): Set to 1 if an unsigned operation carries or borrows a bit beyond the register's size.

## Windows x64 Calling Convention (Task 8)
A calling convention defines how parameters are passed to a function and how the stack is managed. Windows x64 uses the __fastcall convention.

How Fastcall Works:-
1. Registers First: The first four parameters of a function are passed via specific registers, left to right: RCX, RDX, R8, and R9 (or XMM0-XMM3 for floating-point numbers).
2. Stack Spillage: Any parameters beyond the first four are pushed onto the stack, right to left.
3. Shadow Space: The caller must allocate 32 bytes (space for 4 parameters) on the stack, even if the function takes fewer than 4 arguments.
4. Return Values: The result of the function is passed back to the caller via the RAX register.

## Memory Layout (Task 9)
System memory is divided into specific segments to organize a program's execution:
1. Stack: Used for fast, static data allocation of local variables. It is based on LIFO principle. When data is pushed, the stack grows towards lower memory addresses.
2. Heap: Used for dynamic data allocation. The heap grows towards higher memory addresses.
3. .text: The section where the executable code instructions reside.
4. .data : initialized to non-zero values
5. .bss : initialized to zero values

Stack Frames
When a function is called, a stack frame is created for it. This frame holds the function's local variables, the arguments passed to it, the saved Base Pointer (RBP), and the Return Address (so the CPU knows where to resume execution in the calling function once the current function finishes).

* When extra data is passed onto the stack frame than what it was declared for, the extra data overwrites the saved RBP or the next variables in the stack frame of that function. This can be used to redirect the flow of the program and is known as buffer overflow.

Endianness
Endianness is a method of storing data in memory.
1. Big-Endian: Reads left-to-right.
2. Little-Endian: Reads right-to-left. x86 uses this method.