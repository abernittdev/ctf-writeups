# picoCTF - Log Hunt

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Our server seems to be leaking pieces of a secret flag in its logs. The parts are scattered and sometimes repeated. Can you reconstruct the original flag?

Download the logs and figure out the full flag from the fragments.

## Solution

Once it is downloaded,  we can view the log file (`less server.log`) to
find that it contains many lines of mostly uninteresting information. Luckily,
the very first line contains `[1990-08-09 10:00:10] INFO FLAGPART: picoCTF{us3_`
which appears to be a part of the flag. Noting that this line is tagged with
`FLAGPART`, we may be able to search for other lines with that same tag to find
the rest of the flag:

    cat server.log | grep FLAGPART

This returns multiple lines of duplicated flag parts. Looking at the first
couple lines, we can see all flag parts and could easily construct the entire
flag by hand. As a bonus, let's use some tools to extract the flag directly:

    cat server.log | grep FLAGPART | cut -d " " -f 5 | uniq | tr -d "\n" |
    sed 's/}.*/}/' && echo ""

* `cat server.log`: Print all logs
* `grep FLAGPART` : Only print lines containing "FLAGPART"
* `cut -d " " -f 5`: Extract the log text only; omit all other information.
* `uniq`: Remove adjacent duplicated lines.
* `tr -d "\n"`: Remove all newline characters; concatenate all lines into a
single line.
* `sed `s/}.\*/}/': Remove all characters after the first "}"; only print the
first occurence of the flag.
* `echo ""`: Print a newline after the flag.

**SOLVED**

## Notes

NONE
