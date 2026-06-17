# picoCTF - Big Zip

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Unzip this archive and find the flag.

Download zip file

## Solution

Once we've downloaded the challenge file, we'll start by unzipping it and
navigating to the unzipped directory:

    $ unzip -q big-zip-files.zip
    $ cd big-zip-files

Once we've navigated to the challenge directory, we can see that is contains
many many files. The prompt tells us that we need to find the flag, so it is
likely hidden within one of these files. We can recursively search all files in
this directory with a single command: 

    grep -r picoCTF

This command recursive searches all files starting from the current working
directory for the text "picoCTF". If everything has gone correctly, the flag is
returned.

**SOLVED**

## Notes

NONE
