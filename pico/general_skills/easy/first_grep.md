# picoCTF - First Grep

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Can you find the flag in the file? This would be really tedious to look through
manually, something tells me there is a better way.

The flag is in this file.

## Solution

First we'll download the challenge file. Based on the prompt, we know that the
flag is hidden somewhere in this file. We can use the `grep` tool to search for
the flag for us:

    cat file | grep picoCTF

Although `grep` found the line containing the flag, the line is so long that we
are still unable to find it. We'll have to alter our command to be more specific
about what we want. The `grep` command has an `-o` option that prints only the
matched parts of a line. This will be helpful in filtering out the irrelevant
parts of the line. If we use this command, we'll also have to provide a pattern
for the flag so that `grep` matches the entire flag. The following modified
command line should work:

    cat file | grep -o picoCTF{.*}

The pattern we used (`picoCTF{.*}`) searches for the string "picoCTF{}" where
any number of characters may appear between the braces. This version of the
command successfully finds and prints the flag to the terminal.

**SOLVED**

## Notes

NONE
