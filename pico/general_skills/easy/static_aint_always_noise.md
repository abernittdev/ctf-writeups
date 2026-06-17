# picoCTF - Static ain't always noise

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Can you look at the data in this binary? The bash script might help!

static, ltdis.sh

## Solution

Let's download the two challenge files and view the contents of the `.sh`
script:

    $ cat ltdis.sh

This script appears to read the `.text` section from the object dump from a
specified binary file, and then print the strings found in that file to another
file. It is not necessary to understand what any of that means, we can just run
the script:

    $ bash ltdis.sh
    Attempting disassembly of  ...
    objdump: 'a.out': No such file
    objdump: section '.text' mentioned in a -j option, but not found in any
    input file
    Disassembly failed!
    Usage: ltdis.sh <program-file>
    Bye!

It looks like the script failed. Looking at the usage string -- `Usage: ltdis.sh
<program-file>` -- we see that we need to provide a file argument to the script.
Let's try again, this time passing the `static` file as an argument:

    $ bash ltdis.sh static
    Attempting disassembly of static ...
    Disassembly successful! Available at: static.ltdis.x86_64.txt
    Ripping strings from binary with file offsets...
    Any strings found in static have been written to static.ltdis.strings.txt
    with file offset

We can see from the message `Any strings found in static have been written to
static.ltdis.strings.txt with file offset` that the strings found in the
disassembly have been written to a file. Let's take a peek at that file:

    $ head -5 static.ltdis.strings.txt
    318 /lib64/ld-linux-x86-64.so.2
    471 libc.so.6
    47b puts
    480 __cxa_finalize
    48f __libc_start_main

Maybe we can find the flag somewhere in this file. We can use grep to scan the
file for us:

    $ cat static.ltdis.strings.txt | grep picoCTF

The result is a single line of text containing the flag.

**SOLVED**

## Notes

NONE
