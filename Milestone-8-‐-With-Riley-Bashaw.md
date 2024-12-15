This lab was done with Riley Bashaw

## Task 1

You will start by taking a USB and downloading and using RUFUS and putting an ISO from the shared drive of Xubuntu.




***

## Task 2

After setting up the bootable USB, plug the USB into your super and open iKVM/HTML5 from within your supermicro.


![{CF791827-4840-4621-A44A-5D010CAAC2F8}](https://github.com/user-attachments/assets/65b9d3e9-6b33-4ed3-82b6-bdae595ee0c1)




***

## Task 3

Power reset it from the Power Control option (or press f12 to reboot), and spam f11 until this screen pops up.


![{0103B50A-EAC4-4188-A27B-9E15E03A01CA}](https://github.com/user-attachments/assets/fc72132b-d1a2-4bdc-b610-ccba85d4f3e1)


And click on the USB


![{8A70B87D-B10D-4DED-A020-C269AE370DCB}](https://github.com/user-attachments/assets/9343d23b-3516-4f9c-9616-71b89bcb8d2b)


And run through the installer - do not connect to the internet


![{51241822-EBD2-40FD-89E1-032EC8585768}](https://github.com/user-attachments/assets/24203c69-9a39-4040-bb5e-d9b809ac3909)


![{94A4CD1E-D2E3-43CD-9E6A-7718143CC68F}](https://github.com/user-attachments/assets/e8a7537d-5738-4285-9961-b1758b065457)


Configure networking per our assignments


![{2FC9C30B-282F-4A19-B41C-9B860249325C}](https://github.com/user-attachments/assets/567c143e-1344-4a51-a7df-910d65954797)


***


Make sure to download and use either Chrome Remote Desktop or AnyDesk, we did anydesk


![{143FDA4F-9006-4C2B-9988-7D343DF2044B}](https://github.com/user-attachments/assets/6c688f61-35cf-4813-a13e-b36df56cbc3a)


### Deliverable 1


![{E734BBB8-CD97-400B-86D5-173531578BF1}](https://github.com/user-attachments/assets/c4ff4aae-ec91-4d89-96b2-1351451ecec6)



***



## Task 4


We now will install OpenStack with the following commands 

Install MicroStack from the beta channel:

`sudo snap install microstack --devmode --beta`


When the installation process has finished you should see something like the following message on the terminal:

`microstack (beta) ussuri from Canonical✓ installed`


MicroStack needs to be initialized, so that networks and databases get configured. To do this, run:

`sudo microstack init --auto --control`


Now it should all be up and running in about 20 min


![{F4A60D22-7DED-4603-A04B-67B48E6F39AA}](https://github.com/user-attachments/assets/f59306ca-9298-464d-a831-032adcdd4d12)


***


## Task 5

We will now be accessing OpenStack - to interact with your cloud via the web UI visit http://10.20.20.1/.



To get the password for the admin user, run the command:

`sudo snap get microstack config.credentials.keystone-password`


Then we will open https://10.20.20.1/ in the xubuntu browser. Login with “admin” and the password



![{0EF68C73-F62F-448C-870C-5F1BBFA54F36}](https://github.com/user-attachments/assets/0143a609-11c0-407e-b477-1a301f54cc53)


You should see a page that looks like this


![{F8DE6044-FD74-4BB5-8419-700E2BE855D1}](https://github.com/user-attachments/assets/0e68dae4-ab85-4a0c-bb8e-4be271b5afa2)


Browse to Compute-Images and you should see that an image of the CirrOS OS was added during the build. CirrOS is a very lightweight Linux distro that we can use for testing


![{12670F98-12BB-4769-86F6-A6E1B2FBE497}](https://github.com/user-attachments/assets/f2245c76-994f-462c-8093-25b05d782227)



Launch your first OpenStack instance (VM) called “test” based on that CirrOS image:

`microstack launch cirros --name test`


The resulting output should provide the information you need to SSH to the instance


![{FA427524-3105-4CE8-B71C-FB132941AFAF}](https://github.com/user-attachments/assets/e48cef55-c29c-4e10-b43f-d78036dcebfa)


Note that the IP address of the instance is likely different. Connect to the instance from your xubuntu terminal. NOTE: If needed, the default cirros password is “gocubsgo”
Important: If you receive ‘connection refused’ when trying to SSH, you need to wait for Cirros to launch. Go to the instance in the GUI, go to the console, click view console full-screen, if you see anything other than ‘cirros login’, it hasn’t fully launched, just wait. If that’s not working, you can also try: deleting and remaking a new image, ‘ufw allow ssh’ on your Ubuntu host (or ‘ufw disable’), and double checking the security group is assigned to default.

Run this command:

`sudo ssh -i /home/ubuntu/snap/microstack/common/.ssh/id_microstack cirros@10.20.20.7`


![{3460FF8C-B465-4834-BEB3-789B33C79AA6}](https://github.com/user-attachments/assets/37db04e2-4b54-46c5-b039-1eb53631caab)


Now that you are connected to the instance you can use normal Linux commands. Note that the CirrOS image provides a minimalist operating system! For example:


`$ uptime`
 `14:51:42 up 4 min,  1 users,  load average: 0.00, 0.00, 0.00`


You can also view the instance from the web UI. Go to http://10.20.20.1/ and click on the “Instances” tab on the left:

![{C59C2303-81FB-4DC7-8E1F-6D12BE7B1E14}](https://github.com/user-attachments/assets/e45a6f9e-3122-4112-a4f8-4cef0dff740e)


### Deliverable 2

![{4A52CD68-95F1-40BD-8853-32446C8D1081}](https://github.com/user-attachments/assets/07442156-28dd-4e8b-9a03-ff1f2f175828)



