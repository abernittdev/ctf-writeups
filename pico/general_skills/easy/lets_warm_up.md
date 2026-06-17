# picoCTF - Lets Warm Up

**Category**: General Skills
**Difficulty**: Easy

## Prompt

If I told you a word started with 0x70 in hexadecimal, what would it start with
in ASCII?

## Solution

This challenge can be easily solved by consulting an ASCII table.

Alternative solutions include:

`echo -e "\x70"`

`python3 -c "print(chr(0x70))"`

Once we've determined the character, we can get the flag with:

    picoCTF{<char>}

**SOLVED**

## Notes

NONE
