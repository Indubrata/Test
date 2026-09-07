Pondering Paths introduces navigating the Linux filesystem using absolute and relative paths, understanding current working directories, and invoking programs.

Flags:-
1. The Root : pwn.college{UAm2HE6mAVEIr1IKxKbQcPb63Zi.QX4cTO0wyM0AzNwIzW}
    - Commands used: /pwn
2. Program and absolute paths : pwn.college{U-oq8a-ygp-2nDzLUTTh1cA1n6W.QX1QTN0wyM0AzNwIzW}
    - Commands used: /challenge/run
3. Position Thy Self : pwn.college{UP3PE0ZyuSpytGG-ghd7CXRajzj.QX2QTN0wyM0AzNwIzW}
    - Commands used: cd
4. Position elsewhere : pwn.college{09NlFxQuAq5Q5tlT4peMu_eE6MX.QX3QTN0wyM0AzNwIzW}
    - Commands used: cd
5. Implicit Relative paths from / : pwn.college{IOhqpyKFaWp0OyOrhcJi5PYOHM2.QX5QTN0wyM0AzNwIzW}
    - Commands used: cd
6. Explicit Relative Paths from / : pwn.college{MOt8FvVdo69MNDwhw2dNt914AQy.QXwUTN0wyM0AzNwIzW}
    - Commands used: cd and ./
7. Implicit Relative Path : pwn.college{ER1oLTDXrkFAyJxl0x0vhbg3m1s.QXxUTN0wyM0AzNwIzW}
    - Commands used: cd and ./
8. Home Sweet Home : pwn.college{EufYQv2tCKpPmw4l8Dmvkh_JG5D.QXzMDO0wyM0AzNwIzW}
    - Commands used: Passed ~/c as argument to /challenge/run

Commands:-
1. cd : Changes the current working directory to the specified path argument. cd .. goes to the prev directory
2. echo : Displays text or arguments passed to it on the terminal
3. . : Refers to the current working directory. It is used in explicit relative paths (e.g., ./run)
4. ~ : A shell shorthand character representing the user's home directory
