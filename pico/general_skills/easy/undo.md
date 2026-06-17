# picoCTF - Undo

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Can you reverse a series of Linux text transformations to recover the original flag?

## Solution

Upon connecting to the challenge, we are given an encoded flag and a hint.
For Step 1, we are given the hint "Base64 encoded the string". We can decode a Base64 string with the Linux tool `base64 -d`.

The hint for Step 2 prompts us to reverse the text. This can be done with the command line `rev`.

The hint for Step 3 tells us to replace the underscores in the text with dashes. This can be done easily with the command line `tr - _`.

The hint for Step 4 tells us that the curly places in the flag have been replaced with parentheses. This can be undone with the command line `tr () {}`.

The hint for Step 5 tells us that a ROT13 cipher has been applied to flag. This cipher works by mapping each letter in the alphabet with the letter that comes thirteen letters after it. The character mapping for this cipher is shown below:

    a -> n
    b -> o
    c -> p
    d -> q
    ...
    x -> k
    y -> l
    z -> m

Once again, the `tr` tool can be used to achieve this transformation by using the command line `tr a-zA-Z n-za-mN-ZA-M`.

After this final transformation, the flag is revealed.

**SOLVED**

## Notes

* The `apropos` command is useful for finding tools related to a problem you are trying to solve. For example, `apropos base64` or `apropos reverse`.
