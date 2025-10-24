# How to Configure Kali Linux on to a Raspberry Pi from a Windows PC

### Pre-Requisites/Setup

Before attempting to do this make sure you have the following:

* A fully setup & operational Raspberry Pi (We used the model 5, but you can use any) - (Specs were 64gb storage & 8gb RAM)
* A device or laptop that as a Micro-SD port (We used a laptop) - (You can also use an adapter which is a USB that has a micro-SD port. These typcially come in Raspberry Pi Kits! :) 

### Steps

1. The first thing you want to do, is head to the website https://www.raspberrypi.com/software/ and install the imager onto your home device. (Not the Micro-SD card) Simply click the blue button that says download for windows
<img width="2108" height="1356" alt="one1" src="https://github.com/user-attachments/assets/4b0138ca-b39c-4f23-8659-5250f57fb35c" />

2. Next you want to navigate to this website: https://www.kali.org/get-kali/#kali-arm and install the kali version for your Pi. In this case we clicked the middle one because our Pi was a model 5.

<img width="1873" height="1352" alt="one2" src="https://github.com/user-attachments/assets/d38efa7a-af82-498c-b7ff-21fb6e950644" />

3. After these two things are installed you want to open up the imager, select your model, and then afterwards select your OS
(If you haven't already please insert your micro-SD card into your device)
<img width="842" height="590" alt="one3" src="https://github.com/user-attachments/assets/7a1482ca-ee98-401d-a00f-028daa379620" />

4. Below you want to click the "use custom" OS system

<img width="842" height="1271" alt="one4" src="https://github.com/user-attachments/assets/85d16f38-68a2-4d59-8caf-0da38e6c338e" />

5. Select the arm version that you installed below

<img width="798" height="542" alt="one5" src="https://github.com/user-attachments/assets/a9ea8f18-8062-406e-a515-2c63607ba0b7" />

6. Select the micro SD card

<img width="723" height="192" alt="one6" src="https://github.com/user-attachments/assets/07e92536-a001-4aad-b071-0d95323fe69b" />

7. Below it is going to ask you if you want to apply custom settings or if you want to click ok. Hit "Edit Settings" because we need to enable SSH, and we can also setup the hostname along with a default password and username.

<img width="677" height="216" alt="one7" src="https://github.com/user-attachments/assets/53912a0c-4cba-4276-b86a-435614118f09" />

8. Check of both those boxes below if they haven't already been. Setup the hostname along with the username & password. I set both my password and username as Kali. Afterwards navigate to Services tab as seen in the top right.

<img width="506" height="350" alt="one8" src="https://github.com/user-attachments/assets/45bce2eb-289d-459f-87bd-a967fc7f166f" />

9. Make sure SSH is enabled, and if not please check that and only that off. You can leave everything else unchecked. Afterwards you can exit out of the edit custom settings and press YES below (You should have to do it twice)

<img width="676" height="200" alt="one9" src="https://github.com/user-attachments/assets/28956f43-e454-4ddb-a2e0-2eb7f4bdb827" />
<img width="677" height="232" alt="one10" src="https://github.com/user-attachments/assets/deac8ef6-12ee-4301-965c-4fb5bffe69b0" />

10. Afterwards it is going to begin writing, and then it is going to verify after. This process will take about 15-20 minutes.

<img width="841" height="1276" alt="one11" src="https://github.com/user-attachments/assets/11db6dfe-c2b3-43ed-b7d5-796bc0f7379a" />
<img width="840" height="1252" alt="one12" src="https://github.com/user-attachments/assets/065e6bda-ee05-4b21-967e-db94899389f0" />

11. Below is what the finished installation should read. 
<img width="837" height="1261" alt="one13" src="https://github.com/user-attachments/assets/4eb764ea-f4a5-4b4f-9e03-4709e582fdc2" />

12. You can then hit continue, close out the imager, and remove the Micro-SD card and put into your Micro-SD card. At this point you should turn on your Raspberry Pi, and it should be a Kali OS!

### Proof

Just to see what it would look like here are some images of our successful installation/Configuration.

What it looks like while loading: 

![1000013036](https://github.com/user-attachments/assets/8fff0ac4-3895-4f6e-811d-bae43c1615a2)

Login :) (If you edited your settings, and you set the same username and password as me then they both should be kali)

![1000013039](https://github.com/user-attachments/assets/d8b96f0b-7536-478f-b07c-a15b960e0b9e)

WE ARE IN!!!

![1000013038](https://github.com/user-attachments/assets/574ac5b1-62ed-4bf4-bf8e-4ac91da40bd2)
