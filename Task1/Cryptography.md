Flags:-
1. Shared Secrets : picoCTF{dh_s3cr3t_2ca97bc6}
    - Functions used : pow(a, b, p) to calculate the shared secret, shared % 256 to extract the key byte, and bytes([x ^ key_byte for x in enc]) to execute the XOR decryption.
2. Basic Mod2 : picoCTF{1nv3r53ly_h4rd_c680bdc1}
    - Functions used : x % 41 to find the remainder, pow(x, -1, 41) to find the MMI
3. No Padding, no problem : picoCTF{m4yb3_Th0se_m3s54g3s_4r3_difurrent_34eb7018}
    - Functions used : remote(), recvuntil(), and sendline() from pwntools to interact with the oracle. pow(multiplier, e, N) to blind the ciphertext, inverse to unblind the plaintext, and long_to_bytes() to decode the message.
4. Sum o primes : picoCTF{pl33z_n0_g1v3_c0ngru3nc3_0f_5qu4r35_3921def5}
    - Functions used : int(hex_val, 16) to parse hexadecimal strings, math.isqrt() to calculate the integer square root for the prime difference, inverse(e, phi) to find the private key, and long_to_bytes(pow(c, d, n)) to decrypt.

Concepts / Commands:-
1. Python pow() & XOR (^) : pow(base, exp, mod) efficiently computes modular exponentiation. The XOR operator (^) inside a list comprehension applies the decrypted key byte to the ciphertext array.
2. Modulo (%) & pow(a, -1, m) : The % operator computes the remainder, and pow() to compute the MMI when given a negative exponent.
3. inverse() : It handles the mathematical unblinding.
4. long_to_bytes() : Converts large integers back into readable bytes.
5. int(str, base) : If base = 16, it converts hexadecimal text output into large integers.
6. math.isqrt(): Used to compute the integer square root of the quadratic equation result to derive the individual RSA primes.


* NOTE : When dealing with RSA, always use modular exponentiation i.e. pow(c, d, n) instead of direct exponentiation to avoid dealing with excessively large numbers and potential overflow errors.