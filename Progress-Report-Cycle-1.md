### This progress report is dedicated to documentation for challenges 5-9. 

***
### Challenge 5
I decided that the password CTDF-ASCII-12 would be used as the plaintext version. I then converted it into binary using an online tool and wrote it in the format with dashes. The password is _0100-0011 0101-0100 0100-0110 0010-1101 0100-0001 0101-0011 0100-0011 0100-1001 0100-1001 0010-1101 0011-0001 0011-0010_ 
To be decoded, the student will have to remove the dashes and then convert it into ASCII.

### Challenge 6
For this challenge, since the password is stored in /var/log, I had to create a group that only user five was a part of, so only they could view the logs. I used the commands `groupadd -f logread6`, `usermod -aG logread6 five.` I then created a fake log file called auth.log.2 and set the perms so user five can read it but not the other logs

### Challenge 7
For this challenge, I created a file in user six's home directory with the password in base64. Note.txt contains the line _UjNkMHgtOVFtWiFw_. If the student runs the command `base64 -d note.txt `, then it will display the password.

### Challenge 8
For this challenge I had to configure ssh keys using the following commands. ssh-keygen -t rsa -b 2048 -f /tmp/eight_id_rsa -N ""

sudo mkdir -p /home/eight/.ssh
sudo chmod 700 /home/eight/.ssh
sudo tee -a /home/nine/.ssh/authorized_keys < /tmp/eight_id_rsa.pub >/dev/null
sudo chmod 600 /home/eight/.ssh/authorized_keys
sudo chown -R eight:eight /home/eight/.ssh

sudo mkdir -p /home/seven/.ssh
sudo chmod 700 /home/seven/.ssh
sudo cp /tmp/seven_id_rsa /home/seven/.ssh/id_rsa
sudo chmod 600 /home/seven/.ssh/id_rsa
sudo chown -R seven:seven /home/seven/.ssh


### Challenge 9
For this challenge, I created a file called .secret.txt which contains the text `Cnffjbeq vf FRPERG`. To get the password, the command `tr 'A-Za-z' 'N-ZA-Mn-za-m' < .secret.txt` must be run.
