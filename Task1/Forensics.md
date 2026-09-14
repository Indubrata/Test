Digital Forensics involves analyzing, recovering, and inspecting digital artifacts, raw file signatures, network packet dumps, and media formats to uncover hidden data and analyze security incidents.

Flags:-
1. TFTP : picoCTF{h1dd3n_1n_pLa1n_51GHT_18375919}
    - Commands used : wireshark, tshark, steghide
2. tunnel_vision : picoCTF{qu1t3_a_V13W_2020}
    - Commands used : hexedit, python3, file
3. File types : picoCTF{f1len@m3_m@n1pul@t10n_f0r_0b2cur17y_950c4fee}
    - Commands used : file, ar, cpio, bzip2, gzip, xz
4. Custom Challenge : picoCTF{p3rpl3x3d_f0r3n51c5_c4stle_8f2a1b90}
    - Commands used : binwalk, zsteg, pngcheck, exiftool

Commands:-
1. wireshark / tshark : Network protocol analyzers used to capture, inspect, and filter network traffic packets (e.g. TFTP streams and exported file objects).
2. steghide : A steganography tool used to embed or extract hidden data within image (BMP/JPEG) and audio (WAV/AU) files using a passphrase.
3. hexedit / xxd : Hexadecimal binary editors used to inspect and modify raw file byte values, header dimensions, and DIB metadata structures.
4. file : A command-line utility that inspects magic numbers and byte signatures to determine the actual file format regardless of filename extension.
5. binwalk : A binary file analysis tool used to search image and firmware files for embedded hidden contents and archive segments.
6. ar / cpio / tar / gzip / bzip2 / xz : Archiving and compression utilities used to extract nested layers of compressed archives during multi-stage file decompounding.
7. exiftool : A command-line tool for reading and editing metadata attributes embedded in image and media files.

**NOTE** : File extensions in Linux do not dictate file formats; binary header signatures (magic numbers) determine true file interpretation.
