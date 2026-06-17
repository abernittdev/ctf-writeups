# picoCTF - Commitment Issues

**Category**: General Skills
**Difficulty**: Easy

## Prompt

I accidentally wrote the flag down. Good thing I deleted it!

You download the challenge files here:

challenge.zip

## Solution

First, let's download the challenge file and unzip it with `unzip
challenge.zip`. Then, we'll navigate to the challenge directory with `cd
drop-in`. Let's take a look at the contents of this directory:

    $ ls -a
    . .. .git message.txt

We can see that this is a git repository with a single file: `message.txt`.
Let's view its contents.

    $ cat message.txt
    TOP SECRET

It appears that the flag is not in this directory. Let's check the commit
history to see if we can find a previous version of this repository that
contains the flag:

    $ git log
    commit ef0b7cc6b98367fa168573c931e0f7098ef59182 (HEAD -> master)
    Author: picoCTF <ops@picoctf.com>
    Date:   Tue Mar 12 00:06:20 2024 +0000

        remove sensitive info

    commit ea859bf3b5d94ee74ce5ee1afa3edd7d4d6b35f0
    Author: picoCTF <ops@picoctf.com>
    Date:   Tue Mar 12 00:06:20 2024 +0000

        create flag

As suspected, a commit containing the flag exists. Let's revert the repository
to that commit using `git checkout` with the first couple digits of the
destination commit's hash.

    git checkout ea859

Now that we've checked out this old commit, let's check the `message.txt` file
again:

    $ cat message.txt
    <flag>

As expected, the file contains the flag.

**SOLVED**

## Notes

NONE
