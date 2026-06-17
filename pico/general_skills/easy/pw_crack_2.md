# picoCTF - PW Crack 2

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Can you crack the password to get the flag?

Download the password checker here
and you'll need the encrypted flag
in the same directory too.

## Solution

We'll start by downloaded both the script file and the encrypted flag file. Once
we've done that, let's view the contents of the script file (we could also view
the flag file if we were curious).

    less level2.py

We can see from that the script actually executes only two lines of code:

    flag_enc = open('level2.flag.txt.enc', 'rb').read()

and

    level_2_pw_check()

Of these, only `level_2_pw_check()` is interesting. If we look at its
definition, we can see that there is a "password check" used to decrypt the
file. The password consists of the characters `\0x64`, \0x65`, `\0x37`, and
`\0x36`. We can easily encode those values into characters by consulting a ASCII
table. Alternatively, the following command will also perform the conversion:

    $ echo -e "\x64\x65\x37\x36"
    de76

Now that we know the password we can run the script and retrieve the flag, or we
can use the following command line:

    echo -en "\x64\x65\x37\x36" | python3 level2.py

**SOLVED**

## Notes
