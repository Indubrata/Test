Understanding some more shell commands:-

Flags:-
1. cat but the command not the pet : pwn.college{Qr3XE0GopI1-UC09jrf8HGm-dq-.QXxcTN0wyM0AzNwIzW}
    - Commands used: cat relative path
2. catting absolute paths : pwn.college{0lwpkDdYVToDp5U_Zkfgx2IVXFu.QX5ETO0wyM0AzNwIzW}
    - Commands used: cat absolute path
3. More Catting practice : pwn.college{gPDLo85rGi6Qpism5XukUPE4LVJ.QXwITO0wyM0AzNwIzW}
    - Commands used; cat absolute path
4. grepping for a needle in a haystack : pwn.college{cb_VH_JMt1JZdXt-EHd0bpPCiWm.QX3EDO0wyM0AzNwIzW}
    - Commands used: grep search_string /path/to/file
5. Comparing files : pwn.college{kEJ4Adbb5k08dzQVx2-8h0BFp1Z.01MwMDOxwyM0AzNwIzW}
    - Commands used: diff old new
6. Listing flies : pwn.college{w-uUOr1XUJpmHdfDg7kXFiJvQRl.QX4IDO0wyM0AzNwIzW} 
    - Commands used: ls
7. Touching files : pwn.college{0P1moUikfDWPf5dzoU3kp348_QV.QXwMDO0wyM0AzNwIzW} 
    - Commands used: touch
8. Removing Files : pwn.college{gCOr1Xzu2zaUSpdVfrO8u4v9XG6.QX2kDM1wyM0AzNwIzW} 
    - Commands used: rm
9. Moving Files : pwn.college{wHmm60t20NxEu5OKeZPMYZBVC8H.0VOxEzNxwyM0AzNwIzW} 
    - Commands used: mv
10. Copying Files : pwn.college{YZ7ywOcwsstXKcAdlqiSjJXwqxF.0lNxQTMywyM0AzNwIzW} 
    - Commands used: cp
11. Hidden Files : pwn.college{M987F4lTx05RXyn6mi1OlRu2c36.QXwUDO0wyM0AzNwIzW} 
    - Commands used: ls -a
12. An Epic Filesystem Quest : pwn.college{APFFV9mVpymUHi3LoFO8iHqiqGb.QX5IDO0wyM0AzNwIzW} 
    - Commands used: ls -a and cat
13. Making Directories : pwn.college{ko_z4NJeNrEDQzcQ6iocMS90-ep.QXxMDO0wyM0AzNwIzW} 
    - Commands used: mkdir
14. Finding Files : pwn.college{En3hHbbxFumBhzURR0BRMFV5Udl.QXyMDO0wyM0AzNwIzW} 
    - Commands used: find, -name was used to find by name, whole filesystem was searched by /
15. Linking Files : pwn.college{kmLzHKtbCb-EA0QYN5nJ-mkCnnt.QX5ETN1wyM0AzNwIzW} 
    - Commands used: ln -s

Commands:-
1. cat : Mostly used for displaying contents of a text file on the terminal by passing the path of the file as an argument. If no argument is passed it simply reads from the user in the terminal itself and displays it back in the same terminal. If multiple arguments (separated by ' ') are passed it displays contents of both files in separate lines.
2. grep : Searches files for lines matching a specified search string and prints them to the terminal console.
3. diff : Compares two files line by line and highlights the exact differences (additions, changes, deletions) between them.
4. ls : Lists files and subdirectories in specified directories, or in the current working directory if no path argument is provided.
5. ls -a : Option for ls to display all files, including hidden files that begin with a .
6. touch : Creates new, blank files at the specified path location.
7. rm : Removes specified files from the filesystem.
8. mv : Moves or renames a file or directory from a source path to a destination path.
9. cp : Copies a file or directory from a source to a destination while preserving the original source file.
10. mkdir : Creates new directories at the specified path location.
11. find : Searches directories search criteria (e.g., find / -name flag).
12. ln -s : Creates a symbolic (soft) link (ln -s TARGET LINK_NAME) pointing to a target file or directory.
13. file : Inspects a given path and determines its file type (e.g., ASCII text, symbolic link).