# picoCTF - SUDO MAKE ME A SANDWICH

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Can you read the flag? I think you can!

ssh -p &lt;port&gt; &lt;host&gt; using password &lt;password&gt;

## Solution

Once we connect to the server, let's check out our home directory to see if we
can find anything interesting.

    $ ls
    flag.txt

It looks like the home directory contains a `flag.txt` file. Let's try to view
its contents:

    $ less flag.txt
    -bash: less: command not found

Since `less` isn't available, let's try `cat` instead:

    $ cat flag.txt
    cat: flag.txt: Permission denied

We don't have permission to read the `flag.txt` file. Let's check its file
permissions:

    $ ls -l flag.txt
    -r--r----- 1 root root 31 Mar  9 21:32 flag.txt

It looks like the file is only readable by the root user. We can check to see if
there are any tools that we can use as the root user by entering the command
`sudo -l`:

    $ sudo -l
    User ctf-player may run the following commands on challenge:
    (ALL) NOPASSWD: /bin/emacs

This tells us that we can execute `emacs` as the root user using `sudo` without
supplying a password. Let's use `emacs` to view the `flag.txt` file:

    sudo emacs flag.txt

This allows us to view the file and retrieve the flag. We can exit emacs once we
are ready with `Ctrl-x, Ctrl-c`.

**SOLVED**

## Notes

The security policy of `sudo` can be configured by editing the `/etc/sudoers`
file (see `man sudo` and `man sudoers`).
