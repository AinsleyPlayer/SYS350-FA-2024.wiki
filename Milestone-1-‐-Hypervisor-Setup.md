Hello, welcome to the Milestone 1 - Hypervisor Setup lab page!

This will be very dense with screenshots, you have been warned.


We will start out this lab by plugging a blank USB into the computer and downloading the program Rufus. 

We are using Rufus to create a bootable EXSi USB.


![image](https://github.com/user-attachments/assets/15b31868-850d-4bda-bfdd-8e66961711dc)


After you download Rufus, you are going to want to walk over to the rack and find your designated Super (mine is 29 in this instance). Plug in the USB, and walk back to your computer. 


Using your IMPI IP address, and given your credentials, log into SuperMicro


![image](https://github.com/user-attachments/assets/aaa92463-ee1d-4188-ade3-d7d874ab3f6d)


![image](https://github.com/user-attachments/assets/790394bc-9ad3-4894-bdae-98b2c328c227)


Click on “Set Power Reset” and spam-click F11 until you get this screen pop-up


![image](https://github.com/user-attachments/assets/ad32c7f9-e551-4ea3-95be-7976c4dda0dd)


And click UEFI: General UDisk


***


If you see this pop on the screen below, you need a whole new USB. 

![image](https://github.com/user-attachments/assets/0ae14fec-650a-428b-8ddd-08f1fe998d44)


***


If you see this screen, that means that things are actually going well!



![image](https://github.com/user-attachments/assets/d7ab9238-472f-4cad-b840-2412b13a2d2e)

Once the installation screen pops up, click enter


![image](https://github.com/user-attachments/assets/c8a27793-7077-49a4-8f94-39369e0d9587)

Click F11 to accept and continue

![image](https://github.com/user-attachments/assets/7e67dac3-14d7-4041-b5e6-ae9f6230bdf9)


Use the arrow keys to get to the USB and click Enter


![image](https://github.com/user-attachments/assets/2231c494-f00d-4a7b-95c8-22b68cac280e)


Click enter again 

![image](https://github.com/user-attachments/assets/c3c5762a-3796-4f2e-9a9e-8067314021c2)

Enter on either one

![image](https://github.com/user-attachments/assets/d6729b9a-2df9-478e-be69-21a4f18dd870)

Click US DEfault for language when prompted


Create a root password, and make sure you remember it!

![image](https://github.com/user-attachments/assets/9b8a0c94-7b9b-48ab-864a-b142415fe595)


Ignore and hit enter

![image](https://github.com/user-attachments/assets/3ad37831-e009-41a3-bf76-d96f331e73b1)


Click F11 to confirm the install

![image](https://github.com/user-attachments/assets/66fab2e3-3097-4d6d-9259-ffcc33a254b6)

![image](https://github.com/user-attachments/assets/081c72b2-39c0-4687-96b9-f51fa33a4043)


Once the installation is complete, you can remove the USB from your super.

![image](https://github.com/user-attachments/assets/aac0a2b5-04a2-4858-855a-85f5eb829299)

Enter the reboot.


***

Once the reboot has been completed, we will be configuring.

Click F2 to customize 

![image](https://github.com/user-attachments/assets/6fc40b66-adee-45b8-af89-2b839aadb112)


Use the password you set before to log in

![image](https://github.com/user-attachments/assets/d2d0a848-1537-40b3-b0f3-91ceaf797152)


Click on the IPv4 Configs

![image](https://github.com/user-attachments/assets/9f857b81-5e97-4074-b52f-521acf1a2372)

Change it to static, and configure the IPv4 address, subnet mask, and default gateway

![image](https://github.com/user-attachments/assets/923c595f-d230-4443-aa79-a9002ed6792d)


Configure your DNS too and click enter

![image](https://github.com/user-attachments/assets/c906741e-5a14-4c7b-aa0a-653968624659)


Click the escape button and then save the changes


![image](https://github.com/user-attachments/assets/b8aee244-4a65-404e-b0a8-ee7dc8545a4c)


![image](https://github.com/user-attachments/assets/5f46094f-5759-42e2-b98e-128b4b25a5e3)


***


Now we will be moving to https://192.168.3.229 to make sure everything works and enter in your root credentials 

(Deliverable 1) - screenshot showing successful login to your ESXi host with IP in screenshot

![image](https://github.com/user-attachments/assets/b1099a85-7acf-420d-aa2d-eb857943c038)

![image](https://github.com/user-attachments/assets/8df02dee-3d5a-4424-9f75-8de18b3aa082)



(Deliverable 2) - screenshot showing your two datastores, where the second one has a directory of two iso files


![image](https://github.com/user-attachments/assets/e8398380-ca47-44f3-9206-6a6e69242eb7)

![image](https://github.com/user-attachments/assets/584ac287-ad0b-4fee-8453-628d0d028221)

Once you log in, make your way into storage to rename your data stores as shown above, then enter into the super 2 datastore, and upload the Ubuntu and PF Sense ISOs from the Cyber Share folder.

![image](https://github.com/user-attachments/assets/993033b2-9c93-41bb-b45c-c1d5bd6c2d33)


We will also be creating a new VLAN ID and create a new switch for it. 

![image](https://github.com/user-attachments/assets/8baab905-824b-456c-aa4b-f790da603d5b)

(Deliverable 3) - Screenshot showing virtual switch and associated port group

![image](https://github.com/user-attachments/assets/5ef6673b-1752-410b-a61f-51564dffec53)



***

We will now be setting up two new boxes, a pFsense firewall box, and a LAN Management Workstation


![image](https://github.com/user-attachments/assets/bc14449c-9469-4713-8f9d-7bc5820d7485)


![image](https://github.com/user-attachments/assets/700fcd5c-301e-4077-a723-ad200b1a8062)


And edit the virtual machine to have both the Ainsley V Switch and VM Network Network Adapters.

![image](https://github.com/user-attachments/assets/763b62cc-8ff6-435d-b500-67701191100e)


For the LAN Management Workstation, it goes as follows

![image](https://github.com/user-attachments/assets/02db2ea6-02b0-4b54-8312-d0be66cef149)


![image](https://github.com/user-attachments/assets/a71da733-1961-4c1b-855b-fe123fea3ca9)


![image](https://github.com/user-attachments/assets/44d7b703-798e-4d47-be5b-17358c11e9f3)



***


Within the pFsense firewall, we will start configuring

![image](https://github.com/user-attachments/assets/3dfa9e67-a65d-423b-b63c-f1933e3f7495)


![image](https://github.com/user-attachments/assets/84b4607e-3136-4355-8ab1-3cb2e03f46b4)


![image](https://github.com/user-attachments/assets/56177cbb-be78-47e3-aeb1-c7f4c4668e6c)


![image](https://github.com/user-attachments/assets/8f3b3a99-8afb-42dd-9273-049f2596d349)


Yes we want to destroy the disk as we want it fresh from the get go 

![image](https://github.com/user-attachments/assets/d487332b-088b-4b49-89ae-cf53dcef4f67)


Reboot

![image](https://github.com/user-attachments/assets/4bd44a6b-a41d-48a8-8f85-a56aeec24532)


Once the reboot is complete we will be setting up the IPv4, WAN and LAN 


![image](https://github.com/user-attachments/assets/d431021b-9432-401b-b67d-e6504b308d31)

![image](https://github.com/user-attachments/assets/7e2646b2-78c3-48de-88d7-dd55b11fa756)


We will be going to 10.0.17.2 on our LAN box (this will bring us to the pFsense website where we can configure our firewall (the default username is admin and default password is pfsense) Configure the rest of firewall (refer to google doc if needed).

![image](https://github.com/user-attachments/assets/871abba2-85ce-4d2b-9901-3e71c4c9767f)



***



Within the Xbuntu Box

Click on the keyboard layout you want and click install

![image](https://github.com/user-attachments/assets/bcf62e5b-8630-4708-bfd1-7168dccbf23f)


![image](https://github.com/user-attachments/assets/9206fd6f-de5e-466d-bc0e-446e3fda3989)


![image](https://github.com/user-attachments/assets/077fc35e-66b6-4de3-9288-d4de9ef8161f)


![image](https://github.com/user-attachments/assets/94e1676d-1012-40d1-83c7-3a5d286608b2)


![image](https://github.com/user-attachments/assets/acdb9a16-94a7-4183-9bbb-6a6e19f2ae70)

Wait for everything to process and then restart as needed. Once you are back in the box, we are going to change the IP address to be on our 10.0.17.0/24 address.

We will first see what our IP address is by using the `ip a` command or the `ifconfig` command. 

![image](https://github.com/user-attachments/assets/bd00ccbf-3da2-4aab-83cd-cce1905f64dd)


We need to change the IP address, so start out by going to settings to edit the connection

![image](https://github.com/user-attachments/assets/b0f6fbc8-14d0-4e58-839a-c6ffaf81388e)


Right click on “Wired connection 1” and then do that a second time, and you’re all set!


![image](https://github.com/user-attachments/assets/d09d2770-3d7e-4de2-839b-331af3f1aac9)


Now your IP address will be set to our 10.0.17.100 address

![image](https://github.com/user-attachments/assets/73e0ec86-2514-46da-9ab1-9ffbaa16f42c)


And test connectivity by pinging 10.0.17.4

![image](https://github.com/user-attachments/assets/9fec4526-d1d2-4941-9562-d5e7cf3485c3)


(Deliverable 5) - screenshot from your mgmt1 box showing your 10.0.17.0/24 address as well as your successful internet host ping


![image](https://github.com/user-attachments/assets/f134b258-33e9-4316-9917-b9d2ee1ca29c)



