# picoCTF - Rust fixme 1

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Have you heard of Rust? Fix the syntax errors in this Rust file to print the
flag!

Download the Rust code here.

## Solution

We'll start by downloading the source code. Once that's done, we'll have to
unzip and extract the challenge files:

    $ gunzip -q fixme1.tar.gz
    $ tar xv fixme.tar

From there, let's navigate to the challenge directory and take a look around:

    $ cd fixme1
    $ ls -a
    .  ..  Cargo.lock  Cargo.toml  src

Next let's navigate to the `src` directory and check its contents:

    $ cd src
    $ ls -a
    .  ..  main.rs

We found a Rust source file (`.rs` files are Rust source code files). Let's view
the file first in a text editor.

We can see that there are several comments hinting at the issues in the source
code. Let's go through them one at a time:

Line 5:

    let key = String::from("CSUCKS") // How do we end statements in Rust?

Statements in Rust always end in a semicolon. We can fix this line by adding a
semicolon to the end of the statement.

Line 18:

    ret; // How do we return in rust?

Rust uses the `return` keyword (not `ret`) to return from functions. We can fix
this line by changing "ret" to "return".

Line 25:

    ":?", // How do we print out a variable in the println function?

Rust uses the `{}` characters as placeholders for variables in the input string
when using `println!()`. We can fix this line by replacing `":?"` with `"{}"`.

Once we've made the changes, we can return to the base directory (`cd ..`) and
run the Cargo command `cargo run` to build and run the program. If everything
has been done correctly, the flag will be printed to the terminal.

**SOLVED**

## Notes
