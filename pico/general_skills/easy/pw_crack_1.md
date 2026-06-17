# picoCTF - PW Crack 1

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Can you crack the password to get the flag?

Download the password checker here
and you'll need the encrypted flag
in the same directory too.

## Solution

We'll start by downloading the password checker and encrypted flag. Once that's
done we can view the script (and the encrypted flag file, if we are curious).

    less level1.py

We can see that the script executes only two lines of code:

    flag_enc = open('level1.flag.txt.enc', 'rb').read()

and

    level_1_pw_check()

If we view the definition of the `level1_pw_check()` function, we can see that
it checks for a password from input before printing the flag. The line of
particular interest is:

    if( user_pw == "1e1a"):

Here we can see that the password is "1e1a". From here we have two options:

1. Run the script and enter the password to obtain the flag.
2. Modify the script by removing the password check and replacing the `user_pw`
argument in `decryption = str_xor(flag_enc.decode(), user_pw)` (line 21) with
the password "1e1a".

No matter which option is chosen, we can run the script to obtain the flag.

**SOLVED**

## Notes

NONE
