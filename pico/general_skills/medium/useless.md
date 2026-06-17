# picoCTF - useless

**Category**: General Skills
**Difficulty**: Medium

## Prompt

There's an interesting script in the user's home directory

The work computer is running SSH. We've been given a script which performs some
basic calculations, explore the script and find a flag.

Hostname: &lt;host&gt; Port: &lt;port&gt; Username: &lt;user&gt; Password:
&lt;password&gt;

## Solution

After we've connected to the device via `ssh`, we find a file named `useless` in
the user's home directory. Let's start by viewing the contents of that file:

    #!/bin/bash
    # Basic mathematical operations via command-line arguments

    if [ $# != 3 ]
    then
      echo "Read the code first"
    else
            if [[ "$1" == "add" ]]
            then
              sum=$(( $2 + $3 ))
              echo "The Sum is: $sum"

            elif [[ "$1" == "sub" ]]
            then
              sub=$(( $2 - $3 ))
              echo "The Substract is: $sub"

            elif [[ "$1" == "div" ]]
            then
              div=$(( $2 / $3 ))
              echo "The quotient is: $div"

            elif [[ "$1" == "mul" ]]
            then
              mul=$(( $2 * $3 ))
              echo "The product is: $mul"

            else
              echo "Read the manual"

            fi
    fi

We can see from the code that the script looks for 3 command line arguments --
and operation and two operands -- and prints the result of the operation. The
final `else` statement in the main block is interesting, however:

    else
      echo "Read the manual"

    fi

This suggests that this script has a manual. Let's try to view it:

    man useless

At the bottom of that man page, we find the flag.

**SOLVED**

## Notes

NONE
