# picoCTF - Wave A Flag

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Can you invoke help flags for a tool or binary? This program has extraordinarily
helpful information...

warm

## Solution

Let's start by downloading the challenge file. Since the `warm` file has no
extension, let's use the `file` utility on it to see if we can figure out what
kind of file it is:

    $ file warm
    warm: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically
    linked, interpreter /lib64/ld-linux-x86-64.so.2,
    BuildID[sha1]=9e46ec8729d2f2aa8ffc4b1cdc058081bddcfe67, for GNU/Linux 3.2.0,
    with debug_info, not stripped

All we need to understand from this is that this is an executable file. Let's
set its execute permissions and try running it:

    $ chmod +x warm
    $ ./warm
    Hello user! Pass me a -h to learn what I can do!

Let's do as it suggests and run it again with the `-h` flag.

    $ ./warm -h
    Oh, help? I actually don't do much, but I do have this flag here: <flag>

As we can see, the flag has been printed to the terminal.

**SOLVED**

## Notes

NONE
