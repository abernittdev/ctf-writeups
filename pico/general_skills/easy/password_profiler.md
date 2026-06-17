# picoCTF - Password Profiler

**Category**: General Skills
**Difficulty**: Easy

## Prompt

We intercepted a suspicious file from a system, but instead of the password
itself, it only contains its SHA-1 hash. Using OSINT techniques, you are
provided with personal details about the target. Your task is to leverage this
information to generate a custom password list and recover the original password
by matching its hash.

Download the following files:

userinfo: Contains the personal details.

hash: Contains the SHA-1 hash of the password.

check\_password: Script to test passwords against the hash.

## Solution

If we view the hint for the challenge, we see a mention of the
[CUPP](https://github.com/Mebus/cupp) program, which may be helpful for finding
the solution. We'll start by downloading the CUPP program.

Once we've downloaded CUPP we can run it with `python3 cupp.py -i`, and then
supply it with the information provided in the `userinfo.txt` file.

    $ userinfo.txt
    First Name: Alice
    Surname: Johnson
    Nickname: AJ
    Birthdate: 15-07-1990
    Partner's Name: Bob
    Child's Name: Charlie

    $ python3 cupp.py -i
    > First Name: Alice
    > Surname: Johnson
    > Nickname: AJ
    > Birthdate (DDMMYYYY): 15071990


    > Partners) name: Bob
    > Partners) nickname:
    > Partners) birthdate (DDMMYYYY):


    > Child's name: Charlie
    > Child's nickname:
    > Child's birthdate (DDMMYYYY):


    > Pet's name:
    > Company name:


    > Do you want to add some key words about the victim? Y/[N]:
    > Do you want to add special chars at the end of words? Y/[N]:
    > Do you want to add some random numbers at the end of words? Y/[N]:
    > Leet mode? (i.e. leet = 1337) Y/[N]:

Once the password file `alice.txt` has been created, we can run the
`check_password.py` program. We can see by viewing the `check_password.py`
source code that it is expecting a password list file named `passwords.txt`.
Let's start by renaming our password file.

    mv alice.txt passwords.txt

We can then run the `check_password.py` program.

    python3 check_password.py

If everything has been done correctly, the program returns the flag.

**SOLVED**

## Notes

NONE
