# picoCTF - fixme1.py

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Fix the syntax error in this Python script to print the flag.

Download Python script

## Solution

First, let's download the script and view it:

    less fixme1.py

From a glance, it looks like the script decrypts the flag and prints it to
standard output. Let's try running it:

    $ python3 fixme1.py
      File "[REDACTED]/fixme1.py", line 20
        print('That is correct! Here\'s your flag: ' + flag)
    IndentationError: unexpected indent

The Python interpreter is returning an error message about an indentation error
that occurred on line 20. The line contains space where there should be no
indentation. Let's edit the script to remove the space.

Once that's done, let's try running the script again:

    python3 fixme1.py

If everything was fixed correctly, the flag will be printed to the terminal.

**SOLVED**

## Notes

NONE
