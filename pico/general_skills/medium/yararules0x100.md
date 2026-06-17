# picoCTF - YaraRules0x100

**Category**: General Skills
**Difficulty**: Medium

## Prompt

Dear Threat Intelligence Analyst,

Quick heads up - we stumbled upon a shady executable file on one of our
employee's Windows PCs. Good news: the employee didn't take the bait and flagged
it to our InfoSec crew.

Seems like this file sneaked past our Intrusion Detection Systems, indicating a
fresh threat with no matching signatures in our database.

Can you dive into this file and whip up some YARA rules? We need to make sure we
catch this thing if it pops up again.

Thanks a bunch!

The suspicious file can be downloaded here. Unzip the archive with the password
picoctf.

Once you have created the YARA rule/signature, submit your rule file as follows:

socat -t60 - TCP:standard-pizzas.picoctf.net:53560 < sample.txt

(In the above command, modify "sample.txt" to whatever filename you use).

When you submit your rule, it will undergo testing with various test cases. If
it successfully passes all the test cases, you'll receive your flag.

## Solution

First, let's download and unzip the file (`suspicious.exe`). Once we've obtained
the file, let's start investigating it so we can write some YARA rules to detect
it. We'll begin by figuring out what type of file it is:

    $ file suspicious.exe
    suspicious.exe: PE32 executable (GUI) Intel 80386, for MS Windows, UPX
    compressed, 3 sections

The first thing worth noting is that the file is a PE32 executable. Using a
search engine, let's learn more about the format of that file type. The first
thing we learn is that a PE (portable executable) file contains the following
sections:

1. MS-DOS 2.0 Compatible EXE Header
2. unused
3. OEM Identifier
4. MS-DOS 2.0 Stub Program and Relocation Table
5. unused
6. PE Header (aligned on 8-byte boundary)
7. Section Headers
8. Image Pages

One fact of particular interest is that the location `0x3c` contains a 4-byte
value representing the offset into the file where the PE signature can be found.
The PE signature is always equal to `PE\0\0`. If we reference the actual file
(`xxd suspicious.exe | less`), we can see that this is true. Let's add this rule
to our YARA rules file (named `rules.yar`):

    rule IsPE {
        condition:
            // Check the offset specified at offset 0x3c for the signature.
            // The PE signature is "PE\0\0"
            uint32(uint32(0x3c)) == 0x00004550
    }

The next thing worth noting is the COFF Header, which comes immediately after
the PE signature. The "Characteristics" field, located at an offset of 18 bytes
in the table, is particularly interesting. It contains several flags providing
information about the PE, such as whether it's executable. If the file is
executable, it will have the `0x0002` flag set in that field. Let's add this
rule to our file next:

    rule PEIsExecutable {
        condition:
            IsPE and
            // Check for the IMAGE_FILE_EXECUTABLE_IMAGE flag in "Characteristics"
            // field of the COFF File Header.
            // This flag has the value 0x0002.
            // The field is at an offset of 18 bytes within the header.
            uint16(uint32(0x3c) + 4 + 18) & 0x0002 == 0x0002
    }

Now we have rules to identify an executable PE file, but nothing that is
characteristic of `suspicious.exe` specifically. Let's try seeing if we can find
any distinguishing features within the file. To do this, we'll look through the
file contents using `strings suspicious.exe | less`. Out of all of the strings,
a block of XML stuck out in particular:

    <?xml version='1.0' encoding='UTF-8' standalone='yes'?>
    <assembly xmlns='urn:schemas-microsoft-com:asm.v1' manifestVersion='1.0'>
      <trustInfo xmlns="urn:schemas-microsoft-com:asm.v3">
        <security>
          <requestedPrivileges>
            <requestedExecutionLevel level='asInvoker' uiAccess='false' />
          </requestedPrivileges>
        </security>
      </trustInfo>
    </assembly>

Let's add a rule that looks for these strings:

    rule SuspiciousStrings {
        strings:
            // Strings found within the executable.
            $ = "<?xml version='1.0' encoding='UTF-8' standalone='yes'?>" wide ascii
            $ = "<assembly xmlns='urn:schemas-microsoft-com:asm.v1' manifestVersion='1.0'>" wide ascii
            $ = "<trustInfo xmlns=\"urn:schemas-microsoft-com:asm.v3\">" wide ascii
            $ = "<security>" wide ascii
            $ = "<requestedPrivileges>" wide ascii
            $ = "<requestedExecutionLevel level='asInvoker' uiAccess='false' />" wide ascii
            $ = "</requestedPrivileges>" wide ascii
            $ = "</security>" wide ascii
            $ = "</trustInfo>" wide ascii
            $ = "</assembly>" wide ascii
        condition:
            all of them

With these rules in place, let's try submitting our `rules.yar` file to the
challenge server:

    $ socat -t60 - <host>:<port> < rules.yar
    Status: Failed
    False Negatives Check: Testcases passed!
    False Positives Check: Testcase failed. Your rule generated a false positive.
    Stats: 3 testcase(s) passed. 1 failed. 60 testcase(s) unchecked. 64 total testcases.
    Pass all the testcases to get the flag.

The feedback is telling use that our rules generated a false positive. This
means we need to be more specific with out rules. Going back to our `strings`
output, we can see that this executable relies on a handful of DLL files. Let's
add those DLLs to our rules:

    rule SuspiciousDLL {
        strings:
            $ = "ADVAPI32.dll" wide ascii
            $ = "api-ms-win-crt-convert-l1-1-0.dll" nocase wide ascii
            $ = "api-ms-win-crt-heap-l1-1-0.dll" nocase wide ascii
            $ = "api-ms-win-crt-locale-l1-1-0.dll" nocase wide ascii
            $ = "api-ms-win-crt-math-l1-1-0.dll" nocase wide ascii
            $ = "api-ms-win-crt-runtime-l1-1-0.dll" nocase wide ascii
            $ = "api-ms-win-crt-stdio-l1-1-0.dll" nocase wide ascii
            $ = "GDI32.dll" nocase wide ascii
            $ = "KERNEL32.DLL" nocase wide ascii
            $ = "SHELL32.dll" nocase wide ascii
            $ = "USER32.dll" nocase wide ascii
            $ = "VCRUNTIME140.dll" nocase wide ascii
        condition:
            all of them
    }

With these rules in place, let's see where we are with the test cases:

    $ socat -t60 - <host>:<port> < rules.yar
    Status: Failed
    False Negatives Check: Testcases passed!
    False Positives Check: Testcase failed. Your rule generated a false positive.
    Stats: 3 testcase(s) passed. 1 failed. 60 testcase(s) unchecked. 64 total testcases.
    Pass all the testcases to get the flag.

It looks like we got the same false positive as before. Let's continue looking
for distinguishing features of the executable to isolate.

The file size is another characteristic that may be worth checking for. Recall
that the output of `file` notified us that this file is UPX compressed.
According to their official website, UPX is capable of reducing the size of
executables by 50% to 70%. That means without compression, the `suspicious.exe`
file is predicted to be anywhere from 2 to 3 times larger. With that in mind,
let's make a rule to check for the various possible file sizes. First, let's
check the file size of `suspicious.exe` as-is:

    $ stat -c %s suspicious.exe
    26624

This tells us that the file is 26,624 bytes (about 26KB). If we multiply this by
2 we get 53,248, and if we multiply it by 3 we get 79,872. When checking for the
file size, we will consider a range of about +/-5% to provide some leeway in the
case of variations in compression amounts or small additions or removals of
bytes from the executable. This gives us two ranges to check for: [25KB, 28KB]
and [50KB, 84KB]. Let's add a rule for this:

    rule SuspiciousSize {
        condition:
            (filesize > 25KB and filesize < 28KB) or
            (filesize > 50KB and filesize < 84KB)
    }

With this new rule in place, let's try the tests again:

    $ socat -t60 - <host>:<port> < rules.yar
    Status: Failed
    False Negatives Check: Testcases passed!
    False Positives Check: Testcase failed. Your rule generated a false positive.
    Stats: 3 testcase(s) passed. 1 failed. 60 testcase(s) unchecked. 64 total testcases.
    Pass all the testcases to get the flag.

We're still failing the same test as before. Let's look for some more strings
that may be unique to this file. Referring back to the output of `strings
suspicious.exe`, the following strings seem like good candidates:

    OpenProcessToken
    LookupPriv
    YaraRules0x100
    InitializeSListHea
    GetProcAddress
    LoadLibraryA

Lets add these strings to the `SuspiciousStrings` rule and try the tests again:

    $ socat -t60 - <host>:<port> < rules.yar
    Status: Failed
    False Negatives Check: Testcases passed!
    False Positives Check: Testcase failed. Your rule generated a false positive.
    Stats: 7 testcase(s) passed. 1 failed. 56 testcase(s) unchecked. 64 total testcases.
    Pass all the testcases to get the flag.

Although we haven't passed all of the tests, we've finally cleared the test we
were failing previously. We are still getting false positives, which means we
still need to be more specific with our rules.

If we check the hexdump again (`xxd suspicious.exe | less`), we can see several
groups of bytes that are repeated a noticably high number of times. These bytes
are:

    c4ff 3012
    c3ff ca9f
    ffff

Let's make a rule to capture these patterns:

    rule SuspiciousBytes {
        strings:
            $hex1 = { C4 FF 30 12 }
            $hex2 = { C3 FF CA 9F }
            $hex3 = { FF FF }
        condition:
            for all of ($hex1, $hex2) : ( # > 400 ) and
            #hex3 > 800
    }

Then we'll test again with these new rules:

    $ socat -t60 - <host>:<port> < rules.yar
    Status: Failed
    False Negatives Check: Testcases passed!
    False Positives Check: Testcase failed. Your rule generated a false positive.
    Stats: 7 testcase(s) passed. 1 failed. 56 testcase(s) unchecked. 64 total testcases.
    Pass all the testcases to get the flag.

Once again, we've failed the same test. After some testing, however, it turns
out that the server is only testing *a single* rule. Through trial and error, we
arrived at the following rule:

    rule Test {
        strings:
            $s = "GetProcAddress" wide ascii

            $hex1 = { C4 FF 30 12 }
            $hex2 = { C3 FF CA 9F }
            $hex3 = { FF FF }
        condition:
            $s and
            for all of ($hex1, $hex2) : ( # > 400 ) and
            #hex3 > 800
    }

If we send it to the server...

    $ socat -t60 - <host>:<port> < rules.yar
    Status: Passed
    Congrats! Here is your flag: [REDACTED]

We were finally able to get the flag and complete the challenge.

**SOLVED**

## Notes

More can be learned about YARA on from the [VirusTotal documentation
page](https://docs.virustotal.com/docs/what-is-yara).

Information about the UPX packer can be found on their
[website](https://upx.github.io/).
