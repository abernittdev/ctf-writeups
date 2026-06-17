# picoCTF - Printer Shares

**Category**: General Skills
**Difficulty**: Easy

## Prompt

Oops! Someone accidentally sent an important file to a network printer—can you retrieve it from the print server?

The printer is on &lt;port&gt;.

you can try $ nc -vz &lt;host&gt; &lt;port&gt;

## Solution

We can optionally start by verifying the connection with `nc -vz` as suggested
in the prompt. If everything is set up correctly, we should get a message
containing the IP address (&lt;ip&gt;), port number, and transfer protocol used in the
connection.

We can also view the hints, which imply that the SMB protocol is in use in this
challenge. They also mention the tools `smbclient` and `smbutil`. With these
hints in mind, let's try connecting to the SMB server using `smbclient`. By
using the `-L` option, we can also view the shares on the server:

    smbclient -L <ip> -p <port> -N

Note that the `-N` option specifies that we are not going to supply a password.
This command returns the following results:

    	Sharename       Type      Comment
	---------       ----      -------
	shares          Disk      Public Share With Guests
	IPC$            IPC       IPC Service (Samba 4.19.5-Ubuntu)

Now that we know the name of a share to connect to, let's connect to it:

    smbclient //<ip>/shares -p <port> -N

Once we've connected, we should see a prompt indicating that we can now enter
commands. Let's start by listing the contents of this share (enter `?` to view a
list of avaiable commands):

    smb: \> ls
    .
    ..
    dummy.txt
    flag.txt

There's the `flag.txt` file that we were searching for. Let's download it using
the `get` command:

    smb: \> get flag.txt
    getting file \flag.txt of size 37 as flag.txt (0.1 KiloBytes/sec) (average 0.1 KiloBytes/sec)

Once we've downloaded the flag, we can exit the client with the `q` command.
Once we are back on our local shell, we can view the `flag.txt` file to retrieve
the flag.

**SOLVED**

## Notes

* The `-z` option for `nc` is used to check for scan for listening daemons
without sending any data.

* According to the [Server Message
Block](https://en.wikipedia.org/wiki/Server_Message_Block) page on Wikipedia,
<q>"Server Message Block is a communication protocol used to share files,
printers, serial ports, and miscellaneous communications between nodes on a
network.".</q>
