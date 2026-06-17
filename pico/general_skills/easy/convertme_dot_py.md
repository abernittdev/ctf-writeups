# picoCTF - convertme.py

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Run the Python script and convert the given number from decimal to binary to get
the flag.

Download Python script

## Solution

Let's download the Python script and run it (we can also view the script first
to see what it does if we are curious).

    python3 convertme.py

After we've run the script, we are asked to convert an integer in base 10 to
base 2:

    If 80 is in decimal base, what is it in binary base?

We can either perform this calculation by hand, or run the following command
line:

    python3 -c "print(bin(80))"

Either way, once we've entered the correct answer, the flag is printed to the
terminal.

An alternative solution is to edit the script and remove lines 19 through 35,
except for lines 29 and 30. Once that is done, running the script will print the
flag directly to the terminal.

**SOLVED**

## Notes

NONE
