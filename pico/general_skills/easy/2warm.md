# picoCTF - 2warm

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Can you convert the number 42 (base 10) to binary (base 2)?

## Solution

We can either perform this calculation by hand or use `python3` to perform the
calculation for us:

    python3 -c "print(bin(42))"

The flag is the output of this command placed within the braces of "picoCTF{}"
(don't include the leading "0b" from the command's output).

**SOLVED**

## Notes

NONE
