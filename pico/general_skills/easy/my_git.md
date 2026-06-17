# picoCTF - MY GIT

**Category**: General Skills
**Difficulty**: Easy

## Prompt

I have built my own Git server with my own rules!
You can clone the challenge repo using the command below.
git clone &lt;url&gt;
Here's the password: &lt;password&gt;
Check the README to get your flag!

## Solution

Once the challenge repository has been cloned, we can view the `README.md` file with the command line `less challenge/README.md`.

The `README.md` file informs us that a `flag.txt` file pushed by `root:root@picoctf` will be updated with the flag. That is, the file must be pushed by a user named "root" with the email "root@picoctf".

This can be achieved by altering the local configuration for this repository. This can be done with the command `git config --local`:

    git config --local user.name root
    git config --local user.email root@picoctf

<aside>
Alternatively, the `.git/config` file can be directly edited to add these configurations. To do this, open the file using a text editor and add the following lines:

    [user]
        name = root
        email = root@picoctf
<aside>

You can confirm that the configuration was updated by entering the command line `git config --list`. Make sure that the lines `user.name=root` and `user.email=root@picoctf` are both present.

Now, let's create the `flag.txt` file and push it to the remote repository:

    touch flag.txt
    git add flag.txt
    git commit -m "created flag.txt"
    git push

Once this is done we get a handful of messages from the remote server, one of which contains the flag:

    remote: Author matched and flag.txt found in commit...
    remote: Congratulations! You have successfully impersonated the root user
    remote: Here's your flag: <flag>

**SOLVED**

## Notes

* Information about configuring git can be found on the man pages (`man git config` or `git help config`). The book [Pro Git]("https://git-scm.com/book/en/v2") is another useful resource for learning about git.
