# picoCTF - binhexa

**Category**: General Skills
**Difficulty**: Easy

## Prompt

How well can you perfom basic binary operations?

Start searching for the flag here nc &lt;host&gt; &lt;port&gt;

## Solution

Let's start by connecting to the challenge:

    nc <host> <port>

Once we connect, we are greeted with a welcome message and are prompted to
answer a binary math question:

    Welcome to the Binary Challenge!"
    Your task is to perform the unique operations in the given order and find
    the final result in hexadecimal that yields the flag.

    Binary Number 1: 00111110
    Binary Number 2: 11000011


    Question 1/6:
    Operation 1: '<<'
    Perform a left shift of Binary Number 1 by 1 bits.

We can use an online binary calculator, an interactive `python3` session, or
manual calculation to determine the answer to this question:

    Enter the binary result: 011111100
    Correct!

The next question:

    Question 2/6:
    Operation 2: '>>'
    Perform a right shift of Binary Number 2 by 1 bits .
    Enter the binary result: 01100001
    Correct!

The next question:

    Question 3/6:
    Operation 3: '*'
    Perform the operation on Binary Number 1&2.
    Enter the binary result: 10111100111010
    Correct!

The next question:

    Question 4/6:
    Operation 4: '+'
    Perform the operation on Binary Number 1&2.
    Enter the binary result: 100000001
    Correct!

The next question:

    Question 5/6:
    Operation 5: '&'
    Perform the operation on Binary Number 1&2.
    Enter the binary result: 00000010
    Correct!

The next question:

    Question 6/6:
    Operation 6: '|'
    Perform the operation on Binary Number 1&2.
    Enter the binary result: 11111111
    Correct!

The final question:

    Enter the results of the last operation in hexadecimal: ff

    Correct answer!
    The flag is: <flag>

**SOLVED**

## Notes

NONE
