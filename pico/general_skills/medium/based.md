# picoCTF - Based

**Category**: General Skills
**Difficulty**: Medium

## Prompt

To get truly 1337, you must understand different data encodings, such as
hexadecimal or binary. Can you get the flag from this program to prove you are
on the way to becoming 1337?

Connect with nc &lt;host&gt; &lt;port&gt;.

## Solution

Let's begin by connecting to the server:

    $ nc <host> <port>
    Let us see how data is stored
    map
    Please give the 01101101 01100001 01110000 as a word.
    ...
    you have 45 seconds.....

We can use Python interactively to calculate this, but it is likely that we will
run out of time before we are able to make it through the challenge. To combat
the timer, we'll prepare a Python function that we import into an interactive
Python session to help answer these questions. After going through a couple of
attempts to see the types of strings that we would need to decode, we could
write the following script (named `decode.py`):

    def decode_string(s, encoding):
        match encoding:
            case "b":
                # Decode from binary
                base = 2
                num = s
            case "o":
                # Decode from octal
                base = 8
                num = s[1:]
            case "a":
                # Decode from ASCII hexadecimal
                return "".join([chr(int(s[i:i+2], 16)) for i in range(0, len(s), 2)])
            case _:
                return ""

        return chr(int(num, base))

    def d(s, encoding):
        nums = s.split()
        return "".join([decode_string(n, encoding) for n in nums])

With this written, let's open a second terminal session and start Python
interactively. Then, we'll import our function `d()`:

    $ python3
    >>> from decode import d

Now on the first terminal, we can restart the challenge and use Python to
perform the decodings:

    $ nc <host> <port>
    
Question 1:

    Please give the 01101101 01100001 01110000 as a word.
    ...
    you have 45 seconds.....

Answer 1:
    
    >>> d("01101101 01100001 01110000", "b")
    'map'

Question 2:

    Please give me the  o154 o151 o147 o150 o164 as a word.

Answer 2:

    >>> d("o154 o151 o147 o150 o164", "o")
    'light'

Question 3:
    
    Please give me the 6f76656e as a word.

Answer 3:

    >>> d("6f76656e", "a")
    'oven'

Once we've answered all three questions correctly, we get the following message
containing the flag:

    You've beaten the challenge
    Flag: [REDACTED]

**SOLVED**

## Notes

NONE
