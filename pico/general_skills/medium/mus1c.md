# picoCTF - mus1c

**Category**: General Skills
**Difficulty**: Medium

## Prompt

I wrote you a song. Put it in the picoCTF{} flag format.

## Solution

Let's start by dowloading the song file and viewing it in a text edtior. Based
on the hint and the strange lines of text, this is source code for the extremely
esoteric and obscure programming language Rockstar. We can use a search engine
to locate the official website, which has an [online
interpreter](https://codewithrockstar.com/online) that we can use to run the
code in `lyrics.txt`. The output of the program is listed below:

    114
    114
    114
    111
    99
    107
    110
    114
    110
    48
    49
    49
    51
    114

This looks like a sequence of encoded base 10 ASCII characters. Let's place
these values in a file (named `code.txt`) so that they can be easily
manipulated. Once that's done, we can get the decoded text in a single command
line:

    cat f | xargs -I{} printf '\\\\x%x' {} | xargs -I{} echo -e '{}'

In this command line, the `printf` command transforms each number into hex and
prepends it with a "\\\\" in preparation for the next step. The final `xargs` in
the pipeline implictly translates each number from the form `\\xNN` to `\xNN`.
These final values are finally passed to `echo -e` where they are transformed
into characters and then printed. We can then place the output text in between
the braces of "picoCTF{}" to construct the flag.

**SOLVED**

## Notes

The [tutorial](https://codewithrockstar.com/tutorial) and [reference
manual](https://codewithrockstar.com/docs) for Rockstar should both be useful
for completing this challenge. We can also download the Rockstar binary from the
official [GitHub repository](https://github.com/RockstarLang/rockstar/releases).
