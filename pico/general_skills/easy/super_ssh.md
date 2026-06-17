# picoCTF - Super SSH

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Using a Secure Shell (SSH) is going to be pretty important.

Can you ssh as &lt;user&gt; to &lt;host&gt; at port &lt;port&gt; to get the
flag?

You'll also need the password &lt;password&gt;. If asked, accept the fingerprint
with yes.

If your device doesn't have a shell, you can use: <https://webshell.picoctf.org>

If you're not sure what a shell is, check out our Primer:
<https://primer.picoctf.com/#_the_shell>

## Solution

Let's start by connecting to the server using `ssh`:

    ssh <user>@<host> -p <port>

Once we've connected, we are given the flag before being disconnected.

**SOLVED**

## Notes

NONE
