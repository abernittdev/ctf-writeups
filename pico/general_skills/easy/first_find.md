# picoCTF - First Find

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Unzip this archive and find the file named 'uber-secret.txt'

Download zip file

## Solution

Let's start by unzipped the challenge file and navigating to the challenge
directory:

    $ unzip -q files.zip
    $ cd files

Once we have navigated to the directory, we can use `ls` to find that it
contains several files and directories, each containing their own files and
directories. To find the `uber-secret.txt` file, the `find` utility will be
helpful:

    find -type f -name uber-secret.txt -exec less '{}' \;

The `-type f` option specifies that we are looking for files (as opposed to
directories, for example). The `-name uber-secret.txt` option specifies the name
of the file that we are looking for. The `-exec less '{}' \;` is optional; it
opens any found file using `less`.

(Note that the format for the `-exec` option is actually `-exec <command> {} ;`.
The single quotes around the braces and the backslash before the semi-colon are
necessary to prevent shell-expansion.)

Executing this command should open the file for viewing, revealing the flag.

**SOLVED**

## Notes

NONE
