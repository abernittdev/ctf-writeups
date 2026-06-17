# picoCTF - bytemancy 0

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Can you conjure the right bytes? The program's source code can be downloaded here.

Connect to the program with netcat:

$ nc &lt;host&gt; &lt;port&gt;

## Solution

We should start by viewing the app's source code (for example, `less app.py`). note the following lines of code:

    if user_input == "\x65\x65\x65":
        print(open("./flag.txt", "r").read())

This line tells us that all we need to do is input three `\x65` (ASCII `e`) characters to retrieve the flag. Let's first connect to the server.

    nc <host> <port>

Once we are connected, we can enter three `e` characters to retrieve the flag.

    ==> eee
    <flag>

**SOLVED**

## Notes

NONE
