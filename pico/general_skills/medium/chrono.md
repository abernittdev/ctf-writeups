# picoCTF - chrono

**Category**: General Skills
**Difficulty**: Medium

## Prompt

How to automate tasks to run at intervals on linux servers?

Use ssh to connect to this server:

Server: &lt;host&gt; Port: &lt;port&gt; Username: &lt;user&gt; Password:
&lt;password&gt;

## Solution

Once we've connected to the server, we can view the contents of the home
directory to see that it's empty except for the standard files:

    $ ls -a
    .  ..  .bash_logout  .bashrc  .cache  .profile

The prompt asks about automating tasks at intervals. On Linux, this is done
using `cron`. If necessary, we can use `man cron` on a local shell to learn more
about the utility.

The manual states that cron reads from `/etc/crontab`. Let's try to view the
contents of that file:

    $ cat /etc/crontab
    [REDACTED]

This file contains the flag, which is printed to the terminal.

**SOLVED**

## Notes

RTFM
