Digital Forensics involves analyzing media formats to uncover hidden data

Flags:-
1. TFTP : picoCTF{h1dd3n_1n_pLa1n_51GHT_18375919}
    - Functions/Commands used : Wireshark to dump files and steghide extract to extract the hidden payload.
2. tunnel_vision : picoCTF{qu1t3_a_V13W_2020}
    - Functions/Commands used : Python open(file, "rb") to read binary, bytearray() to load raw bytes, slice assignment to overwrite the corrupted pixel array offset, DIB header size, and image height, and f.write(data) to save the patched bitmap.
3. File types : picoCTF{f1len@m3_m@n1pul@t10n_f0r_0b2cur17y_950c4fee}
    - Functions/Commands used : file to read magic numbers, mv to append required extensions, and extraction commands: sh, ar x, cpio -i <, bzip2 -d, gunzip, lzip -d, unlz4, lzma -d, lzop -d, and unxz. Finally, cat flag | xxd -r -p to decode the hex output.
4. Custom Challenge: 

Commands:-
1. steghide extract : A command-line instruction used to pull an embedded, password-protected payload (like `flag.txt`) out of a carrier media file (like a `.bmp` image) using a known passphrase.
2. Python Bytearray Slicing (data[x:y] = b'...') : A method to edit a corrupted BMP header and expand the visible canvas height.
3. file : A command-line utility that inspects byte header signatures to determine the actual file format regardless of filename extension
4. Archiving Utilities (sh, ar, cpio, bzip2, gunzip, lzip, unlz4, lzma, lzop, unxz) : Various Linux decompression commands used in sequence file format and content ultimately to plain ASCII
5. xxd -r -p : A command-line utility used to reverse a continuous hexdump string back into readable ASCII plaintext.

**NOTE** : File extensions in Linux do not dictate file formats; binary header signatures determine true file interpretation