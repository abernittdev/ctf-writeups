# picoCTF - endianness

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Know of little and big endian?

Source

nc &lt;host&gt; &lt;port&gt;

## Solution

We'll start by downloading the source file linked in the prompt. The file is
named `flag.c`, suggesting that it is a C source code file. Let's view its
contents with `less flag.c`.

Based on the source code, it appears that we are expected to input the little
endian and big endian representations of a randomly generated string. That is,
we are expected to enter the hexadecimal representations of a randomly generated
word using both little endian and big endian ordering.

Let's connect to the server to begin:

    nc <host> <port>

Once we've connected, we are given the following prompt:

    Welcome to the Endian CTF!
    You need to find both the little endian and big endian representations of a word.
    If you get both correct, you will receive the flag.
    Word: gmvoj
    Enter the Little Endian representation:

We can use the `xxd` command to quickly retrieve the hexadecimal representation
of this string:

    $ echo -n "gmvoj" | xxd
    00000000: 676d 766f 6a                      gmvoj

Since we are being asked for the little-endian ordering, we'll just enter these
bytes in reverse order:

    Enter the Little Endian representation: 6a6f766d67
    Correct Little Endian representation!

Next we are asked to enter the big-endian representation. This is just the order
of bytes as it was originally:

    Enter the Big Endian representation: 676d766f6a

Once we enter this, we are given our flag.

    Correct Big Endian representation!
    Congratulations! You found both endian representations correctly!
    Your Flag is: <flag> 

**SOLVED**

## Notes

Little-endian ordering places bytes in order from the *least-significant* byte to
the *most-significant* byte. Big-endian ordering bytes from the
*most-significant* byte to the *least-significant* byte.
