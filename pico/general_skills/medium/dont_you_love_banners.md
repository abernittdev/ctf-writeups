# picoCTF - dont-you-love-banners

**Category**: General Skills
**Difficulty**: Medium

## Prompt

Can you abuse the banner?

The server has been leaking some crucial information on &lt;host&gt;
&lt;port1&gt;. Use the leaked information to get to the server.

To connect to the running application use `nc <host> <port2>`. From the above
information abuse the machine and find the flag in the /root directory.

## Solution

Let's begin by connecting to the problematic server:

    $ nc <host> <port1>
    SSH-2.0-OpenSSH_7.6p1 My_Passw@rd_@1234

We'll make note of this output and then connect to the application server:

    nc <host> <port2>

Once connected, we are prompted for a password. Let's try the
`My_Passw@rd_@1234` string from before. Once we've done that, we are given
another prompt:

    What is the top cyber security conference in the world?

We can guess or perhaps use a search engine to find some candidates. If we enter
`DefCon`, we are asked another question:

    the first hacker ever was known for phreaking(making free phone calls), who was it?

Once again, a search engine can be used if the answer to this question is
unknown. If we enter `John Draper`, we are given a shell prompt. Let's view the
contents of the working directory:

    $ ls -a
    .  ..  .bash_logout  .bashrc  .profile  banner  text

The `banner` and `text` files seem interesting. Let's view their contents.

banner:

    *************************************
    **************WELCOME****************
    *************************************

text:

    keep digging

There's nothing of interest here. We can also try using `file` and `xxd` on
these files to see if they contain any hidden information. Although `xxd` (and
`hexdump`) both seem to unavailable on this shell, and `file` simply returns
`ASCII text` for both files.

The prompt says to find the flag in the `/root` directory, so let's navigate
there and take a look:

    $ cd /root
    $ ls -a
    .  ..  .bashrc  .profile  flag.txt  script.py

We found a `flag.txt` file! Let's try viewing it:

    $ cat flag.txt
    cat: flag.txt: Permission denied

As expected, obtaining the flag is not so easy. If we check it's permissions, we
see that it is owned by root and only has `rwx` permissions set for the owner.
Let's try looking at the other file, `script.py`.

We can see that the program is retrieving its banner text from the
`/home/player/banner` file. Since we can't edit this file, let's see if we can
create a symbolic link named `/home/player/banner` to the `flag.txt` file, and
then try running the application again.

First, we'll create the symbolic link:

    ln -s /root/flag.txt banner

Now let's exit this session and try connecting again:

    nc <host> <port2>

Once connected, we can see the flag displayed in place of the banner.

**SOLVED**

## Notes

NONE
