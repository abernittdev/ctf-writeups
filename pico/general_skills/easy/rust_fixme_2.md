# picoCTF - Rust fixme 2

**Category**: General Skills
**Difficulty**: Easy

## Prompt

The Rust saga continues? I ask you, can I borrow that, pleeeeeaaaasseeeee?

Download the Rust code here.

## Solution

Let's download and unpack the challenge files:

    $ gunzip -q fixme2.tar.gz
    $ tar xf fixme2.tar

Once everything has been unpacked let's navigate to the challenge directory and
view its contents:

    $ cd fixme2
    $ ls -a
    .  ..  Cargo.lock  Cargo.toml  src

It looks like we are in the base directory for a Rust project. Let's see what
source code files are present:

    $ ls -a src
    .  ..  main.rs

The `main.rs` file is a Rust source code file. Let's view its contents in a text
editor.

We can see that there are several comments suggesting where the errors in this
file are. Let's go through them one by one:

Line 3:

    fn decrypt(encrypted_buffer:Vec<u8>, borrowed_string: &String){ // How do we
    pass values to a function that we want to change?

In Rust, a parameter must have the `&mut` qualifier to be a modifiable
reference. Let's make that change:

    fn decrypt(encrypted_buffer:Vec<u8>, borrowed_string: &mut String){

Line 34:

    let party_foul = String::from("Using memory unsafe languages is a: "); // Is
    this variable changeable?

In order for a value to be mutable, it must be declared with the `mut` keyword
as shown below:

    let mut party_foul = String::from("Using memory unsafe languages is a: ");

Line 35:

    decrypt(encrypted_buffer, &party_foul); // Is this the correct way to pass a
    value to a function so that it can be changed?

In conjunction with the change made on line 3, passing mutable references must
be explicitly stated. We can do that with the following change:

    decrypt(encrypted_buffer, &mut party_foul);

With those changes in place, let's return to the shell and run the program.

    cargo run

If everything was done correctly, the flag will be printed to the terminal.

**SOLVED**

## Notes

NONE
