# picoCTF - i\_wanna\_b3\_a\_r0ck5tar

**Category**: General Skills
**Difficulty**: Medium

## Prompt

## Solution

Once we've downloaded the file (`lyrics.txt`) we can see that this is source
code for the esoteric Rockstar programming language. Using a search engine, we
visit their official website to learn about the language and use their online
interpreter.

Once we've gained access to an interpreter, let's copy the code in and run it:

    Unexpected 'is' at line 21 col 6: expected expression

    19: They are dazzled audiences
    20: Shout it!
    21: Rock is electric heaven
             ^
    22: Scream it!

It looks like line 21 is producing an error. This is because `Rock` is a keyword
and we are trying to assign to it. Let's change `Rock` to a valid variable name:

    the Rock is electric heaven

Once we've made the changes, we can try running it again. However, the terminal
shows no output. Inspecting the code from the beginning shows us that the
program is expecting input on lines 6 (`Listen to the music`) and line 9
(`Listen to the rhythm`). Following the logic, we see two if-statements that
control the flow of the program.

The first if-statement on line 7 (`If the music is a guitar`) looks for equality
in the variables `the music` and `a guitar`. The first variable (`the music`) is
assigned from input on line 6 (`Listen to the music`), and the second (`a
guitar`) can be found on line 3 in the statement (`A guitar is a six-string`).
This statement contains a "poetic literal" and assigns the value `10` to `a
guitar`. Thus, to make `the music` equal to `the guitar`, we need to provide the
value `10` as the first input value.

The second if-statement on line 10 (`If the rhythm without Music is nothing`)
subtracts `Music` from `the rhythm`. We can see the assignment to `Music` on
line 5 with the statement `Music is a billboard-burning razzmatazz!`. This
statement assigns the value `170` to `Music`. On line 9 (`Listen to the
rhythm`), we see that `the rhythm` is assigned a value from input. Thus, to
satisfy the condition for the second if-statement, we need to provide the value
`170` as the second input value.

Once we've run the program with those inputs, we get the following output:

    Keep on rocking!
    66
    79
    78
    74
    79
    86
    73

These look like hexadecimal ASCII codes. To decode these values, we'll first
place them in a text file (named `a`) for easy manipulation. Once that's done,
we can use the following command line to perform the conversion:

    cat a | xargs -I{} printf '\\\\x%x' {} | xargs -I{} echo -e {}

Once we've obtained the output, we can place it in between the braces of the
text "picoCTF{}" to obtain the flag.

**SOLVED**

## Notes

NONE
