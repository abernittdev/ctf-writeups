# picoCTF - ping-cmd

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Can you make the server reveal its secrets? It seems to be able to ping Google DNS, but what happens if you get a little creative with your input?

You can connect to the service here nc &lt;host&gt; &lt;port&gt;

## Solution

We can start by testing the server's usual behavior. Let's start by connecting to the server.

    nc <host> <port>

Once we've connected, we are sent the following prompt:

    Enter an IP address to ping! (We have tight security because we only allow '8.8.8.8'):

If we enter the expected `8.8.8.8`, the server returns the results of `ping -c 2 8.8.8.8`.

In order to solve this challenge, it is necessary to consider how the server might be implementing this behavior. Clearly, the server is making use of the shell's `ping` utility. It is possible that the server is blindly appending our input to the command line `ping -c 2`. If this is the case, then we may be able to string additional shell commands onto the end of our input. Let's try something like `; ls`. Note that we are using a semi-colon to terminate the initial `ping` command, and then adding an additional `ls` command to execute afterwards. Note that we get the following output:

    flag.txt
    script.sh

It works! We can easily read the `flag.txt` file using the command line `; cat flag.txt` (the curious may also be interested in reading the `script.sh` file).

**SOLVED**

## Notes

NONE
