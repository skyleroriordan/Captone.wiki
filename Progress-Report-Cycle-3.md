### Challenge Ten
To deploy this challenge used the following command: `nohup bash -c 'while true; do echo "PASSWORD: NEXT_LEVEL_PASSWORD" | nc -lvnp 7788; done' > /dev/null 2>&1 &
disown`
![IMG_6807](https://github.com/user-attachments/assets/589e13a2-fbd6-427c-989c-b6f2c1ebe398)
To get the password, the user must scan foroprn ports, see that 7788 is open, and then open a listener on 127.0.0.1 to get the password
![IMG_6809](https://github.com/user-attachments/assets/5353993b-4794-4e9f-afd7-11660d147779)

### Challenge Eleven
For this challenge, I created 5 .txt files containing links to different sites. One of the files, todo.txt, contains a link to an Apache server with the password. 
![IMG_6825](https://github.com/user-attachments/assets/743badee-1213-4e72-8b38-ba76141196af)
The text file shows that there is a apache server running on the attacker's bo,x which contains a hints page as well as the password
![IMG_6827](https://github.com/user-attachments/assets/a7ea435d-f090-4885-b026-b6c82d1060e6)


### Challenge Twelve
To deploy this challenge, I first started the capture using `tcpdump -i eth0 -w traffic5.pcap`
![IMG_6832](https://github.com/user-attachments/assets/b91ac900-5376-44a0-ad9d-0810dd63aa2f)


I then generated some normal traffic: `curl http://example.com`, `ping google.com`, `wget http://neverssl.com`

Then set up a simple HTTP server to leak the cleartext password. `mkdir /tmp/web` `cd /tmp/web` `echo 'Password: CorrectHorseBatteryStaple42!' > index.html` `python3 -m http.server 8080`

Then on another terminal, I ran `curl http://localhost:8080`

I then stopped the capture and set the permission of traffic5.pcap using `chmod 644 traffic5.pcap`

Now, using wireshark the user can find the password in the response body 

### Challenge Thirteen
For the final challenge, I created a note called note.txt, which contains a simple A1Z26 cypher that, when decoded, reads "Admins always forget what they type."

I then typed out echo NEXTLEVEL_PASSWORD = YOUWINUSMARTFUCK420

The attacker must run the command `cat ~/.bash_history`, which will show the password
![IMG_6810](https://github.com/user-attachments/assets/71576cc7-5d17-473d-a446-251fba193d23)
