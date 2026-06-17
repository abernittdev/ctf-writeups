# picoCTF - PW Crack 3

**Category**: General Skills
**Difficulty**: Medium

## Prompt

Can you crack the password to get the flag?

Download the password checker here and you'll need the encrypted flag and the
hash in the same directory too.

There are 7 potential passwords with 1 being correct. You can find these by
examining the password checker script.

## Solution

We'll start by downloaded all of the challenge files. Once that's done, we'll
view the `level3.py` script.

Checking the `level3_pw_check()` function on line 26, we can see that the
program takes user input as a password and calculates a hash of the input using
the hash function `hash_pw()` on line 18. That hash is then compared with the
hash of the correct password (defined on line 15) and, if they match, the flag
is printed. The comment at the bottom of the script on line 42 tells us that the
correct password is one of the strings found in the list on line 44.

Since the password list, hash function, and the correct password hash all
already exist within this script, we'll simply modify this script to complete
the challenge.

We'll start by moving the password list `pos_pw_list` from line 44 to line 17,
just below the `correct_pw_hash` variable. Once that's done, we'll rewrite the
`level_3_pw_check()` function as shown below:

    def level_3_pw_check():
        for pw in pos_pw_list:
            pw_hash = hash_pw(pw)
            if pw_hash == correct_pw_hash:
                user_pw = pw
                break
        else:
            print("The correct password could not be found")
            return

        decryption = str_xor(flag_enc.decode(), user_pw)
        print(decryption)

The rewritten function loops through the list of possible passwords and
calculates hashes from the passwords until a hash matching the correct password
hash is found. We then use the password that generated the matching hash to
decrypt the flag. Once the flag is decrypted, it is printed to standard output.

All that's left to complete the challenge is to run the script:

    $ python3 level3.py

**SOLVED**

## Notes

NONE
