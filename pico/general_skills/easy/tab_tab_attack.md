# picoCTF - Tab, Tab, Attack

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Using tabcomplete in the Terminal will add years to your life, esp. when dealing
with long rambling directory structures and filenames.

Addadshashanammu.zip

## Solution

Let's start by loaded the zip file and unpacking it:

    unzip -q Addadshashanammu.zip

Based on the prompt, let's try navigating down each directory by using tab
completion. Start by typing `cd Add`. From there, we can press tab repeatedly
until we no longer get an autocompleted result. We can then press enter to
navigate to the destination directory.

    cd Addadshashanammu/Almurbalarammi/Ashalmimilkala/Assurnabitashpi/
    Maelkashishi/Onnissiralis/Ularradallaku/

Next, let's view the contents of this directory:

    $ ls -a
    .  ..  fang-of-haynekhtnamet  fang-of-haynekhtnamet.c

If we check out the contents of the source code file (the `.c` file), we see
that the program simply prints the flag. We can copy the flag from this file or
run the program directly:

    ./fang-of-haynekhtnamet

Either way, we've successfully acquired the challenge flag.

**SOLVED**

## Notes

NONE
