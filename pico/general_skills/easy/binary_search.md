# picoCTF - Binary Search

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Want to play a game? As you use more of the shell, you might be interested in
how they work! Binary search is a classic algorithm used to quickly find an item
in a sorted list. Can you find the flag? You'll have 1000 possibilities and only
10 guesses.

Cyber security often has a huge amount of data to look through - from logs,
vulnerability reports, and forensics. Practicing the fundamentals manually might
help you in the future when you have to write your own tools!

You can download the challenge files here:

challenge.zip

ssh -p &lt;port&gt; &lt;host&gt;

Using the password &lt;password&gt;. Accept the fingerprint with yes, and ls
once connected to begin. Remember, in a shell, passwords are hidden!

## Solution

Once we unzip the challenge (`unzip challenge.zip`), we can navigate to the
challenge script with:

    cd home/ctf-player/drop-in

This directory contains a `guessing_game.sh` script which we can run:

    ./guessing_game.sh

Once the script is running we are prompted to guess a number:

    Welcome to the Binary Search Game!
    I'm thinking of a number between 1 and 1000.
    Enter your guess:

(Note that we can view the script to confirm that the number is randomly
generated, so we are forced to figure out the number manually). The most
efficient way to determine the number is to emulate a binary search. This search
is done by initially guessing the value in the middle. Since the number is
between 1 and 1000, the middle value would be (1 + 1000)/2 = 500.5 => 500:

    Enter your guess: 500
    Higher! Try again.

In this case, the actual number is higher, so we've narrowed the possible range
down to 501 to 1000. If the actual number was lower, the range would be 1 to
499\. In either case, we would continue to guess the middle value until the
correct number has been found. In this case, the new middle value is (501 +
1000)/2 = 750.5 => 750:

    Enter your guess: 750
    Lower! Try again.

(501 + 749)/2 = 625

    Enter your guess: 625
    Lower! Try again.

(501 + 624)/2 = 562.5 => 562

    Enter your guess: 562
    Lower! Try again.

(501 + 562)/2 = 531.5 => 531

    Enter your guess: 531
    Higher! Try again.

(531 + 562)/2 = 546.5 => 546

    Enter your guess: 546
    Lower! Try again.

(531 + 545)/2 = 538

    Enter your guess: 538
    Higher! Try again.

(539 + 545)/2 = 542

    Enter your guess: 542
    Higher! Try again.

(543 + 545)/2 = 544
    
    Enter your guess: 544
    Lower! Try again.

(543 + 543)/2 = 543

    Enter your guess: 543
    Here's your flag: <flag>

**SOLVED**

## Notes

NONE
