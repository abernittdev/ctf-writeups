# picoCTF - Glitch Cat

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Our flag printing service has started glitching!

$ nc &lt;host&gt; &lt;port&gt;

## Solution

First, let's connect to the server:

    nc <host> <port>

Once we've connected, we are sent a partial flag followed by some Python code:

    'picoCTF{gl17ch_m3_n07_' + chr(0x39) + chr(0x63) + chr(0x34) + chr(0x32) +
    chr(0x61) + chr(0x34) + chr(0x35) + chr(0x64) + '}'

We can easily get the output of this statement with a single command from the
shell:

    python3 -c "print('picoCTF{gl17ch_m3_n07_' + chr(0x39) + chr(0x63) + chr(0x34) +
    chr(0x32) + chr(0x61) + chr(0x34) + chr(0x35) + chr(0x64) + '}')"

(Notice the `print()` statement surrounding the original expression.)

As a result, the challenge flag is printed to the terminal

**SOLVED**

## Notes

NONE
