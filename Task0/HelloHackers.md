The Linux Terminal is one of the first CUI tools for modern programmers and hackers alike.

Typing in commands lets users/admin to perform multiple tasks/operations, such as:
1. whoami : displays the name of the user/admin on the terminal
2. hello : This gives the user running the command admin access to run the executable binary file for the respective flag retrieval mission as it is a setuid binary command. It changes the effective user ID of the process to the owner of the file instead of the user who launched it, running a privilleged bash shell with root permissions. **So this command can be exploited to give permanent root access to non-privilleged users and hence careful auditing is required of setuid binaries**
3. echo : Takes an argument as input and displays that argument on the terminal (argument is whatever was written after echo)
4. up arrow : Displays the last typed command and also allows you to edit and resubmit it effectively displaying the command history in the terminal
5. -n : Prevents the text written after 'echo' from sending the cursor to the next line ('-' signifies shorter arguments)
6. date : Displays the current date of the system
7. --utc : Displays the current date of the system in UTC timezone ('--' signifies longer arguments)

**NOTE** : Shell commands are case-sensitive