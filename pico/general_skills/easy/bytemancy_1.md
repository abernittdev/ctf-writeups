# picoCTF - bytemancy 1

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Can you conjure the right bytes?

## Solution

Upon downloading and viewing the `app.py` source code file, we can see that the program is expecting 1751 `\x65` characters (in ASCII encoding, 1751 `e` characters) for input. This can be done with the single following command line:

    python3 -c 'print("\x65"*1751)' | nc <host> <port>

This command line uses `python3` with the `-c` flag to directly execute python code from the shell. We use a `print()` statement that prints the byte `\x65` 1751 times, and then pipes it into nc.

If everything has been done correctly, the server responds with the flag.

**SOLVED**

## Notes

NONE
