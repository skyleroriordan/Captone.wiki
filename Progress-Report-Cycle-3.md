## This progress report is dedicated to challenges ten to thirteen.

### Challenge Ten
To deploy this challenge used the following command: `nohup bash -c 'while true; do echo "PASSWORD: NEXT_LEVEL_PASSWORD" | nc -lvnp 7788; done' > /dev/null 2>&1 &
disown`

<img src="https://github.com/user-attachments/assets/589e13a2-fbd6-427c-989c-b6f2c1ebe398" alt="IMG_6807" width="400">

To get the password, the user must scan foroprn ports, see that 7788 is open, and then open a listener on 127.0.0.1 to get the password

<img src="https://github.com/user-attachments/assets/5353993b-4794-4e9f-afd7-11660d147779" alt="IMG_6809" width="400">

### Challenge Eleven
For this challenge, I created 5 .txt files containing links to different sites. One of the files, todo.txt, contains a link to an Apache server with the password. 

<img src="https://github.com/user-attachments/assets/743badee-1213-4e72-8b38-ba76141196af" alt="IMG_6825" width="400">

The text file shows that there is a apache server running on the attacker's box which contains a hints page as well as the password

<img src="https://github.com/user-attachments/assets/a7ea435d-f090-4885-b026-b6c82d1060e6" alt="IMG_6827" width="400">


### Challenge Twelve
To deploy this challenge, I first started the capture using `tcpdump -i lo-w traffic9.pcap`

Then set up a simple HTTP server to leak the cleartext password. `mkdir /tmp/web` `cd /tmp/web` `echo 'Password: CorrectHorseBatteryStaple42!' > index.html` `python3 -m http.server 8080`

Then on another terminal, I ran `curl http://localhost:8080`

I then stopped the capture and set the permission of traffic9.pcap using `chmod 644 traffic9.pcap`

Now, using wireshark the user can find the password in the response body.

<img src="https://github.com/user-attachments/assets/151e1473-4b85-4525-80cc-21bd5add0613" alt="IMG_6833" width="400">


### Challenge Thirteen
For the final challenge, I created a file called note.txt that contains a simple A1Z26 cypher, which, when decoded, reads "Admins always forget what they type."

I then typed out echo NEXTLEVEL_PASSWORD = YOUWINUSMARTFUCK420

The attacker must run the command `cat ~/.bash_history`, which will show the password

<img src="https://github.com/user-attachments/assets/71576cc7-5d17-473d-a446-251fba193d23" alt="IMG_6810" width="400">