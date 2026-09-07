Practicing Piping covers Linux input/output redirection channels (stdin, stdout, stderr), piping between commands, process substitution, and named pipes.

Flags:-
1. Redirecting output : pwn.college{o0jc_y0BNhIu2EnFKHuyndprZWf.QX0YTN0wyM0AzNwIzW} 
    - Commands used: echo PWN > COLLEGE
2. Redirecting more output : pwn.college{EYyge9uyjw9nYouXE_3_P6ZDnT9.QX1YTN0wyM0AzNwIzW}
    _ Commands used: /challenge/run > myflag
3. Appending output : pwn.college{4f6EqXpiXdqbjwj_E3MTmBfI_2_.QX3ATO0wyM0AzNwIzW} 
    _ Commands used: >> 
4. Redirecting errors : pwn.college{E-Kgm84sCUhH3hjdtTgEnEO_WWY.QX3YTN0wyM0AzNwIzW} 
    _ Commands used: 2>
5. Redirecting input : pwn.college{IqwPGYg2s_C-WcCg8ndD0ZcYxGd.QXwcTN0wyM0AzNwIzW} 
    - Commands used: < 
6. Grepping stored results : pwn.college{8NUbbUQu7lwwOT4P4PK_E_ZxUzL.QX4EDO0wyM0AzNwIzW}
    - Commands used: > and grep
7. Grepping Live Output : pwn.college{kv0Yx3rM13r7fwSSJkUqIH_sjYA.QX5EDO0wyM0AzNwIzW}
    - Commands used: | and grep
8. Grepping errors : pwn.college{k1LV7CTJ6gjye2jxD_HifkVg8Zo.QX1ATO0wyM0AzNwIzW}
    - Commands used: 2>&1 and grep 
9. Filtering with grep -v : pwn.college{o-SW---POiPQXZWF18q2G2K1WQM.0FOxEzNxwyM0AzNwIzW}
    - Commands used: | and grep -v
10. Filtering with sed : pwn.college{YCm8ivx20E9Fs58r66fB6ZcRZBE.01NxQTMywyM0AzNwIzW}
    - Commands used: sed "s/oldword/newword/g"
11. Duplicating with tee : pwn.college{4X3hT8WtZdJQ9cFXtNt6GBGta09.QXxITO0wyM0AzNwIzW}
    - Commands used: | and tee
12. Process substitution for input : pwn.college{QMZtxQDdDwsDdDQDY7UQiB6P9br.0lNwMDOxwyM0AzNwIzW}
    - Commands used: diff and <()
13. Writing to multiple programs : pwn.college{IRQR323OWK5FNv04wr7FQJwlRYY.QXwgDN1wyM0AzNwIzW}
    - Commands used: >()
14. Split piping with stderr and stdout : pwn.college{s7Ez896y_Z7HJOm6-iFucowjkLs.QXxQDM2wyM0AzNwIzW}
    - Commands used: 2>, >(), |
15. Named Pipes : pwn.college{A9wJ8bTYsRpjfJDyjwInWtWBMnG.01MzMDOxwyM0AzNwIzW}
    - Commands used: mkfifo, >

Commands:-
1. > : Redirects stdout of a command to a file, creating a new file or overwriting any existing contents.
2. >> : Redirects stdout of a command in append mode, appending new output to the end of an existing file without overwriting content.
3. 2> : Redirects stderr of a command into a specified output file.
4. 2>&1 : Redirects stderr to stdout, combining error output with standard output for piping
5. | : The pipe operator, which connects the stdout of the command on the left directly to the stdin of the command on the right.
6. grep -v : Filters text by inverting pattern matching, displaying only lines that don't contain the specified search string.
7. sed : A stream editor used to search and replace text using sed "s/old/new/g"
8. tee : Duplicates standard stream to one or more specified  files
9. <() : Input process substitution that presents its output as a temporary named pipe file readable by other commands
10. >() : Output process substitution that connects a command's standard input to a temporary named pipe file
11. mkfifo : Creates a persistent named pipe (FIFO) on the filesystem