# picoCTF - HashingJobApp

**Category**: General Skills
**Difficulty**: Easy

## Prompt

If you want to hash with the best, beat this test!

nc &lt;host&gt; &lt;port&gt;

## Solution

We'll start by connecting to the server:

    nc <host> <port>

Once we've connected, we are given the following prompt:

    Please md5 hash the text between quotes, excluding the quotes: 'Albert
    Einstein'

To do this, we can use the `md5sum` utility:

    echo -n "Albert Einstein" | md5sum

(Note that the `-n` option with `echo` is very important here, as an additional
newline character at the end of the text will entirely change the resulting
hash.)

We can copy the output (just the hex number, not the trailer "-"), and paste it
into the answer. Once that is done, we will be prompted to enter three more
hashes which can be calculated in the exact same manner as the first one. After
all questions have been answered correctly, the flag is printed.

**SOLVED**

## Notes

NONE
