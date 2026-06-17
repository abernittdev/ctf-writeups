# picoCTF - Nice netcat...

**Category**: General Skills
**Difficulty**: Easy

## Prompt

There is a nice program that you can talk to by using this command in a shell:
$ nc &lt;host&gt; &lt;port&gt;, but it doesn't speak English...

## Solution

Let's start by connecting to the server with `nc`:

    $ nc <host> <port>
    112
    105
    99
    111
    67
    84
    70
    123
    103
    48
    48
    100
    95
    107
    49
    116
    116
    121
    33
    95
    110
    49
    99
    51
    95
    107
    49
    116
    116
    121
    33
    95
    56
    51
    54
    57
    49
    125
    10

This appears to be a very long string of ASCII characters decoded into a
sequence of base 10 digits. While we could translate each of these numbers into
ASCII characters by hand using an ASCII table, let's use a more efficient
method. We'll begin by extracting the numbers into a file so we can work with
them more easily:

    nc <host> <port> > out

This command line uses redirection to redirect the output of `nc` to a new file
named `out` (we may need to press `Enter` one or more times to return to the
shell after executing this command).

We could write a bash or Python script to read the file and perform the
conversion. However, we could also use `awk` from the command line:

    awk '{printf "%c", $1}' out

This command results in the flag being printed to the terminal.

**SOLVED**

## Notes

NONE
