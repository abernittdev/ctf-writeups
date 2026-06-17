# picoCTF - plumbing

**Category**: General Skills
**Difficulty**: Medium

## Prompt

Sometimes you need to handle process data outside of a file. Can you find a way
to keep the output from this program and search for the flag?

Connect to &lt;host&gt; &lt;port&gt;.

## Solution

First we'll connect to the server with `nc <host> <port>`. Once we've connected,
our terminal is filled with messages. A snippet of these messages is shown
below:

    Not a flag either
    I don't think this is a flag either
    Again, I really don't think this is a flag
    Not a flag either
    This is defintely not a flag
    Not a flag either
    Not a flag either
    Again, I really don't think this is a flag
    I don't think this is a flag either
    Again, I really don't think this is a flag
    Again, I really don't think this is a flag

It is likely that the flag is in one of the messages that the server is sending
us. We can disconnect from the server (`Ctrl+D` works on Linux), and then we can
reconnect, piping the output to `grep` to see if we can find the flag:

    nc <host> <port> | grep picoCTF

As a result, a single line containing the flag is output.

**SOLVED**

## Notes

NONE
