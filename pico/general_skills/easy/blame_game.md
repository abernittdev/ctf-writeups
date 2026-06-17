# picoCTF - Blame Game

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Someone's commits seems to be preventing the program from working. Who is it?

You can download the challenge files here:

challenge.zip

## Solution

We'll begin by downloading and unzipping the challenge file:

    unzip challenge.zip

Next, let's navigate to the challenge directory and view its contents:

    $ cd drop-in
    $ ls -a
    . .. .git message.py

It appears that we are in a git repository with a single file: `message.py`.
Let's view its contents:

    $ cat message.py
    print("Hello, World!"

This file doesn't seem to be very interesting. Let's check the commit history to
see if we can find anything more interesting:

    git log

We're shown many many commits that do not appear to be relevent to the
challenge. The prompt tells us that someone's commits are preventing the program
from working. Let's only check the commits that modified the `message.py` file:

    $ git log -- message.py
    commit 0fe87f16cbd8129ed5f7cf2f6a06af6688665728
    Author: [REDACTED] <ops@picoctf.com>
    Date:   Sat Mar 9 21:09:25 2024 +0000

        optimize file size of prod code

    commit 7e8a2415b6cca7d0d0002ff0293dd384b5cc900d
    Author: picoCTF <ops@picoctf.com>
    Date:   Sat Mar 9 21:09:25 2024 +0000

        create top secret project

We can see that the author of the `0fe87` commit is the challenge flag.

**SOLVED**

## Notes

NONE
