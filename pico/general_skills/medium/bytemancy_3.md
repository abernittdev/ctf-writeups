# picoCTF - bytemancy 3

**Category**: General Skills
**Difficulty**: Medium

## Prompt

Can you conjure the right bytes? The program's source code can be downloaded
here and the compiled spellbook binary can be downloaded here.

Connect to the program with netcat:

$ nc &lt;host&gt; &lt;port&gt;

## Solution

First, we'll download the source and the binary. Once that's done, we'll take a
look at the source file. We can see in the `main()` function that the program is
looking for the user to provide the addresses of a randomly selected three out
of four procedures from the `spellbook` elf binary file. If we are able to
correctly provide those 4-byte addresses, we will be sent the flag.

On lines 12 through 17, we can see the names of the list of procedures that the
program will be selecting from:

    SPELLBOOK_FUNCTIONS = [
        "ember_sigil",
        "glyph_conflux",
        "astral_spark",
        "binding_word",
    ]

Using this information, let's use the `objdump` utility on the `spellbook` file
to see if we can find the addresses to those procedures. We'll use the `-d`
option to display the disassembled code along with `grep` to single out the
procedures we are interested in:

    objdump -d spellbook | grep -e "ember_sigil" -e "glyph_conflux" -e
    "astral_spark" -e "binding_word"

This gives us the following output:

    08049176 <ember_sigil>:
    0804919a <glyph_conflux>:
    080491c1 <astral_spark>:
    080491e3 <binding_word>:
     8049233:	e8 3e ff ff ff       	call   8049176 <ember_sigil>
     8049247:	e8 4e ff ff ff       	call   804919a <glyph_conflux>
     804925b:	e8 61 ff ff ff       	call   80491c1 <astral_spark>
     804926f:	e8 6f ff ff ff       	call   80491e3 <binding_word>

The addresses of our four procedures are listed in the first four lines of the
output. With this in mind, there is one last obstacle we need to overcome. Note
the program prompt shown on lines 63-66:

    print(
        f"Each round, send me their *raw* 4-byte addresses "
        f"in little-endian form. {QUESTION_COUNT} correct answers unlock the flag."
    )

The program is looking for *raw* bytes, meaning that we can't just type in the
addresses as ASCII text. The issue is that we do not know the three procedures
the program will choose to ask for, nor do we know the order. This means we need
to find a way to interactively enter raw bytes into input. To do this, we'll
create a FIFO and connect the output end into the `nc` client and the input end
into a shell session.

First, we'll create the FIFO:

    mkfifo /tmp/f

To send the input, we'll use `echo -ne <bytes> > /tmp/f` in the second shell
session. However, once this command exits, it will close the write end of the
FIFO, meaning we won't be able to enter further input to answer the remaining
questions. To work around this, we'll create a new file descriptor for `/tmp/f`
that we can redirect to:
    
    exec 3&gt;/tmp/f

Next we'll connect to the server with `nc`, redirecting the output of our FIFO
as the input to `nc`.

    cat /tmp/f | nc <host> <port>

Once connected, we get our first prompt:

    [1/3] Send the 4-byte little-endian address for procedure 'glyph_conflux'.
    ==>

Based on our findings earlier, the address of this procedure is `0x0804919a`. To
input our answer, we'll open a second terminal and send these bytes in
little-endian order:

    echo -ne "\x9a\x91\x04\x08" >&3

After this, we'll be asked to enter the addresses for two more procedures. Once
we've successfully entered all three addresses, the server will respond with the
flag.

Once we are finished, we can close the file descriptor for `/tmp/f`:

    exec 3>&-

**SOLVED**

## Notes

More information about redirecting on the shell can be found in the [Bash
manual](https://www.gnu.org/software/bash/manual/bash.html#Redirections).
