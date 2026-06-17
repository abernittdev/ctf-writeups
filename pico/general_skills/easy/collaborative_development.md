# picoCTF - Collaborative Development

**Category**: General Skills
**Difficulty**: Easy

## Prompt

My team has been working very hard on new features for our flag printing
program! I wonder how they'll work together?

You can download the challenge files here:

challenge.zip

## Solution

Let's download the challenge file and unzip it:

    unzip challenge.zip

Next, let's navigate to the challenge directory and view its contents:

    $ cd drop-in
    $ ls -a
    . .. flag.py .git

We can see that this is a git repository containing a `flag.py` file. Let's view
the source code file (`less flag.py`):

    print("Printing the flag...")

All this code does is print a message. Let's check the commit history:

    $ git log
    commit 5e4b2dae1868abb644627483c78a683286dfe67c (HEAD -> main)
    Author: picoCTF <ops@picoctf.com>
    Date:   Tue Mar 12 00:07:57 2024 +0000

        init flag printer

It doesn't look like there is anything interesting here. Let's see if there are
other branches in this repository:

    $ git branch -l
      feature/part-1
      feature/part-2
      feature/part-3
    * main

These branches likely contain the rest of the source code that we are looking
for. Let's checkout these other branches and see what they contain:

    $ git checkout feature/part-1
    Switched to branch 'feature/part-1'
    $ ls
    flag.py
    $ cat flag.py
    print("Printing the flag...")
    print("[REDACTED]", end='')

Here we can see the first part of the flag. Let's checkout the other branches to
see if we can find the rest:

    $ git checkout feature/part-2
    Switched to branch 'feature/part-2'
    $ ls
    flag.py
    $ cat flag.py
    print("Printing the flag...")

    print("[REDACTED]", end='')

This looks like the second part of the flag. Let's move to the final branch to
obtain the last part:

    $ git checkout feature/part-2
    Switched to branch 'feature/part-2'
    $ ls
    flag.py
    $ cat flag.py
    print("Printing the flag...")

    print("[REDACTED]")

With the last part of the flag found, we can combine them to obtain the entire
flag.

**SOLVED**

## Notes

NONE
