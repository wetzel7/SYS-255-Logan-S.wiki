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


Level 16-20