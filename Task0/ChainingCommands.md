Chaining Commands covers executing multiple shell commands sequentially using operators, writing and executing shell scripts, using shebangs, passing arguments, applying conditional logic (if, elif, else), and reading script source code.

Flags:-
1. Chaining with semicolons : pwn.college{gwjR8m7SYDApuYvEwxdE7T-u7Ii.QX1UDO0wyM0AzNwIzW} 
    - Command used: ;
2. Building on success : pwn.college{gERRzWvyosxkNXwKItXD1Q-Sm5b.0lM0MDOxwyM0AzNwIzW} 
    - Command used: &&
3. Handling Failure : pwn.college{Isu3zNwzTA-j6-B8wPQR4Sie3Yt.01M0MDOxwyM0AzNwIzW} 
    - Command used: ||
4. Your First Shell Script : pwn.college{0MlXYF8-YvBpS-MxHuC8Si8ajFi.QXxcDO0wyM0AzNwIzW} 
    - Command used: Created and ran x.sh using bash
5. Redirecting Script Output : pwn.college{U07LOXQiu6sfKGTnG7Xi4R4bhHf.QX4ETO0wyM0AzNwIzW} 
    - Command used: Created and ran x.sh using bash and piped using |
6. Executable Shell Scripts : pwn.college{o2I8gwGWqECtIPXO1tYUOUxyXx1.QX0cjM1wyM0AzNwIzW} 
    - Command used: chmod, ./x.sh
7. Understanding Shebangs : pwn.college{oQHTXyK7ehOMsjQNgKcNH-1kRRv.0VOzMDOxwyM0AzNwIzW} 
    - Command used: #!/interpreter/path
8. Scripting with arguments : pwn.college{UhZx4KqnBwMr8INpdCtVf1zLg0_.0VNzMDOxwyM0AzNwIzW} 
    - Command used: $1 for arguments passed after func call
9. Scripting with conditionals : pwn.college{0XZTndyMGrUPENHinjwvWUuIN4z.0lNzMDOxwyM0AzNwIzW} 
    - Command used: if to check for conditions, then, fi to close if block
10. Scripting with default cases : pwn.college{sacYiyjIi5tauz0511qf2D16vSx.01NzMDOxwyM0AzNwIzW} 
    - Command used: else
11. Scripting with multiple conditions : pwn.college{wiHoCzvVLlO3rjOvGpK8MOPdUb4.0FOzMDOxwyM0AzNwIzW} 
    - Command used: elif
12. Reading shell scripts : pwn.college{MhHPt0YrxTsum9ZRpiu_0M0XL_g.0lMwgDOxwyM0AzNwIzW} 
    - Command used: passes arg to shell script /challenge/run by stdin

Commands:-
1. ; : Semicolon operator used to chain and run multiple commands sequentially on a single line
2. && : Logical AND operator that executes the second command only if the first command succeeds i.e. exits with an exit status code of 0
3. || : Logical OR operator that executes the second command only if the first command fails i.e. exits with a non-zero exit status code
4. bash x.sh : Invokes the Bash shell interpreter to execute commands listed inside a shell script file without requiring executable permissions on the file
5. ./x.sh : Directly executes a shell script file located in the current directory, requiring executable file permissions(chmod +x)
6. #!/bin/bash : Shebang interpreter directive on the first line of a script that tells the kernel to use /bin/bash to execute the file contents
7. $1, $2 : Positional parameters that store command-line arguments passed into a shell script ($1 for first argument, $2 for second argument, etc.).
8. if [ ... ]; then ... fi : Conditional statement construct in Bash that tests an expression inside brackets and executes the enclosed code block if true.
9. else / elif : Works similar to if-else if-else ladder