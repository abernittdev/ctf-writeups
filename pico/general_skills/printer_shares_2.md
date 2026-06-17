# picoCTF - Printer Shares 2

**Category**: General Skills
**Difficulty**: Hard

## Prompt

A Secure Printer is now in use. I’m confident no one can leak the message
again... or can you?

two printers are on 56667, one private, one public.

you can try $ nc -vz &lt;host&gt; &lt;port&gt;

## Solution

First we'll perform the scan of the server:

    $ nc -vz <host> <port>
    Connection to <host> (<ipv4>) <port> port [tcp/*] succeeded!

Now that we know what the IP address for the server is, let's connect to it and
learn about its services with `smbclient`:

    $ smbclient -L <ipv4> -p <port> -N
    Sharename       Type      Comment
	---------       ----      -------
	shares          Disk      Public Share With Guests
	secure-shares   Disk      Printer for internal usage only
	IPC$            IPC       IPC Service (Samba 4.19.5-Ubuntu)

We see that the server contains two shares, `shares`, and `secure-shares`. Let's
see what happens if we try to connect to `secure-shares`:

    $ smbclient -L //<ipv4>/secure-shares -p <port> -N
    tree connect failed: NT_STATUS_ACCESS_DENIED

Access denied. Let's connect to the public `shares` share with this time:

    $ smbclient -L //<ipv4>/shares -p <port> -N
    Try "help" to get a list of possible commands.
    smb: \>

We're in! Let's get oriented within the server:

    smb: \> ls
      .                                   D        0  Mon Mar  9 17:29:06 2026
      ..                                  D        0  Mon Mar  9 17:29:06 2026
      content.txt                         N     1107  Wed Feb  4 16:22:17 2026
      kafka.txt                           N     1080  Wed Feb  4 16:22:17 2026
      notification.txt                    N      260  Wed Feb  4 16:22:17 2026

            65536 blocks of size 1024. 59856 blocks available

As we can see there are three text files in here. Let's grab them all and return
to the local shell (use the `?` command if necessary):

    smb: \> get content.txt
    getting file \content.txt of size 1107 as content.txt (5.6 KiloBytes/sec) (average 5.6 KiloBytes/sec)
    smb: \> get kafka.txt
    getting file \kafka.txt of size 1080 as kafka.txt (5.3 KiloBytes/sec) (average 5.4 KiloBytes/sec)
    smb: \> get notification.txt
    getting file \notification.txt of size 260 as notification.txt (1.2 KiloBytes/sec) (average 3.9 KiloBytes/sec)

Now that we're back on the local shell, let's view the contents of all the files
to see if we can find anything interesting.

Of particular interest is the message in the `notification.txt` file. It
mentions that the private printer is using the default password. Let's try to
connect to the private share again. This time, we'll try supplying it with
common default passwords:

    $ smbclient //<host>/secure-shares -p <port> --password=admin
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=password
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=admin123
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=password123
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=root
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=Password
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=printer
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=secure
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=secure-shares
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=123
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=1234
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=12345
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=123456
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=pass
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=picoctf
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=access
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=changeme
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=default
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=superuser
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=system
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=secret
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=public
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=letmein
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=smb
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=server
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=11111111
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=22222222
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=1111
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=2222
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=hello
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=PASSWORD
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=diamond
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=kafka
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=sysadm
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=qwerty
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=qwert
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=qwer
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=asdf
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=asd
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=factory
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=abc
    tree connect failed: NT_STATUS_ACCESS_DENIED
    $ smbclient //<host>/secure-shares -p <port> --password=abc123
    tree connect failed: NT_STATUS_ACCESS_DENIED

We aren't having any luck guessing the default password. It might be time to
automate this process.

**SOLVED**

## Notes

As of the time of writing, the [SecLists
repository](https://github.com/danielmiessler/SecLists/tree/master) maintains a
comprehensive collection of lists that can be used in security contexts.
