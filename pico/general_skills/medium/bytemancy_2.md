# picoCTF - bytemancy 2

**Category**: General Skills
**Difficulty**: Medium

## Prompt

Can you conjure the right bytes? The program's source code can be downloaded here.

Connect to the program with netcat:

$ nc &lt;host&gt; &lt;port&gt;

## Solution

First we'll download the source code and take a look at its contents. We can see
on lines 13, 14, and 15 that the program is looking for three consecutive `\xff`
bytes as input in order to reveal the flag:

    user_input = sys.stdin.buffer.readline().rstrip(b"\n")
    if user_input == b"\xff\xff\xff":
      print(open("./flag.txt", "r").read())


We can easily do this in a single command line:

    echo -e "\xff\xff\xff" | nc <host> <port>

(Note that `user_input` is stripped of trailing newline characters, so there is
no need to supply the `-n` flag with `echo`.)

As a result, the flag is printed to the console.

**SOLVED**

## Notes

NONE
