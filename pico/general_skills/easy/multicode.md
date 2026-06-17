# picoCTF - MultiCode

**Category**: General Skills
**Difficulty**: Easy

## Prompt

We intercepted a suspiciously encoded message, but it’s clearly hiding a flag. No encryption, just multiple layers of obfuscation. Can you peel back the layers and reveal the truth?

Download the message.

## Solution

We'll start by downloaded the message and viewing it:

    less message.txt

We can tell from the character set used and the appended `=` character that this
is a [base64-encoded][0] string. Let's start by decoding it:

    $ cat message.txt | base64 -d > decoded.txt
    637670625047532537426172666772715f72617030717661745f3438317330363470253744

If we carefully examine this long string of digits, we can see that it is
composed of several two-digit numbers in the 60-70 and 30-40 range. This is a
characteristic of printable [ASCII-encoded][1] characters. We can write a small
Python script to decode this string accordingly. Note that the existence of an
`f` in this string indicates that it is using a hexadecimal representation. The
script is shown below:

    encoded = input()
    ordinals = [int(encoded[i:i+2], 16) for i in range(0, len(encoded), 2)]
    print("".join([chr(x) for x in ordinals]))

We can use it as follows:

    $ cat decoded.txt | python3 decode.py
    cvpbPGS%7Barfgrq_rap0qvat_481s064p%7D

Notice the first seven characters of this string `cvpbPGS`. It's casing
perfectly matches the flags `picoCTF`, suggesting that some kind of
[substitution cipher][2] (most likely a Caesar cipher) has been used to encode
it. Secondly, the existence of the `%` characters suggests that it has also been
[percent-encoded][3]. We can use an online decoder, write a script, or simply
decode it by hand.  Alternatively, we could use our suspicion that this is the
enciphered flag to guess that the first character is `{` and the second
character is `}`.

To decipher the remaining characters, we can write our own script or use an
online decoder. Either way, the result is the challenge flag in plain text.

**BONUS**: Note that if we assume that a Caesar cipher has been used, we can
infer that the key is 13, since it takes thirteen character rotations to arrive
at the "c" in "cvpbPGS" in the cipher text from the "p" in "picoCTF" in the
plain text.

**SOLVED**

## Notes

NONE

[0]: https://en.wikipedia.org/wiki/Base64
[1]: https://en.wikipedia.org/wiki/ASCII
[2]: https://en.wikipedia.org/wiki/Substitution_cipher
[3]: https://en.wikipedia.org/wiki/Percent-encoding
