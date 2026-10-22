Reverse engineering involves inspecting compiled binaries to understand program execution.

Flags:-
1. Bit-O-Asm-4 : picoCTF{654773}
    - Commands used : cat to view the raw assembly file, followed by gdb commands like b at cmp to set breakpoints, run to execute the code up to the comparison, and print $eax to output the final calculated decimal value before the program exits.
2. Gatekeeper : academy{3_digit_hex_GT_999_a09e8aed}
    - Commands used : Used ./ghidra to decompile the executable, analyzed if-else blocks in main() and entered fff as the hex input of 3 digits > 999 & < 10000
3. Perplexed : picoCTF{0n3_bi7_4t_a_7im3}
    - Commands used : ghidra to decompile the executable, and a decryption shell script in python

Commands:-
1. ghidra : To translate the executable into readable C-pseudocode

**NOTE** : In assembly language, conditional jump instructions (such as jle or jne) cmp instructions