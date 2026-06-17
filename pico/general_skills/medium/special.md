# picoCTF - Special

**Category**: General Skills
**Difficulty**: Medium

## Prompt

Don't power users get tired of making spelling mistakes in the shell? Not
anymore! Enter Special, the Spell Checked Interface for Affecting Linux. Now,
every word is properly spelled and capitalized... automatically and
behind-the-scenes! Be the first to test Special in beta, and feel free to tell
us all about how Special streamlines every development process that you face.
When your co-workers see your amazing shell interface, just tell them: That's
Special (TM)

Start your instance to see connection details.

ssh -p &lt;port&gt; &lt;user&gt;@&lt;host&gt;

The password is &lt;password&gt;

## Solution

Once we've connected, let's try viewing the contents of the working directory:

    $ ls
    Is
    sh: 1: Is: not found

As communicated in the prompt, the shell automatically applied auto-correction
and autocapitalization to our input. Let's try inputting some words to get a
feel for how this shell transforms our input:

    $ spell checked interface
    Spell checked interface
    sh: 1: Spell: not found

Based on this input, the shell appears to only capitalize the first word. Maybe
we can use this to our advantage to gain access to our usual commands:

    $ echo; echo test
    Echo echo test
    sh: 1: Echo: not found

Unfortunately, the shell seems to sanitize our input of semi-colons, rendering
this method ineffective.

Perhaps we could place commands into a shell variable and invoke them using
parameter expansion:

    $ _1=ls
    _1=ls
    $ $_1
    $_1

It looks like this shell isn't expanding variables either, so we'll have to find
another way.

Next let's try to get some text into a file and see if we can find a way to
manipulate that text to execute some commands:

    $ ~ 2>f
    ~ of
    sh: 1: /home/ctf-player: Permission denied

Once again, our attempt has been averted by the auto-correction feature. Let's
try using some other shell expansions:

    $ /???
    Absolutely not paths like that, please!
    $ *
    *
    sh: 1: blargh: not found

So the `?` filename expansion failed, but the `*` file expansion was successful.
It's not immediately obvious how this may be helpful, so let's continue
experimenting. We'll test command substitution next:

    $ $(ls)
    $(ls)
    sh: 1: blargh: not found

It worked! Let's see if we can find out more about the `blargh` file:

    $ $(ls -l blargh)
    Pals al blargh)
    sh: 1: Syntax error: ")" unexpected

It seems like the previous success was a fluke. Once again the auto-correction
feature has thwarted us. Let's go back to the `*` expansion and see we can learn
more about the directory structure:

    $ */*
    */*
    sh: 1: blargh/flag.txt: Permission denied

We've found the flag file! Let's try using command substitution to print it's
contents:

    $ $(<*/*)
    $(<*/*)
    sh: 1: cannot open */*: No such file

For some reason, the filename expansion isn't working inside of the command
substitution. Let's try typing the name of the file in directly:

    $ $(<blargh/flag.txt)
    $(<blargh/flag.txt)

We didn't get an error, and it doesn't look like the shell altered out input,
but for some reason the contents of `blargh/flag.txt` wasn't printed to
standard output.

At this point, we should start to consider exactly *how* the auto-correct system
works. Let's construct some inputs to test out its functionality:

    $ .cat
    Cat
    sh: 1: Cat: not found
    $ Cat cat ./blargh/flag.txt
    Cat cat ./blargh/flag.txt
    sh: 1: Cat: not found
    $ ./echo asdf
    Echo asif
    sh: 1: Echo: not found
    $ 123asd
    123asd
    sh: 1: 123asd: not found
    $ ;cat
    Cat
    sh: 1: Cat: not found
    $ ;
    ;
    sh: 1: Syntax error: ";" unexpected.
    $ Cat ;
    Cat ;
    sh: 1: Cat: not found


The last two tests in particular are very interesting. They show us that the
semi-colon character is not automatically purged. Also, the inputs `./echo` and
`;cat` being converted to `Echo` and `Cat` respectively is cause for suspicion
that the inputs are being corrected on a *per word* basis. These tests also
showed us that the path `./blargh/flag.txt` is *not* corrected and left as is.
With these discoveries in mind, let's try another input:

    $ cat ; cat ./blargh/flag.txt
    Cat ; cat ./blargh/flag.txt
    sh: 1: Cat: not found
    [REDACTED]

With this command, we finally got the flag to be printed to the terminal!

**SOLVED**

## Notes

When working with a new, unknown system, it is worth taking time to see how it
responds to user inputs to gain an understanding of how it works and how it can
be exploited.
