# picoCTF - Time Machine

**Category**: General Skills
**Difficulty**: Easy

## Prompt

What was I last working on? I remember writing a note to help me remember...

You can download the challenge files here:

challenge.zip

## Solution

Once we've downloaded the challenge file, we can unzip it using `unzip
challenge.zip`. Then, we'll navigate to the directory that was unzipped with `cd
drop-in`.

This directory contains a `message.txt` file that contains the message `"This is
what I was working on, but I'd need to look at my commit history to know
why..."`. This is likely talking about a git repository, and we can confirm that
this directory is indeed a git repository by finding the `.git` directory with
`ls -a`.

We can view this repositories history with `git log`. Doing so shows the the
last commit, which contains the flag.

**SOLVED**

## Notes

NONE
