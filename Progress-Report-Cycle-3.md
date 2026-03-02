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
To deploy this challenge, I first had to create a web server that would send a password for capture in Wireshark. These are the commands used:

Create a protected directory:
`sudo mkdir -p /var/www/html/secret`

`sudo chown -R www-data:www-data /var/www/html/secret`

Created a file that contains the “password”:
`echo "PASSWORD_FOR_TWELVE=CorrectHorseBatteryStaple42!" | sudo tee /var/www/html/secret/flag.txt >/dev/null`

Enabled Basic Auth:
`sudo a2enmod auth_basic`

`sudo systemctl restart apache2`

Created an htpasswd user:
`sudo apt install -y apache2-utils`

`sudo htpasswd -cb /etc/apache2/.htpasswd ctfuser Winter2026PcapPass!`

Added an auth config for the directory:
`sudo tee /etc/apache2/conf-available/secret-auth.conf >/dev/null <<'EOF'
<Directory "/var/www/html/secret">
    AuthType Basic
    AuthName "Restricted"
    AuthUserFile /etc/apache2/.htpasswd
    Require valid-user
</Directory>
EOF`

`sudo a2enconf secret-auth`

`sudo systemctl reload apache2`

start capture: `tcpdump -i etho0 -w /tmp/traffic.pcap`

Then, in another terminal: `curl -u ctfuser:Winter2026PcapPass! http://127.0.0.1/secret/flag.txt`

Stop tcpdump and reload Apache2

Then move the pcap where user eleven can find it: `mv /tmp/traffic.pcap /home/eleven/traffic.pcap`

`chown eleven:eleven traffic.pcap`

`chmod 644 traffic.pcap`

Now, using wireshark the user can find the password in the response body 

### Challenge Thirteen
For the final challenge, I created a note called note.txt, which contains a simple A1Z26 cypher that, when decoded, reads "Admins always forget what they type."

I then typed out echo NEXTLEVEL_PASSWORD = YOUWINUSMARTFUCK420

The attacker must run the command `cat ~/.bash_history`, which will show the password
![IMG_6810](https://github.com/user-attachments/assets/71576cc7-5d17-473d-a446-251fba193d23)
