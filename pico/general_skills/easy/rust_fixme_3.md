# picoCTF - Rust fixme 3

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Have you heard of Rust? Fix the syntax errors in this Rust file to print the
flag!

Download the Rust code here.

## Solution

First, we'll download the challenge file and extract its contents:

    $ gunzip -q fixme3.tar.gz
    $ tar xf fixme3.tar

Once that's done, let's navigate to the challenge directory and view its
contents:

    $ cd fixme3
    $ ls -a
    .  ..  Cargo.lock  Cargo.toml  src

This appears to be a Rust project directory. Let's view the source code
directory:

    $ ls -a src
    .  ..  main.rs

The source code directory contains the single file `main.rs`. Let's view it in a
text editor. It appears that this code is trying to perform memory-unsafe
operations. Let's return to the shell and try running it to see if we get any
errors:

    cargo run

We get a compiler error pointing to line 31 complaining about a call to the
unsafe function `std::slice::from_raw_parts()`. To execute unsafe code in Rust,
we must surround it in a block marked as `unsafe`. The following `unsafe` block
encloses lines 23 to 33:

    unsafe {
        // Decrypt the flag operations
        let decrypted_buffer = xrc.decrypt_vec(encrypted_buffer);

        // Creating a pointer
        let decrypted_ptr = decrypted_buffer.as_ptr();
        let decrypted_len = decrypted_buffer.len();

        // Unsafe operation: calling an unsafe function that dereferences a raw pointer
        let decrypted_slice = std::slice::from_raw_parts(decrypted_ptr, decrypted_len);

        borrowed_string.push_str(&String::from_utf8_lossy(decrypted_slice));
    }

Once this change has been made, let's return to the shell once more and try to
run the program again:

    cargo run

If everything has been done correctly, the flag will be printed to the terminal.

**SOLVED**

## Notes

More information about unsafe code in Rust can be found in the [official
book](https://doc.rust-lang.org/book/ch20-01-unsafe-rust.html).
