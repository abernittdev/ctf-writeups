# picoCTF - PW Crack 4

**Category**: General Skills
**Difficulty**: Medium

## Prompt

Can you crack the password to get the flag?

Download the password checker here and you'll need the encrypted flag and the
hash in the same directory too.

There are 100 potential passwords with only 1 being correct. You can find these
by examining the password checker script.

## Solution

First we'll downloaded the all of files and view the password checker script,
`level4.py`. Based on lines 27-30, we see that the program is expecting a
password from input which it will use to create a hash. That hash is then
compared to the correct password's hash:

    user_pw = input("Please enter correct password for flag: ")
    user_pw_hash = hash_pw(user_pw)
    
    if( user_pw_hash == correct_pw_hash ):
        ...

Note that the `hash_pw()` function from line 18 is being used to calculate the
password hashes.

Lines 32 and 33 show us that if the hashes match, the program will print the
flag:

    decryption = str_xor(flag_enc.decode(), user_pw)
    print(decryption)

Line 15 tells us that the correct password's hash is in the `level4.hash.bin`
file:

    correct_pw_hash = open('level4.hash.bin', 'rb').read()

Finally, the comment at the bottom on line 43 tells us that the correct password
is one of the strings in the list on line 45.

Since the password list and the hash function are already present, we are simply
going to modify the source code file to complete the challenge.

The first change we are going to make is to move the password list,
`pos_pw_list` from line 45 to line 17, just below the `correct_pw_hash`
variable.

Next, we're going to rewrite the `level_4_pw_check()` function. The rewritten
version is shown below:

    def level_4_pw_check():
        for pw in pos_pw_list:
            user_pw_hash = hash_pw(pw)
            if user_pw_hash == correct_pw_hash:
                user_pw = pw
                break
        else:
            print("The correct password could not be found")
            return

        decryption = str_xor(flag_enc.decode(), user_pw)
        print(decryption)

This rewritten version iterates through the list of possible passwords,
calculating their hashes and comparing them with the correct password hash until
a match is found. Once that's done, the string used to generate the matching
hash (i.e. the "password") is used to decrypt the flag. Once the flag is
decrypted, it's printed to the screen. All that's left is to run the script:

    $ python3 level4.py
    [REDACTED]

**SOLVED**

## Notes

NONE
