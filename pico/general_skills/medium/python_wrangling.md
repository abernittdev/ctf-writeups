# picoCTF - Python Wrangling

**Category**: General Skills
**Difficulty**: Medium

## Prompt

Python scripts are invoked kind of like programs in the Terminal...

Can you run ende.py using password.txt to get flag.txt.en?

## Solution

We'll start by downloaded all of the challenge files. Once that's done, we'll
try running the `ende.py` script:

    $ python3 ende.py
    Usage: ende.py (-e/-d) [file]

The `-e` and `-d` flags are likely referring to "encrypt" and "decrypt", and
`[file]` is probably referring to the file we are trying to encrypt/decrypt.
Let's try running it again:

    $ python3 -d flag.txt.en
    Please enter the password:

We haven't checked the password file yet, so let's exit the program (`Ctrl+D` on
Linux will work), and view the contents of `password.txt`:

    $ cat password.txt
    720b6ad346f84cd483c60c7464dd95d4

Presumably, this is the password we are looking for. Let's feed it into
`ende.py`:

    $ python3 ende.py -d flag.txt.en < password.txt

As a result, the flag is printed to the terminal.

**SOLVED**

## Notes

NONE
