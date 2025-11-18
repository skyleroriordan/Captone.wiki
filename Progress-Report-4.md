### Summary of Work
* We finished developing all 10-13 challenges (see [Methodology](https://github.com/skyleroriordan/Captone/wiki/Methodology)) for our capstone and began drafting a timeline. See [Spring-Semester-Timeline](https://github.com/skyleroriordan/Captone/wiki/Spring%E2%80%90Semester%E2%80%90Timeline) for things that need to be done for next semester to finish this capstone.

### Challenge Ten
One Raspberry Pi will be running a simple TCP service on a non-standard port (e.g., nc -lvp 4444 with a banner that prints the flag). Use nmap to discover the listening port. Connect with nc <target_ip> to receive the password.

### Challenge Eleven
There will be five text documents on the actual desktop. Opening one of these will reveal a URL, and when opened, the password will appear. This challenge is simple and is meant to gauge students' curiosity, as it will be there from the very beginning, and the last three challenges will be the hardest.

### Challenge Twelve
The student will find a network capture file called traffic.pcap. The capture will include several connections, but at least one will use a simple, clear-text protocol such as HTTP, FTP, or Telnet. In that traffic, either the credentials or the response body will contain the password. To solve the challenge, the student will open the PCAP in Wireshark.

### Challenge Thirteen
For this challenge, a file named README.txt says something like “Admins always forget what they typed…” The trick is that the previous admin accidentally echoed the password on the command line while testing, so it ended up saved in the shell history. The student will need to think to inspect hidden files in the home directory, open .bash_history, and scroll through the past commands. Somewhere in that file, there will be a command like echo NEXT_LEVEL_PASSWORD > password.txt or a mistyped SSH line that includes the cleartext password right after the username.

## We also created a table for our challenges that lays out the knowledge being tested for each one.

### Knowledge Table
| Knowelege | Challege(s) |
| --------- | ----------- |
| Basic Linux CLI navigation (cd, ls, pwd, relative/absolute paths | 1, 2, 3, 6, 7, 8, 9, 11, 12, 13|
| Searching for files with find | 1 |
| Reading and comparing file contents (cat, less, head, tail) | 2, 3,6, 7, 9, 11, 13|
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
| Understanding hidden files and directories (ls -a, dotfiles like .ssh, .bash_history | 3, 8, 13 |
| Inspecting shell history and realizing commands persist in .bash_history | 13 |

