### This progress report documents challenges 5-9. 

***
### Challenge 5
I decided to use the password CTDF-ASCII-12 as the plaintext. I then converted it to binary using an online tool and wrote it in the dash-separated format. The password is _0100-0011 0101-0100 0100-0110 0010-1101 0100-0001 0101-0011 0100-0011 0100-1001 0100-1001 0010-1101 0011-0001 0011-0010_ 

<img src="https://github.com/user-attachments/assets/cddd2b93-c553-4352-8e05-776d856ef7c3" alt="IMG_6695" width="400">

To decode, the student will have to remove the dashes and convert them to ASCII.

<img src="https://github.com/user-attachments/assets/5c0e9bcc-3b8b-44a4-8390-9bea7f444241" alt="IMG_6696" width="400">

### Challenge 6
For this challenge, since the password is stored in /var/log, I had to create a group that only user five was a part of, so only they could view the logs. I used the commands `groupadd -f logread6`, `usermod -aG logread6 five.` I then created a fake log file called auth.log.2 and set the perms so user five can read it, but not the other logs

<img src="https://github.com/user-attachments/assets/a5494e18-8d62-4eb9-8c9c-6b9967884a68" alt="IMG_6697" width="400">

### Challenge 7
For this challenge, I created a file in user six's home directory with the password in base64. Note.txt contains the line _UjNkMHgtOVFtWiFw_. If the student runs the command `base64 -d note.txt`, it will display the password.

<img src="https://github.com/user-attachments/assets/6e0acdd4-c62f-4827-929a-f20501cd5215" alt="IMG_6698" width="400">

### Challenge 8
For this challenge, I had to configure SSH keys using the following commands: `ssh-keygen -t rsa -b 2048 -f /tmp/eight_id_rsa -N ""`
`mkdir -p /home/eight/.ssh`
`chmod 700 /home/eight/.ssh`
`tee -a /home/nine/.ssh/authorized_keys < /tmp/eight_id_rsa.pub >/dev/null`
`chmod 600 /home/eight/.ssh/authorized_keys`
`chown -R eight:eight /home/eight/.ssh`
`mkdir -p /home/seven/.ssh`
`chmod 700 /home/seven/.ssh`
`cp /tmp/seven_id_rsa /home/seven/.ssh/id_rsa`
`chmod 600 /home/seven/.ssh/id_rsa`
`chown -R seven:seven /home/seven/.ssh`

<img src="https://github.com/user-attachments/assets/0e740f46-9573-47db-b90e-a367ed014ed5" alt="IMG_6700" width="400">

### Challenge 9
For this challenge, I created a file called .secret.txt which contains the text `Cnffjbeq vf FRPERG`. To get the password, the command `tr 'A-Za-z' 'N-ZA-Mn-za-m' < .secret.txt` must be run.

<img src="https://github.com/user-attachments/assets/1ef21e7d-9073-4856-9c99-d2bbf896d4c4" alt="IMG_6699" width="400">

