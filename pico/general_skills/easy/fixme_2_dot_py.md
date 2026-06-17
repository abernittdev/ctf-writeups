# picoCTF - fixme2.py

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Fix the syntax error in the Python script to print the flag.

Download Python script

## Solution

We'll start by downloading the Python script and viewing its contents:
    
    less fixme2.py

From a glance, we see that this script decrypts a flag and prints it. Let's try
running it:

    $ python3 fixme2.py
      File "[REDACTED]/fixme2.py", line 22
        if flag = "":
           ^^^^^^^^^
    SyntaxError: invalid syntax. Maybe you meant '==' or ':=' instead of '='?

The Python interpreter is telling us that there is a syntax error on line 22,
and shows the offending code. We can see that the `if` statement is using an
assignment operator (`=`) instead of the intended comparison operator (`==`).
Let's edit the code to make the change and try running it again.

First we'll edit the offending line:

    if flag == "":

Then we'll run the script again.

    python3 fixme2.py

If everything has been done correctly, the flag will be printed to the terminal.

**SOLVED**

## Notes

NONE
