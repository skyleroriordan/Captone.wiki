### Methodology


***


### Environment

* 2 Raspberry Pis running Kali on a microSD card.

* Device Model: Raspberry Pi 5

* OS: Kali Linux ARM Image for the Raspberry Pi 64-bit

### Environment Diagram
<img width="568" height="438" alt="{2E983834-5AC7-46B6-A344-8CE7B45758F2}" src="https://github.com/user-attachments/assets/28309ba2-e793-4864-8e7b-f1d570be32a6" />


***


### Account Table

| Account-Name | Password | Home-Pi | Acquisition |
| ------------ | -------- | ------- | --- |
| Kali | Kali | Attacker-Pi | Given |
| zero | zero | Target-Pi | Given |
| one | -------- | Target-Pi | Located on Previous Account |
| two | -------- | Target-Pi | Located on Previous Account |
| three | -------- | Target-Pi | Located on Previous Account |
| four | -------- | Target-Pi | Located on Previous Account |
| five | -------- | Target-Pi | Located on Previous Account |
| six | -------- | Target-Pi | Located on Previous Account |
| seven | -------- | Target-Pi | Located on Previous Account |
| eight | -------- | Target-Pi | Located on Previous Account |
| nine | -------- | Target-Pi | Located on Previous Account |
| ten | -------- | Target-Pi | Located on Previous Account |
| eleven | -------- | Target-Pi | Located on Previous Account |
| twelve | -------- | Target-Pi | Located on Previous Account |
| thirteen | -------- | Target-Pi | Located on Previous Account |

Attacker's will **ONLY** have access to the Attacker's Pi. To access accounts on the Target-Pi, they will use SSH.
The **Kali account** is the login information used to sign into the Attacker Pi.
After the password for thirteen is acquired, they will then try to acquire root.


***

### Challenge One
The password will be stored in a file named creds.txt, located in a directory, so players will need to use the `find `command. 

### Challenge Two
The password will be in one of the fifteen files in the directory. All of the files will have the text "wrong file, try again" besides the actual file that has the password. Using the word count command, you can save time and instantly find this file. Otherwise, you could just cat them one by one, but using the word count command will be much more beneficial for this challenge.

### Challenge Three
The password will be in a hidden file for this challenge. There will be a directory with two files. One file is called InHere, and the other one is called ActuallyInHere. If you run the `ls `command, it will only show one file. However, running ls -a will reveal the hidden file, which contains the password to move on to the next challenge.

### Challenge Four
The password will be in a file that has been tarred and zipped multiple times and must be decompressed to be readable. Commands such as `tar -xvf filename.tar` and `tar -zxvf filename.tar.gz` will be used. 

### Challenge Five
The password is going to be written out in binary. We are going to purposely space it out in groups of 4, with dashes connecting the groups and spaces indicating a separate set of 4. Students can then decide whether to convert the password directly from binary to ASCII to get the password, or use HEX and convert from Binary-Hex-ASCII.

### Challenge Six
The password will be hidden in one of several log files in /var/log/cybergames/. Most lines will look like regular log entries, but one line somewhere will contain the word SECRET followed by the password. 

###  Challenge Seven
In /home/encode_challenge/, there will be one file, note.txt, that appears to be random garbage. The content is actually a Base64-encoded string containing the password. `base64 -d`must be used to decode the password.

###  Challenge Eight
The challenge account’s home directory will contain a hidden .ssh directory with an id_rsa private key. Students can get to the next challenge using` ssh -i ~/.ssh/id_rsa nine@host`

###  Challenge Nine
The password is stored in /home/secret.txt, but the contents are clearly shifted (e.g., “Cnffjbeq vf FRPERG”).  Use Caesar/ROT13 and either use `tr, rot13`

###  Challenge Ten
One Raspberry Pi will be running a simple TCP service on a non-standard port (e.g., nc -lvp 4444 with a banner that prints the flag). Use nmap to discover the listening port.
Connect with nc <target_ip> <port> to receive the password.

### Challenge Eleven
There will be five text documents on the actual desktop. Opening one of these will reveal a URL, and when opened, the password will appear. This challenge is simple and is meant to gauge students' curiosity, as it will be there from the very beginning, and the last three challenges will be the hardest.

### Challenge Twelve
The student will find a network capture file called traffic.pcap. The capture will include several connections, but at least one will use a simple, clear-text protocol such as HTTP, FTP, or Telnet. In that traffic, either the credentials or the response body will contain the password. To solve the challenge, the student will open the PCAP in Wireshark.

### Challenge Thirteen
For this challenge, a file named README.txt says something like “Admins always forget what they typed…”  The trick is that the previous admin accidentally echoed the password on the command line while testing, so it ended up saved in the shell history. The student will need to think to inspect hidden files in the home directory, open .bash_history, and scroll through the past commands. Somewhere in that file, there will be a command like echo NEXT_LEVEL_PASSWORD > password.txt or a mistyped SSH line that includes the cleartext password right after the username.

***
### Knowledge Table
| Knowelege | Challege(s) |
| --------- | ----------- |
| Basic Linux CLI navigation (cd, ls, pwd, relative/absolute paths | 1,2,3,6,7,8,9,11,12,13|
| Searching for files with find | 1 |
| Reading and comparing file contents (cat, less, head, tail) | 2,3,6,7,9,11,13|
| Using wc to triage files | 3,8 |
| Working with compressed archives (tar, .tar.gz, extract options) | 4 |
| Number systems and text representation (binary, hex, ASCII) | 5 |
| Basic log analysis and pattern searching (log locations, grep, keywords) | 6 |
| Encoding/decoding data with Base64 (base64 -d) | 7 |
| SSH fundamentals and key-based authentication (.ssh, id_rsa, ssh -i) | 8 |
| Simple classical ciphers (Caesar/ROT13) and using tr/rot13 tools | 9 |
| Basic network scanning and service discovery (nmap, ports, TCP) | 10 |
| Using netcat as a simple client to interact with services (nc <ip> <port>) | 10 |
| Recognizing and using URLs / web browsers or curl/wget to retrieve content | 11 |
| Basic packet capture analysis with Wireshark (open .pcap, filter HTTP/FTP/Telnet, follow stream) | 12 |
| Understanding hidden files and directories (ls -a, dotfiles like .ssh, .bash_history | 3,8,13 |
| Inspecting shell history and realizing commands persist in .bash_history | 13 |


***

## Hands-On-Learning

### Part 1: 
Students are going to be creating an Ethernet cable from scratch in order to kick off this challenge. A guide video will be created that has a step-by-step guide on making the cable. Once the student has finished making their cable it will be tested for functionality. If the cable is able to support a connection then it means the cable was made properly. If the cable is unable to support a connection, it means there is an issue. Both students have to have a functional cable in order to move on to the second part.

### Part 2:
Students are going to be given the Raspberry Pi along with all the wires. Students are going to be plugging everything in accordingly so that they can begin the software part of the challenge. There will be extra wires that are not useful at all. Students will need to figure out what wires they need, and what wires they do not need. Students will know that they are done with this part once they have the Raspberry Pi up and running along with the login screen to Kali.


***

### Post Project/Cyber Games

A comprehensive guide detailing how to fully replicate our capstone project will be published after completion. This documentation will include all tools used, environment configuration steps, instructional resources, challenge explanations, and a summary of our research findings. Readers will be able to understand the reasoning behind each challenge, follow the setup from start to finish, and reproduce the exact environment on their own hardware. By making the project structure transparent and repeatable, we aim to help others learn core cybersecurity skills in a hands-on, progressive format similar to a Capture-the-Flag platform. Additionally, this documentation will be flexible enough to serve as a foundation for educators, hobbyists, or security clubs who wish to adapt or expand the challenges to suit their own curriculum or difficulty level.

Looking ahead, this project could be developed into a one-credit, entry-level cybersecurity class. With a few added modules—such as foundational networking concepts, guided practice labs, short assessments, or reflection activities—the challenge sequence could be transformed into a structured academic experience that fits within high school or early-college programs. The Raspberry Pi-based design makes the class cost-effective and accessible, while the progressive challenge format encourages problem-solving, persistence, and critical thinking. Whether implemented as an elective course, a summer workshop, or an after-school enrichment program, this capstone could help students gain early exposure to cybersecurity principles and build confidence in technical skills that prepare them for more advanced coursework or certifications.