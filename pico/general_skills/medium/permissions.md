# picoCTF - Permissions

**Category**: General Skills
**Difficulty**: Medium

## Prompt

Can you read files in the root file?

The system admin has provisioned an account for you on the main server:

ssh -p &lt;port&gt; &lt;host&gt;

Password: &lt;password&gt;

Can you login and read the root file?

## Solution

Once we've connected, let's try and view the contents of the root directory, as
suggested by the prompt:

    $ ls -a /
    .   .dockerenv  boot       dev  home  lib32  libx32  mnt  proc  run   srv  tmp  var
    ..  bin         challenge  etc  lib   lib64  media   opt  root  sbin  sys  usr

Here we see a `challenge` directory that might be worth inspecting. Let's view
the contents of that directory next:

    $ ls -a /challenge
    ls: cannot open directory '/challenge/': Permission denied

We don't have read permissions for the `/challenge` directory. Let's take a
closer look at its permissions:

    $ ls -ld /challenge
    d--------- 1 root root 27 Aug  4  2023 /challenge

No one, including the root user, has any permissions for this directory. Perhaps
we aren't intended to access that directory for this challenge. Looking back at
the prompt, it specifically mentions reading files in the `root` file. This
could be referring to the `/root` directory. Let's check its permissions:

    $ ls -ld /root
    drwx------ 1 root root 23 Aug  4  2023 /root

Unlike the `/challenge` directory, this directory can be accessed, but only by
the root user. Let's check our `sudo` priveleges for this user:

    $ sudo -l
    User picoplayer may run the following commands on challenge:
        (ALL) /usr/bin/vi

This shows us that we can run `/usr/bin/vi` as root. With that in mind, let's
try to read the files in the `/root` directory. However, since we don't know
which files actually exist in the `/root` directory, let's first try reading the
directory data directly to see if we can learn more:

    $ sudo /usr/bin/vi /root

The most interesting portion of this file is shown below:

    ./
    .vim/
    .bashrc
    .flag.txt
    .profile

This lists the contents of the directory, from which we can see a `.flag.txt`
file. All that's left is to read the contents of that file:

    $ sudo /usr/bin/vi /root/.flag.txt

With this, we are able to obtain the flag.

**SOLVED**

## Notes

The directory data contains human-readable information, including the directory
contents.
