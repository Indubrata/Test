Reverse engineering involves inspecting compiled binaries to understand program execution.

Flags:-
1. Bit-O-Asm-4 : picoCTF{654773}
    - Commands used : cat to view the raw assembly file, followed by gdb commands like b at cmp to set breakpoints, run to execute the code up to the comparison, and print $eax to output the final calculated decimal value before the program exits.
2. Gatekeeper : picoCTF{3_digit_hex_GT_999_46ca13f3}
    - Commands used : strings to search for hardcoded clues, ltrace ./gatekeeper to intercept the program's strcmp calls and ghidra to decompile the string reversal function
3. Perplexed : picoCTF{0n3_bi7_4t_a_7im3}
    - Commands used : ghidra to decompile the executable, gdb for dynamic stepping, and python3 for utilizing bitwise operators like ^, <<, >> to script the inverse decryption logic

Commands:-
1. gdb : Executed via terminal to debug binaries dynamically. Essential internal commands include break (set breakpoints), run (start execution)
2. objdump : Executed -d flag to extract and display the disassembled machine code and memory addresses directly from the terminal
3. ghidra : To translate the raw assembly instructions into readable C-pseudocode
4. strings : Executed with <binary> argument to extract and print all printable ASCII character sequences embedded inside the binary file
5. ltrace : Executed with ./<binary> to run the program and actively print out all dynamic library functions like strcmp called during execution

**NOTE** : In assembly language, conditional jump instructions (such as jle or jne) cmp instructions