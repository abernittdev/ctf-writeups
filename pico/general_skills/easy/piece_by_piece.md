# picoCTF - Piece by Piece

**Category**: General Skills
**Difficulty**: Easy

## Prompt

After logging in, you will find multiple file parts in your home directory.
These parts need to be combined and extracted to reveal the flag.

SSH to &lt;host&gt;:&lt;port&gt; and login as &gt;username&lt; with password
&lt;password&gt;.

## Solution

Let's start by connecting to the challenge server with `ssh`:

    ssh ssh://<username>@<host>:<port>

Once we are connected, we can authenticate ourselves using the password provided
in the challenege prompt.

Once we are granted access, we can check the home directory with `ls` to find a
file named `instructions.txt`. Since it appears that we do not have access to
`less`, let's read the contents with `cat instructions.txt`. The file contains
the following instructions:

    Hint:

    - The flag is split into multiple parts as a zipped file.
    - Use Linux commands to combine the parts into one file.
    - The zip file is password protected. Use this "supersecret" password to extract the zip file.
    - After unzipping, check the extracted text file for the flag.

First, let's combine the partial files into a single file:

    $ cat part_a{a..e} > data

Once this is done, we can verify that we indeed have a zipped file:

    $ file data
    data: Zip archive data, at least v1.0 to extract

This tells us that we have a file that was compressed using the `zip` utility.
We can extract the data with `unzip`.

    $ unzip data
    Archive:  data
    [data] flag.txt password: supersecret
     extracting: flag.txt

Finally, we can read the flag file to retrieve the flag with `cat flag.txt`.

**SOLVED**

## Notes

NONE
