Processes and Jobs covers managing running programs in Linux, including inspecting running processes, terminating or suspending them, handling background and foreground execution, and reading exit status codes.

Flags:-
1. Listing Processes : pwn.college{QRaDrHQuMexTDgNe8GOJPHVZROa.QX4MDO0wyM0AzNwIzW} 
    - Command used: ps -ef
2. Killing processes : pwn.college{U0EuiXYjmGGKYOhqFiunnRSpNkd.QXyQDO0wyM0AzNwIzW} 
    - Command used: kill 110
3. Interrupting processes : pwn.college{Agely-pqL5oKIHL0pL_Tl8-ilEr.QXzQDO0wyM0AzNwIzW} 
    - Command used: Ctrl + C
4. Killing Misbehaving Processes : pwn.college{Qrcw0fRo8pFgWH_MkD5YYxs7ACg.0FNzMDOxwyM0AzNwIzW} 
    - Command used: kill
5. Suspending Processes : pwn.college{MVfF6jDrb-UnBbopZj_T8v2stBq.QX1QDO0wyM0AzNwIzW} 
    - Command used: Ctrl + Z
6. Resuming Processes : pwn.college{IPiw2NXFK2-15H5w5ZN5I-Zq57h.QX2QDO0wyM0AzNwIzW} 
    - Command used: fg
7. Backgrounding Processes : pwn.college{wAKY3ri6Zr5aMQtV7PkGCoUVaJu.QX3QDO0wyM0AzNwIzW} 
    - Command used: bg
8. Foregrounding Processes : pwn.college{QThF-dLB2rk_ES1wu0-mk6Mi8Ps.QX4QDO0wyM0AzNwIzW} 
    - Command used: bg fg
9. Starting Background Processes : pwn.college{sWdyn9oTCi7Z-8BsACFeEzxTez9.QX5QDO0wyM0AzNwIzW} 
    - Command used: & 
10. Process Exit Codes : pwn.college{EO4UfIPd8wfgiYLQSy6vXq9lg_w.QX5YDO1wyM0AzNwIzW} 
    - Command used: echo $?

Commands:-
1. ps : Displays active processes in the current terminal
2. ps -ef / ps aux : Lists all running processes across the system
3. ww : Disables command line output width truncation when viewing long processes in the process table.
4. kill : Terminates the process using its PID
5. Ctrl-C : Interrupts any process running in the terminal
6. Ctrl-Z : Suspends active processes running in the terminal
7. fg : Resumes a suspended or backgrounded process and brings it back to the foreground of the terminal
8. bg : Resumes a suspended process in the background, allowing it to continue running while restoring active shell control to the user.
9. & : Appended to the end of a command to launch the process in the background from the start.
10. echo $? : Displays the exit status code of the most recently executed command, where 0 typically indicates success and non-zero indicates an error.
