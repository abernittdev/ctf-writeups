# picoCTF - Magikarp Ground Mission

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Do you know how to move between directories and read files in the shell? Start
the container, ssh to it, and then ls once connected to begin.a

Login via ssh as &lt;user&gt; with the password, &lt;password&gt; on the host
&lt;host&gt; and port &lt;port&gt;.a

## Solution

Let's start by connecting to the server with `ssh`:

    ssh <user>@<host> -p <port>

Once connected, we can enter the password provided in the prompt to
authenticate.

Once connected, let's check the contents of our current working directory.

    $ ls -a
    .  ..  1of3.flag.txt  instructions-to-2of3.txt

If we check the contents of `1of3.flag.txt` (try `cat 1of3.flag.txt`), we can
see that it contains a partial flag. Let's check `instructions-to-2of3.txt` to
find out how to get the next part:
    
    $ cat instructions-to-2of3.txt
    Next, go to the root of all things, more succinctly `/`

This instruction is telling us to go to the root directory `/`. Let's navigate
there and take another look around:

    $ cd /
    $ ls

Here we see another part of the flag in a file named `2of3.flag.txt` and another
instructions file named `instructions-to-3of3.txt`. Let's take note of this flag
part and then check the instructions file:

    $ cat instructions-to-3of3.txt
    Lastly, ctf-player, go home... more succinctly `~`

We can navigate to the home directly most succinctly with the plain command
`cd`. There we will find the last part of the flag in a file named
`3of3.flag.txt`.

We can get the full flag by copying the parts from all three of the flag files
or with the single command line:

    cat ~/drop-in/1of3.flag.txt /2of3.flag.txt ~/3of3.flag.txt | tr -d "\n"

This command line first concatenates all three flag files and then removes all
newlines in the result. The final output is the flag.

**SOLVED**

## Notes

NONE
