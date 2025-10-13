### Methodology Draft

Note: Each challenge, as well as the diagram, will be filled out as we work.

***


### Environment
4 Raspberry Pis that are using a bootable Kali on a USB. Exact versions will be provided in the Methodology. One Pi will be used as the target.

### Accounts
Several Kali Accounts will be used

- One account per challenge will be created
- A general user account will be created for each Raspberry Pi
- One root account that is the user's goal to gain access to via CTF (Capture the Flag) challenges

### Environment Diagram

***

### Hardware Setup

Part 1: 
Students are going to be creating an Ethernet cable from scratch in order to kick off this challenge. A guide video will be created that has a step-by-step guide on making the cable. Once created, they will be tested, and if the cable passes the tester, only then will they be able to move on to setting up their Kali using a Raspberry Pi. Otherwise, the Students will have to make another wire and start from scratch. 

Part 2:
Students are going to be setting up Kali on a Raspberry Pi. The Raspberry Pi and bootable Kali will be provided. Once this is done, they can begin the software part of the challenge and start with challenge one. 

### Challenge One
The password will be stored in a file named creds.txt, located in a directory, so players will need to use the find command. 

### Challenge Two
The password will be in one of the fifteen files that are in a directory. All of the files will have the text "wrong file, try again" besides the actual file that has the password. Using the word count command you can save time and instantly find this file. Otherwise you could just cat them one by one, but using the word count command will be much for beneficial for this challenge.

### Challenge Three
The password will be in a hidden file for this challenge. There will be a directory which will have two files. One file is called InHere, and the other one is called ActuallyInHere. If you run the ls command it will only show the one file, but if you run ls -a it will reveal the hidden file which will contain the password to move onto the next challenge.

### Challenge Four

### Challenge five


***


### Post Cyber Games
A guide to replicate our capstone, along with all the tools, information, resources, and results/research, will be published. This way, people can see our work, understand our ideas, and also try this out for themselves. People can also expand upon this project using our documentation as a starting point or jump-start.