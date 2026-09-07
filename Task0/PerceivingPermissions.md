Perceiving Permissions covers Linux file access modes, user and group ownership, relative and absolute permission modifications using chmod, executable flags, and the SUID bit.

Flags:-
1. Changing File Ownership : pwn.college{UzamKnJO9ZOVebCdfZJmxd5_BuR.QXxEjN0wyM0AzNwIzW}
    - Commands used: chown new_user file
2. Groups and files : pwn.college{URYK_DFEIUfVx6A_lpKvmZoAkN_.QXxcjM1wyM0AzNwIzW}
    - Commands used: chgrp new_group file
3. Fun With Group Names : pwn.college{0-sant3jykXQciafVC620xiNwgi.QXycjM1wyM0AzNwIzW}
    - Commands used: id, chgrp 
4. Changing Permissions : pwn.college{QFmzVw8pt9fJaDo2Kwc39CVv-l7.QXzcjM1wyM0AzNwIzW}
    - Commands used: chmod users access file
5. Executable Files : pwn.college{suK9bagAcNmrNGGBCa59UJtf3ds.QXyEjN0wyM0AzNwIzW}
    - Commands used: chmod a+rwx /challenge/run
6. Permission Tweaking Practice : pwn.college{0YszbgVO5kNMsHUnRVC5kgHEWg5.QXwEjN0wyM0AzNwIzW}
    - Commands used: Multiple chmod with -+
7. Permissions setting practice : pwn.college{ciB-ggUPuX3yVb-PG8Fq3pgxFZJ.QXzETO0wyM0AzNwIzW}
    - Commands used: Multipple chmod using = and ,
8. The SUID Bit : pwn.college{kcbc-tRJwiUcbSp-Tslx069qEPn.QXzEjN0wyM0AzNwIzW}
    - Commands used: chmod a+s

Commands:-
1. ls -l : Lists directory contents in long-listing format, showing owner, group, timestamp etc.
2. chown : Changes the user ownership of a specified file or directory
3. id : Displays the current user's user ID (uid), primary group ID (gid), and list of all group memberships.
4. chgrp : Changes the group ownership of a specified file or directory
5. chmod : Modifies access permissions (read: r, write: w, execute: x) for owner (u), group (g), and others (o).
6. chmod : Modifies existing permissions relatively by adding (+) or removing (-) permissions for specific user categories
7. chmod : Sets explicit, absolute permissions for user categories, overwriting existing permission bits.
8. chmod a+s : Sets the SUID (Set User ID) bit on an executable, causing it to run with the permissions of the file owner when executed.
