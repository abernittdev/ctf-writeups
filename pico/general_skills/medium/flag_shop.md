# picoCTF - flag\_shop

**Category**: General Skills
**Difficulty**: Medium

## Prompt

There's a flag shop selling stuff, can you buy a flag?

Source. Connect with nc &lt;host&gt; &lt;port&gt;.

## Solution

We'll start by downloading the source file and taking a look at its contents.

From a high-level perspective, the program is a REPL that simulates a store
where the user has some amount of credits (their "balance"). The user starts
with 1100 credits and the store sells fake flags, costing 900 credits each, and
a real flag, costing 100,000 credits. Normally, there is no way for the user to
increase the amount of credits they have. However, there are two key points
worth noting in the program:

1. Cost variables and the user's credits are stored in an `int`. Most commonly,
an `int` contains 32-bits for storage.
2. The user can buy an arbitrary number of fake flags in one transaction.

The section of code shown below (lines 36 to 42) is especially worth noting:

    scanf("%d", &number_flags);
    if(number_flags > 0){
        int total_cost = 0;
        total_cost = 900*number_flags;
        printf("\nThe final cost is: %d\n", total_cost);
        if(total_cost <= account_balance){
            account_balance = account_balance - total_cost;
            //...
        }
        //..
    }

The first thing to notice is that the program checks whether the user's account
balance (`account_balance`) is at least as much the total cost (`total_cost`) of
the transaction. If that is the case, the transaction goes through and
`total_cost` is subtracted from `account_balance`. Note that if `total_cost`
were negative, this would actually *increase* the user's account balance.
However, a check is in place to make sure that the number of purchased flags is
positive, so we can't enter a negative number of flags to manipulate the value
of `total_cost`. However, since `int` objects typically only use 32 bits, we
could *overflow* the integer and cause it to wrap around and become negative.

To exploit this, we first need to note that with 32 bits, and integer can only
store values within the range [-2\*\*31, 2\*\*31 - 1]. That means we would need
to exceed the value 2,147,483,647 in order to cause an overflow. Since fake
flags cost 900 credits each, we would need to buy `ceil((2**31-1) / 900)` flags
to cause the overflow. This comes out to 2,386,093 flags, which would result in
a total cost of 2,147,483,700 credits. This overflows by an amount equal to
`2147483700 % (2**31)`, or 52. Once everything has been accounted for, the
total cost will be `-2**31 + 52`, or -2,147,483,596. Once again, since we are
*subtracting* this value from the user's balance, the result is that the balance
will be *increased*.

There is one final cavaet, however. Line 8 in `store.c` contains the statement
`int account_balance = 1100;`. Since we are starting with a value of 1100 in the
account balance, the calculation `account_balance - total_cost` would be
equivalent to `1100 - (-2,147,483,596)`, or 2,147,484,696. This value is
actually greater than the maximum value that a 32-bit integer can hold, so we
get another overflow, resulting in a balance of -2,147,482,600. To prevent this,
we need to overflow the `total_cost` integer by at least 1100. Our previous flag
count overflowed it by 52, so we only need to purchase two additional flags to
overflow it by an amount greater than 1100. This brings us to a total of
`2386093 + 2`, or 2,386,095 flags.

(We can calculate that our final balance after this transaction will be
`1100 - (-2**31 + (2386095*900 % 2**31))`, or 2147482896.)

With our calculations in place, let's connect to the server:

    $ nc <host> <port>
    Welcome to the flag exchange
    We sell flags

    1. Check Account Balance

    2. Buy Flags

    3. Exit

     Enter a menu selection
    2
    Currently for sale
    1. Defintely not the flag Flag
    2. 1337 Flag
    1
    These knockoff Flags cost 900 each, enter desired quantity
    2386095

    The final cost is: -2147481796

    Your current balance after transaction: 2147482896

It worked! All that's left is to buy the real flag:

    Welcome to the flag exchange
    We sell flags

    1. Check Account Balance

    2. Buy Flags

    3. Exit

     Enter a menu selection
    2
    Currently for sale
    1. Defintely not the flag Flag
    2. 1337 Flag
    1
    These knockoff Flags cost 900 each, enter desired quantity
    2386095

    The final cost is: -2147481796

    Your current balance after transaction: 2147482896

    Welcome to the flag exchange
    We sell flags

    1. Check Account Balance

    2. Buy Flags

    3. Exit

     Enter a menu selection
    2
    Currently for sale
    1. Defintely not the flag Flag
    2. 1337 Flag
    2
    1337 flags cost 100000 dollars, and we only have 1 in stock
    Enter 1 to buy one1
    YOUR FLAG IS: [REDACTED]

**SOLVED**

## Notes

NONE
