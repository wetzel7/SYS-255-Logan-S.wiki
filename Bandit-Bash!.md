Level 0-5

0.

<img width="633" height="134" alt="image" src="https://github.com/user-attachments/assets/da1b319b-5fbe-417e-8274-f91246349bf6" />


1.

<img width="815" height="186" alt="image" src="https://github.com/user-attachments/assets/95c4236d-4ed4-4f99-af95-ae244ce4b3ce" />


2. 

In Unix-like systems (like Linux), a leading dash (-) is conventionally used to indicate command-line options or flags. Many commands, such as cat, interpret a standalone dash as a special instruction, usually meaning to read from standard input (STDIN) rather than a file. 
Therefore, simply trying to read the file with a command like cat - will not work as intended; the system will wait for the user to type input on the screen instead of displaying the file's contents.

<img width="339" height="67" alt="image" src="https://github.com/user-attachments/assets/35229a10-9e1a-42e0-8c9b-5f62deb9bc63" />

3. 



Spaces are problematic in filenames because they're part of bash's default IFS (Internal Field Separator), which is used to separate tokens in a command line. That means that by default, when you use command an argument with spaces, the command will receive 4 arguments rather than 1 containing spaces.

It can be overcome by using \ before spaces or "" around the entire string

https://stackoverflow.com/questions/38572630/bash-function-for-escaping-spaces-in-filenames-before-opening-them

<img width="524" height="98" alt="image" src="https://github.com/user-attachments/assets/628b3717-7e5a-484a-8598-f96acec89daf" />

4. 

Key Takeaways: learn how to see all files in a directory, by using the -a (--all) argument to the ls command.
The password for the next level is stored in a hidden file in the inhere directory.

<img width="671" height="249" alt="image" src="https://github.com/user-attachments/assets/71619eab-e966-48ba-8df8-175af53a473f" />

5. 

Using the file command combined with the flag ./-file* to see the type of file/content in the file in a given directory

<img width="432" height="367" alt="image" src="https://github.com/user-attachments/assets/b3f721d0-18fa-4e8e-a123-a21a662f4c3a" />


Level 6-10

6. 

learn how to find a targeted file given a set of properties, by using the find command.

The password for the next level is stored in a file somewhere under the inhere directory and has all of the following properties: 

human-readable

1033 bytes in size

not executable

Command: find -type f -readable ! -executable -size 1033c

Alternative: find -size 1033c (go straight for the most distinguishing property out of all the ones listed; this works in this context only because there was only 1 file which was 1033 bytes in size)

Note: suffix 'c' is found after 1033 to specify the units to be bytes. The command will not work if no units were stated.

Note: optional to include a '.' (dot) after the find command and before specifying the type, to indicate that all directories and files are being searched.

<img width="742" height="521" alt="image" src="https://github.com/user-attachments/assets/f09e10da-2ce6-4d60-bfd7-7c34c78fb972" />

7.

The password for the next level is stored somewhere on the server and has all of the following properties:

    owned by user bandit7
    owned by group bandit6
    33 bytes in size

using the find command again, cd .. twice to navigate to the root folder(pwd should only return /). the command is 

find -user bandit7 -group bandit6 -size 33c

then find the only file not followed by permission denied

8.

The password for the next level is stored in the file data.txt next to the word millionth

using grep "millionth" data.txt showed me the line containing the password

<img width="370" height="91" alt="image" src="https://github.com/user-attachments/assets/e3b61710-80f3-4bbb-add0-a7be3f89af01" />

9.

learn how to search within a file given a set of criteria, by using the sort and uniq commands, in addition to piping within the terminal.
The password for the next level is stored in the file data.txt and is the only line of text that occurs only once.

    Command: cat data.txt | sort | uniq -u
    Note: -u argument indicates to print only the unique lines.
    File: data.txt


<img width="437" height="167" alt="image" src="https://github.com/user-attachments/assets/fecb2413-9681-45f8-9d7e-c5a41e6afbb5" />

10. 

learn how to search for strings within a file that does not contain only ASCII characters, by using the strings and grep command.
The password for the next level is stored in the file data.txt in one of the few human-readable strings, beginning with several ‘=’ characters.

<img width="354" height="180" alt="image" src="https://github.com/user-attachments/assets/7d815ac5-dc7d-4aa7-9ad2-35f5552ab86d" />

Level 11-15

11. 

base64 encoded, use base64 -d data.txt

-d is a flag used to tell base64 command to decode

<img width="450" height="117" alt="image" src="https://github.com/user-attachments/assets/e434ce58-61e9-4d71-81f1-2a98f5f0c496" />

12. 

decoding rot13 using tr, 

<img width="417" height="117" alt="image" src="https://github.com/user-attachments/assets/6c83761b-8625-4e1d-a059-1b9a3e50ae7f" />

13. (ELABORATE)

learn how to convert hexdump files and extract compressed files, using the xxd and various (de)compression utility commands respectively.

The password for the next level is stored in the file data.txt, which is a hexdump of a file that has been repeatedly compressed. For this level it may be useful to create a directory under /tmp in which you can work using mkdir. For example: mkdir /tmp/myname123. Then copy the datafile using cp, and rename it using mv (read the manpages!).

Step 1: First, make a new directory of your choice under /tmp. Next, copy data.txt to this new directory. There is no need to rename it in my opinion since I felt that I had to remember one more different file name to keep track of where I started.

Step 2: The file command would state data.txt as a file with ASCII text, but if you view the file contents, it is actually a hex dump. Command to convert the hexdump into binary: xxd -r data.txt > newdata.txt

Step 3: file newdata.txt shows us that the converted hexdump contains gzip compressed data. Using gunzip to unzip the gzip compressed data gives an error of unknown suffix -- ignored, because the file extension is .txt, which does not match what gunzip is looking for (which is .tar.gz). Hence, rename the file with mv newdata.txt newdata.tar.gz. Then, run gunzip newdata.tar.gz, which gives newdata.tar.

Step 4: file newdata.tar shows us that the file was compressed with bzip2. However, this file extension does not match what bunzip2 is looking for (which is .bz2). Hence, rename the file with mv newdata.tar newdata.bz2. Then, run bunzip2 newdata.bz2, which gives newdata.

Step 5: file newdata shows us that the file was compressed with gzip. Rename the file using mv newdata newdata.tar.gz to give the file the appropriate file extension. Run gunzip newdata.tar.gz to get newdata.tar.

Step 6: file newdata.tar shows us that the file was compressed with POSIX tar. Run tar -xf newdata.tar to get data5.bin. The -x parameter tells tar to extract the files, while the -f parameter tells tar the name and path of the compressed file.

Step 7: file data5.bin shows us that the file was compressed with POSIX tar. Run tar -xf data5.bin to get data6.bin.

Step 8: file data6.bin shows us that the file was compressed with bzip2. Rename the file with mv data6.bin data6.bz2. Run bunzip2 data6.bz2 to get data6.

Step 9: file data6 shows us that the file was compressed with POSIX tar. Run tar -xf data6 to get data8.bin. No need to rename data6 to data6.tar before running the tar command.

Step 10: file data8.bin shows us that the file was compressed with gzip. Rename the file using mv data8.bin data8.tar.gz. Run gunzip data8.tar.gz to get data8.tar.

Step 11: file data8.tar shows us that the file contains only ASCII text, which is the password to the next level.

File: data8.tar

<img width="465" height="58" alt="{1AD3E035-092A-4985-A762-C18C2BB5B77F}" src="https://github.com/user-attachments/assets/54a5f9d2-a52b-4b3a-bb42-57a67a85c9f9" />

FO5dwFsc0cbaIiH0h8J2eUks2vdTDwAn

14.

using scp to connect to the remote host, you can copy the ssh key to the local machine

     scp -P 2220 bandit13@bandit.labs.overthewire.org:sshkey.private .

     ssh -i sshkey.private -p 2220 bandit14@bandit.labs.overthewire.org

<img width="447" height="76" alt="{38B39589-9770-45C5-B253-5D18311F9A55}" src="https://github.com/user-attachments/assets/8b524343-d8e6-4d91-b7a2-9b6ae5b6c820" />


15. 

once in bandit 14, you can get the bandit 15 password by telnet localhost 30000 and entering the password for bandit14 (found in /etc/bandit_pass/bandit14)

<img width="416" height="228" alt="{28249697-FBBE-4045-9B2F-6E72462C42DE}" src="https://github.com/user-attachments/assets/4c0aa5e1-dd7a-4276-ae56-8f6c79b72706" />

Level 16-20

16. 

learn how to send data to another host using SSL encryption, using the openssl and s_client commands.
The password for the next level can be retrieved by submitting the password of the current level to port 30001 on localhost using SSL encryption.

     openssl s_client -connect localhost:30001

<img width="367" height="127" alt="{BA533F81-CE76-4FB3-B317-57B44BC4C368}" src="https://github.com/user-attachments/assets/216bf50e-e455-4d7f-a2af-bad46ae93376" />

17. 

using nmap to scan the supplied ports, we can use nmap -A -p31000-32000 to kick back the detailed information about the ports. the -A flag to nmap enables OS and version detection, script scanning, and traceroute.

it kicks back multiple open ports, however the one we are interested in is port 31790 as it is running ssl/unknown, not just echo

we can connect to this port using openssl s_client -connect localhost:31790 -ign_eof, and input the password for the current level to get the next level's RSA key

creating an rsa key on the host machine and using it to log in using ssh -i sshkey2.private bandit17@bandit.labs.overthewire.org -p 2220 (have to exit bandit16 because ssh from localhost is disabled to conserve resources

<img width="494" height="57" alt="image" src="https://github.com/user-attachments/assets/c3d3869d-7a87-49ec-a479-2bf60cfa7b0d" />

18. 

learn how to compare the contents of 2 files, using the diff command.

There are 2 files in the homedirectory: passwords.old and passwords.new. The password for the next level is in passwords.new and is the only line that has been changed between passwords.old and passwords.new.


The output of the diff command is dependent on the order of the parameters supplied to the command. If passwords.new is the second parameter, the second string that is printed in the output is the password for the next level.

<img width="511" height="145" alt="image" src="https://github.com/user-attachments/assets/1924e3f8-c551-4eaa-b547-0a7319759473" />


19. 

x2gLTTjFwMOhQ8oWNbMN362QKxfRqGlO

learn how to log in to a server via SSH without running .bash files (e.g. .bashrc and .bash_logout), using the ssh command with a set of parameters.

The password for the next level is stored in a file readme in the home directory. Unfortunately, someone has modified .bashrc to log you out when you log in with SSH.

use another shell instead of the standard one, as the exit system call is likely to have been automated via a script that is local to the shell being used

Command to log in to this level: ssh [bandit18@bandit.labs.overthewire.org](mailto:bandit18@bandit.labs.overthewire.org) -p 2220 -t /bin/sh

Note: -t parameter in the command forces pseudo-terminal allocation. /bin/sh is another kind of Unix shell. Thus, this command runs /bin/sh (not entirely sure if .bash files are executed, and then /bin/sh is executed, or the case where the .bash files are never executed, or some other case), preventing us from being logged out immediately upon a successful login.

Note: Upon successful login, we observe that each line begins with only a '$' symbol without any prefix such as the green-coloured "bandit18@bandit: $" which we would expect. The wall of welcome text by OverTheWire is also missing. These differences are due to .bash files not running because of the customised ssh command with the stated parameters.

Note: In this case, the last 2 lines in .bashrc are responsible for logging the user out immediately upon successful login.


cGWpMaKXVwDUNgPAVJbWYuGHVn9zl3j8


20.

use the setuid binary in the homedirectory. Execute it without arguments to find out how to use it. The password for this level can be found in the usual place (/etc/bandit_pass), after you have used the setuid binary.

logging in, we can see using ls there is a file called bandit20-do which is an elf file. 

The password for this level can be found in the usual place (/etc/bandit_pass), after you have used the setuid binary file.

./bandit20-do cat /etc/bandit_pass/bandit20


0qXahG8ZjOVMN9Ghs7iOWsCfZyXOUbYO