# picoCTF - Specialer

**Category**: General Skills
**Difficulty**: Medium

## Prompt

Reception of Special has been cool to say the least. That's why we made an
exclusive version of Special, called Secure Comprehensive Interface for
Affecting Linux Empirically Rad, or just 'Specialer'. With Specialer, we really
tried to remove the distractions from using a shell. Yes, we took out spell
checker because of everybody's complaining. But we think you will be excited
about our new, reduced feature set for keeping you focused on what needs it the
most. Please start an instance to test your very own copy of Specialer.

ssh -p &lt;port&gt; &lt;user&gt;@&lt;host&gt; The password is &lt;password&gt;

## Solution

Once connected, we can see immediately if we try to view the directory contents
that the `ls` command doesn't exist on this shell. In fact, if we try using tab
completion with a blank command line (press tab twice), we see that most
commands are absent, except those that are usually used when scripting in bash,
such as `let`, `while`, `read`, and so forth. To get around this, let's use the
shell's built-in features to view the contents of the current directory:

    $ echo *
    abra ala sim

These look like directories. Let's try seeing if the first file is a directory:

    $ echo abra/*
    abra/cadabra.txt abra/cadaniel.txt

Now we've verified that that `abra` is indeed a directory, and it contains two
`.txt` files. Let's use command substitution to read the contents of the files:

    $ echo $(<abra/cadabra)
    Nothing up my sleeve!
    $ echo $(<abra/cadaniel.txt)
    Yes, I did it! I really did it! I'm a true wizard!

It seems like these files don't contain anything interesting. Let's try the next
directory:

    echo $(<ala/kazam.txt)

This command outputs the contents of `kazam.txt` to the terminal, which contains
the flag.

**SOLVED**

## Notes

More information about command substitution can be found in section 3.5.4 of the
[bash
manual](https://www.gnu.org/software/bash/manual/bash.html#Command-Substitution).
The line of particular relevance to to this challenge is: 

> The command substitution $(cat file) can be replaced by the equivalent but
> faster $(< file).
