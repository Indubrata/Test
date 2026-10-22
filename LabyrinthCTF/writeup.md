# Labyrinth CTF — Challenge Writeup



# 1. Greek mythology website — parent directory clue

**Initial Website:** https://parent.labyrinthctf.live/



1. Every article had the same link https://parent.labyrinthctf.live/read.php?path=ThePantheon.txt

2. Identified path as a directory/path traversal challenge i.e. using '../' i moved up to the parent directory and could easily access NotGreekMyth.txt by writing https://parent.labyrinthctf.live/read.php?path=../NotGreekMyth.txt



## 2. Pandora's box — ZIP embedded in JPEG

Artifact: pandora_box.jpeg 

1. Inspect the image's actual format by: file pandora_box.jpeg

   The reported output identified a baseline JPEG, 1215 × 1600 pixels, 3 components.

2. Scan for embedded file signatures: binwalk pandora_box.jpeg

  The output:-
   DECIMAL  HEXADECIMAL  DESCRIPTION
   310432  0x4BCA0      Zip archive data, encrypted at least v2.0 to extract,
                         compressed size: 129, uncompressed size: 136,
                         name: scroll.txt
   310693  0x4BDA5      End of Zip archive

3. Extract the archive: binwalk -e pandora_box.jpeg
   cd pandora_box.jpeg.extracted

   The extracted archive was referred to as 4BCA0.zip which is the default format.

4. Then used fcrackzip and an open source wordlist named rockyou.txt to crack the password of the archive 
   sudo apt install fcrackzip
   fcrackzip -u -D -p rockyou.txt 4BCA0.zip

5. Then successfully unzipped the archive and read the flag from scroll.txt



## 3. Juice shop — three-word geolocation

**Challenge clue:** A location description, a nearby juice shop, and the ingredients **Chocolate, Banana, Peanut Butter**; requested format labyrinth{w1_w2_w3}.

1. Recognize that the 3 words is a possible reference to the what3words location system, which assigns 3 unique words to a 3×3 square on the map.

2. Located nearby juice shops on what3words.com and used the unique combination of the 3 words found as the flag.



## 4. DAEDALUS-OS — ping-based command injection

**Website:** https://daedalus-os.labyrinthctf.live/

1. Inspect the feature's intended function: it asks for an IP address and returns some output.
2. A baseline input of '127.0.0.1' produced some timing values. This shows that the input was sent to some backend server.
3. Without proper parsing the backend might simply look like execute_system_command("ping -c 2 " + user_input)
4. Thus by using a shell metacharacter like ';' we can execute multiple commands in the same line.

5. So 1st entered a random IP address along with ';ls'. So the backend server executed 'ping -c 2 127.0.0.1;ls', thereby returning some unwanted output for 'ping -c 2 127.0.0.1' along with the output for 'ls', revealing the name of the file containing the flag. 

6. Finally entered '127.0.0.1;cat flag.txt' to read the flag.



## 5. Musical cryptography — song notes and Vigenère

**Clues:** Strange ciphertext, a song, “a key or two higher,” and an instruction that C-sharp is written as Cs. Flag wrapper: 

### Deriving the key

1. Identify the audio as “I Won't Say (I'm in Love)”.
2. Got the sheet music of the song's chorus (the part of the song whose audio was provided) from Google
4. Used the cyclic tone sequence(A,As,B,C,Cs,D,Ds,E,F,Fs,G,Gs) in Western Notation as reference to identify the tone that is 2 tones above the tones of each line of the chorus.
5. Shifted the notes of the 1st 2 lines of chorus 2 notes higher. This became the key as the rest of the chorus followed a repeating pattern of this key.

6. Used CyberChef. Entered the ciphertext and key to get the final flag.



## 6. Entrance to the Holy Land — image geolocation
Clue: “In the Temple Town, a gateway marks the way in.”

1. The phrase “Temple Town” suggested Udupi thus the gateway could be Udupi Swagatha Gopura.

2. Found its coordinates(lat and long) from Google Maps and entered it as the flag by rounding to the 4th decimal place



## 7. XORinth — brute-forcing a two-byte repeating XOR key

**Provided files:** 'chall_2.py' and 'out_2.txt'.

### Understanding the weakness

1. Read the encryption script. Identified two relevant lines: KEY = os.urandom(2) with each ciphertext byte using KEY[i % 2] where i is byte index

2. Thus the flag was encrypted by XORing each character of the flag with a random key byte value where even pos was XORed with key[0] and odd with key[1]. So by property of XOR if i XOR the characters of the encoded flag with the correct byte value of key[0] and key[1] for even and odd indexed characters I'll get back the original flag. Since each key byte can take 256 values we just have to run a for loop for 256X256 times to get the correct key.


3. python script:-

for k0 in range(256):
   for k1 in range(256):
      valid = True
      dec = ""
      for i, ct_num in enumerate(ct):
         if i % 2 == 0:
            ch = chr(ct_num ^ k0)
         else:
            ch = chr(ct_num ^ k1)
         dec += ch
      for ch in dec:
         if !ch.isalnum():
            valid = False
            break
      if valid: print(dec)

4. Got a series of strings with only one of them being in meaningful Leetspeak, which is the flag