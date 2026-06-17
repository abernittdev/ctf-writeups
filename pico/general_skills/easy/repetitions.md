# picoCTF - repetitions

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Can you make sense of this file?

Download the file here.

## Solution

Let's download the file and view its contents:

    less enc

We can see from the character set and the trailing "==" that this file contains
a base64-encoded string. Let's begin by decoding it:

    cat enc_flag | base64 -d

By the same heuristic, the result is another base64-encoded string. Let's apply
another round of decoding:

    cat enc_flag | base64 -d | base64 -d

It looks like we have yet another base64-encoded string. Let's decode it again:

    cat enc_flag | base64 -d | base64 -d | base64 -d

Same thing...let's apply another round of decoding.

    cat enc_flag | base64 -d | base64 -d | base64 -d | base64 -d

After a few more rounds of decoding, we arrive at the flag.

**SOLVED**

## Notes

NONE
