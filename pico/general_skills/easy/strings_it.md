# picoCTF - strings it

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Can you find the flag in file without running it?

## Solution

Once we've downloaded the file, let's try view its contents:

    $ less strings
    "strings" may be a binary file. See it anyway?

It appears that this file only contains binary data. Taking the title of the
challenge as a hint, let's try running the `strings` utility on the file:

    string strings

We get a very long list of strings as a result. Let's try using `grep` on the
output to find the flag:

    strings strings | grep picoCTF

The result is the challenge flag.

**SOLVED**

## Notes

NONE
