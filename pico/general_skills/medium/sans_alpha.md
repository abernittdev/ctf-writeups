# picoCTF - SansAlpha

**Category**: General Skills
**Difficulty**: Medium

## Prompt

The Multiverse is within your grasp! Unfortunately, the server that contains the
secrets of the multiverse is in a universe where keyboards only have numbers and
(most) symbols.

ssh -p &lt;port&gt; &lt;user&gt;@&lt;host&gt;

Use password: &lt;password&gt;

## Solution

We'll begin by connecting to the server with `ssh` using the password provided
in the prompt. Once we're connected, let's take a look around our working
directory:

    $ ls -a
    SansAlpha: Unknown character detected

Based on the prompt, we only have access to numbers and symbols (we can also
verify this by trying to type in various letters). Since we are unable to use
letters, we have to find a different way to enter commands. Bash's shell
expansion features may prove helpful here. In particular, using the `*`
expansion is one way we can view the names that exist within our current
directory:

    $ *
    bash: blargh: command not found

It worked! We expanded the `*` character into the names found within the
current directory. Using this, let's create a variable that holds an array of
each name so we can try invoking them one at a time:
    
    $ \_0=(\*)

We can use this variable to invoke each name in the directory. Let's try the
names one-by-one:

    $ ${_0[1]}
    bash: on-calastran.txt: command not found
    $ ${_0[2]}

Since the second command gave no output, we know we've reached the last item in
the directory. Using these strings, we can construct a command and place it in a
variable:

    $ _1=${_0[0]}
    $ _2=${_0[1]}

Now `$_1` contains `blargh`, and `$_2` contains `on-calastran.txt`. Let's take
some substrings from these two values to create our command:

    $_3=${_1:1:1}${_2:7:1}

Since `${_1:1:1}` is the character `l`, and `${_2:7:1}` is the character `s`,
our variable `$_3` contains the string `ls`. Let's test it to see if it works:

    $ $_3
    blargh    on-calastran.txt

Now we have a way to invoke the `ls` command. Just for good measure, lets add
the `-a` option to it as well.

    $ _4="$_3 ${_2:2:1}${_1:2:1}"    
    $ $_4
    .  ..  .bashrc    .cache    blargh    on-calastran.txt

It would be helpful if we had a command that could read the contents of files.
For that, we can construct the `cat` command in a similar way:

    $ _5=_5=${_2:3:2}${_2:8:1}
    $ $_5 $_0
    cat: blargh: Is a directory

We can use this command to check the contents of `on-calastran.txt`, although it
doesn't contain anything relevant to the challenge. Instead, we'll check the
contents of the `blargh` directory:

    $ $_4 $_0
    .  ..  flag.txt  on-alpha-9.txt

We've found the `flag.txt` file! Let's create a variable containing the name
`flag.txt` so we can use our `cat` command on it:

    $ _6=($($_4 $_0))
    $ $_5 $_0/${6[2]}

As a result of this command, the flag is printed to the terminal.

**SOLVED**

## Notes

The sections on [shell
parameters](https://www.gnu.org/software/bash/manual/bash.html#Shell-Parameters)
and [shell
expansions](https://www.gnu.org/software/bash/manual/bash.html#Shell-Expansions)
in the Bash manual provide information that is useful for completing this
challenge.
