# picoCTF - Serpentine

**Category**: General Skills
**Difficulty**: Medium

## Prompt

Find the flag in the Python script!

Download Python script

## Solution

Let's download the Python script and view its contents. If we view the `main()`
function, we can see that it's a REPL that gives the user a couple of options,
one of which is "Print flag". Lines 68 and 69 are of particular interest:

    elif choice == 'b':
        print('\nOops! I must have misplaced the print_flag function! Check my
        source code!\n\n')

If we look above on line 20, we see the `print_flag()` function which prints the
flag. From here we have two options:

1. Replace line 69 with `print_flag()`
2. Replace line 80 with `print_flag()`

Since option 2 is more direct, we will go with that option. Once that's done,
all that's left is to run the script and obtain the flag:

    $ python3 serpentine.py

**SOLVED**

## Notes

NONE
