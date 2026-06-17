# picoCTF - what's a net cat?

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Using netcat (nc) is going to be pretty important. Can you connect to
&lt;host&gt; at port &lt;port&gt; to get the flag?

## Solution

If necessary, we can reference the man page for the netcat utility with `nc`.
The basic usage is `nc [destination] [port]`. With that in mind, let's try
connecting to the server:

    nc <destination> <port>

Once we've connected, we get the following message and the flag:
    
    You're on your way to becoming the net cat master
    &lt;flag&gt;

**SOLVED**

## Notes

RTFM
