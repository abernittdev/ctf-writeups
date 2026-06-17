# picoCTF - PW Crack 5

**Category**: General Skills
**Difficulty**: Medium

## Prompt

Can you crack the password to get the flag?

Download the password checker here and you'll need the encrypted flag and the
hash in the same directory too. Here's a dictionary with all possible passwords
based on the password conventions we've seen so far.

## Solution

First, we'll download all the files then start by viewing the code for the
password checker. On lines 27-30 we can see that the program is reading a
password from the user and comparing the hash of that password to the hash of
the correct password:

    user_pw = input("Please enter correct password for flag: ")
    user_pw_hash = hash_pw(user_pw)

    if( user_pw_hash == correct_pw_hash ):
        ...

Lines 32 and 33 show us that if we enter the password correctly, the flag will
be printed as a result:

    decryption = str_xor(flag_enc.decode(), user_pw)
    print(decryption)

Furthermore, line 15 tells us that the hash of the correct password is in the
file `level5.hash.bin`:

    correct_pw_hash = open('level5.hash.bin', 'rb').read()

Lastly, we can see in the `hash_pw()` function on line 21 that the program is
using the md5 hash function to encrypt the password:

    m = hashlib.md5()

In order to find the password, we will use the provided `dictionary.txt` file to
generate hashes to compare to the hash of the correct password. If a matching
hash is found, we will be able to deduce the correct password (this is known as
a rainbow table attack).

The script to do this (named `crack.py`) is shown below:

    import hashlib

    rainbow = open("dictionary.txt", "r").read().splitlines()
    target_hash = open("level5.hash.bin", "rb").read()

    for pw in rainbow:
         pw_hash = hashlib.md5(pw.encode()).digest()
         if pw_hash == target_hash:
             print(f"Match found: {pw}")
             break
    else:
        print("No match found")


Now we just need to run it to get the password:
    
    $ python3 crack.py
    Match found: 7e5f

Now that we have the password, we can run the `level5.py` program to get the
flag:

    $ python3 level5.py
    Please enter correct password for flag: 7e5f
    Welcome back... your flag, user:
    [REDACTED]


**SOLVED**

## Notes

NONE
