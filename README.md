# Basic Security System (C++)

A small interactive C++ console program that demonstrates file-based registration and login using a local text file.

> **Learning example only.** The program stores passwords in plain text and prints the entered password during login. Do not use real credentials.

## What it demonstrates

- A menu-driven console program with register, login, change-password, and exit options.
- Basic input/output stream use and reading credentials from a text file.
- A local `file.txt` credential record in the program's current working directory.

## Build and run

You need a C++ compiler such as `g++`.

```sh
g++ Project/securitysystem.cpp -o securitysystem
./securitysystem
```

On Windows with MinGW:

```powershell
g++ Project/securitysystem.cpp -o securitysystem.exe
.\securitysystem.exe
```

The program creates or reads `file.txt` in the directory from which it is run. Registration replaces the existing file contents.

## Current behavior and limitations

- Registration asks for a username, password, and age, but saves only the username and password.
- Login compares the entered username and password with the two lines in `file.txt`.
- The login path prints `Incorrect credentials` after the comparison even when the credentials match.
- Credentials are stored as plain text, and the password is echoed in the successful-login details.
- The password-change option does not work in the current source: its file-reading loop is not entered, and its output stream is not opened before writing.
- Some displayed account details come from in-memory input values rather than a complete profile loaded from the file.
- There are no automated tests or deployment configuration in this repository.

This project is intended to illustrate basic file handling. It does not provide secure authentication or secure credential storage.

## Source

```text
Project/
└── securitysystem.cpp   # Menu, input handling, and file operations
```
