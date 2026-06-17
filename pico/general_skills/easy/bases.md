# picoCTF - Bases

**Category**: General Skills
**Difficulty**: Easy

## Prompt

What does this bDNhcm5fdGgzX3IwcDM1 mean? I think it has something to do with
bases.

## Solution

Based on the characters, the string appears to a base64 encoding of some text.
Let's try decoding it:

    echo -n "bDNhcm5fdGgzX3IwcDM1" | base64 -d

(Note that the `-n` option with `echo` is necessary. Failing to add it will
result in an error.)

The resulting text is the text to be placed within the braces of "picoCTF{}" to
complete the flag.

**SOLVED**

## Notes

Base64-encoded text will contain all letters of the alphabet, both capital and
lowercase. Additionally, all digits and the characters "+" and "/" will appear
in encoded text. In some variations, the "+" character is replaced with "-", and
the "/" character is replaced with "\_". Lastly, base64-encoded text will often
end in either one or two "=" characters.
