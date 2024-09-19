Welcome to milestone 2, there are several different sections in this lab, and many of it will take a while.

Note: So, my MGMT box kept booting into live mode. Due to the box booting like that, every time I turned off my box, it immediately reset. Thanks to Ryan, he figured out the issue of how it was booting and managed to fix it. He had to change how it booted and then change how it was connected. It had connected wrong in the first place because the previous student didn’t nuke their box correctly. Ryan also showed me how to delete all of the data left over, so my datastore 2 is now no longer completely full!

# Step 1 - Add Server 19 and VSCA ISOs to DataStore

We are going to start out by adding Server 19 and VCSA ISOs to our datastore 2 -  these can be found in cyber share. Click upload when you are in your ISO folder

![image](https://github.com/user-attachments/assets/05322100-db7a-4509-b032-59e20dcb27fd)

# Step 2 - DC1-350

Now we are going to create a new VM, with updated specs to 2 CPUs and 6-8 GB of RAM 


![image](https://github.com/user-attachments/assets/53c4abb6-808d-4de6-9b12-3f084b14365d)


![image](https://github.com/user-attachments/assets/e110bc10-420c-432a-82fe-77c0793ac63b)


![image](https://github.com/user-attachments/assets/6fbb1d27-3841-4f16-ae95-099cc7b39262)


We are going to when prompted, boot from CD ROM drive


![image](https://github.com/user-attachments/assets/1dea465a-17c0-4d24-8955-3a481c9389b6)


Install now


![image](https://github.com/user-attachments/assets/93004e74-4953-41ea-ab2f-f021cddb3a7e)


![image](https://github.com/user-attachments/assets/e1ab1dac-b356-42b8-9899-fd58f84eee4d)


![image](https://github.com/user-attachments/assets/a44f01aa-9aa7-4938-84fe-27686a9475d5)


Do a custom install 

When this screen pops up, we are not going to type anything in, we are going to hold down the control, shift, and F3 buttons, and it will send us into audit mode. 


![image](https://github.com/user-attachments/assets/764cd18b-7e2d-4ce0-8233-6c99f5e91e29)



Click yes

Now we will open windows Powershell as admin


![image](https://github.com/user-attachments/assets/743639d3-1ff4-4515-84f2-47560eb3a7ae)


And run the command sconfig


![image](https://github.com/user-attachments/assets/d954b9c7-42d9-4d74-b464-f03907c3bec5)


We are going to change the windows update settings


![image](https://github.com/user-attachments/assets/51256ecf-9b85-4ca4-91e7-04f92e2213a0)



And we will set it to Manual so none happens without our direct action


![image](https://github.com/user-attachments/assets/21fa8635-31b4-4186-a80c-1855b1a3e5cc)


We now need to set our date and time, if your system's date and time do not match up with other date and time settings, it will become a huge issue as things aren’t synced. 


![image](https://github.com/user-attachments/assets/bfcea1fd-be21-40b0-bd9d-7deb8426bdac)


![image](https://github.com/user-attachments/assets/647bfdde-4dad-4340-ac94-3fe6c601f9e8)



We now want to continue to update the box until there are no more updates (search for all, then apply all, then restart until you see no more available updates).


![image](https://github.com/user-attachments/assets/d92b6776-f38e-4115-9669-23a7b00eb5eb)


![image](https://github.com/user-attachments/assets/601a1246-b9a3-4447-b014-2c94193a2a32)



***


We will now install VMWare tools via Esxi


![image](https://github.com/user-attachments/assets/08861337-d032-4d11-a83d-0be6b9399da1)


After installing VMWare tools, you need to restart the box, so click the restart button. 


Go back into the box and run setup64, and use the default options, then restart again.



![image](https://github.com/user-attachments/assets/86576c25-9353-4aa1-a796-12e903b93e7f)



***


After the restart we will run this script - We will run the first two lines by themselves then the rest of the script


![image](https://github.com/user-attachments/assets/0ac1551e-a20e-4502-80b1-8de3296ab2b6)


![image](https://github.com/user-attachments/assets/437ede4e-5a7d-4aa0-bbc3-88daae7adf32)


![image](https://github.com/user-attachments/assets/9528bd7e-a6de-45c9-9df2-056881c095b4)


Then the rest of the code


![image](https://github.com/user-attachments/assets/54d35af0-7c1b-4b88-9e9f-ffbee906fd06)


You will get this pop-up asking for a deployer user password


![image](https://github.com/user-attachments/assets/f4776294-4538-466e-b535-e9ef8cb2f4bf)


![image](https://github.com/user-attachments/assets/eff77fc3-5af2-49fe-be41-c75cd12dbb9b)


You’ll get a pop up saying that sysprep is already running, thats fine.

We now want to reboot the box 


![image](https://github.com/user-attachments/assets/cdfa982e-5240-44a7-b57f-c65b6a6b2940)



***


After the restart, we are going to close out of sysprep 


![image](https://github.com/user-attachments/assets/6e7f4d97-6786-46e9-be67-390b690869ce)



Open back into PowerShell  ISE and run the last two lines of that code once again. 

We will run this line “C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml” 


![image](https://github.com/user-attachments/assets/38718dd3-bb5a-4ea0-810e-4763617425f8)


After this powers off, go into the settings of your box and change the ISO back to Host Device, and change your Network adapter back to 350-Internal (Previously named Ainsley V Switch), and save it.


![image](https://github.com/user-attachments/assets/00d2b6b5-0a30-4fda-a674-36758ac849cd)



After saving it, we will take a snapshot and title it “Base 1”


![image](https://github.com/user-attachments/assets/2c3adb72-e3cd-4d15-9061-9128f8a39af0)



***


Turn the box back on and when prompted, change your Admin password


![image](https://github.com/user-attachments/assets/eecec76d-a07d-46cd-b5f7-26dc05f51b48)


Now set up your IPv4 from either sconfig or manually from IPv4


![image](https://github.com/user-attachments/assets/80a2f699-3e43-482f-bcc4-799d3f7a8cd9)



And change your computer name to DC01-ainsley then restart the computer


We will be running these two commands 


![image](https://github.com/user-attachments/assets/67253908-426c-4430-ae8c-ac5049ac4fc4)


![image](https://github.com/user-attachments/assets/77ffa507-e213-443a-9f54-e1c5ee9641b8)


To see how to configure your Server Manager - see this resource https://github.com/AinsleyPlayer/Sysadmin-2-265/wiki/Lab-00-%E2%80%90-Routing-and-Windows

You should now see your Server Manager looking something like this 


![image](https://github.com/user-attachments/assets/65342d80-fe00-473b-a61d-84b62353f894)



***


We are going to add a new Forest

Right click on DNS Manager, and click into DNSand create a ‘New Zone’, and set it up


![image](https://github.com/user-attachments/assets/3a96a2ad-e93b-40d6-8d84-e6ab13ffe65a)


![image](https://github.com/user-attachments/assets/c6780386-6c9b-4d3a-a848-83b891fd4f49)


![image](https://github.com/user-attachments/assets/5ebb6f99-957f-436d-97ac-cb252a81d630)


![image](https://github.com/user-attachments/assets/b5724019-b6d8-4f11-ac75-83ad2dc3c5e2)


![image](https://github.com/user-attachments/assets/6af51fcd-8af1-4a92-80b8-d30d090fb72c)


![image](https://github.com/user-attachments/assets/27062ab1-a86c-4f9a-b079-eac5b166e2ab)


![image](https://github.com/user-attachments/assets/5ecf94ba-1477-41fb-817a-c4c52f69e281)



***


We now need to make our PTR records for each of our 

![image](https://github.com/user-attachments/assets/8195fa8d-f5f2-4f47-86bd-c023d902ae2a)


![image](https://github.com/user-attachments/assets/16e89bdb-568d-4294-9f23-823c99c70098)


![image](https://github.com/user-attachments/assets/d369c524-8dbd-44c2-9751-95ec20be2ceb)


![image](https://github.com/user-attachments/assets/310a9f5a-af6e-4ada-b3f4-60a9595ca0c0)


We can now see the PTR records!


![image](https://github.com/user-attachments/assets/cec2e625-15b2-4f1d-8b6c-4a6c6cda1882)


Now we will create a new admin account with domain users and enterprise admins as groups they are in


![image](https://github.com/user-attachments/assets/0f0e56b9-a436-4f79-9bb0-387950f2867f)


## Deliverable 1

SSH session from mgmt1 to yourname-adm@yourdomain@10.0.17.4.  With your session show the logged-in user, their primary ad groups, and the A records for your primary zone similar to the screenshot below

![image](https://github.com/user-attachments/assets/bf8fb493-92e5-47c8-b674-eeace2424afd)


![image](https://github.com/user-attachments/assets/cccd2d8b-f8ec-4434-ba1c-580eb74b26c3)



***


# Step 3 - VCenter Installation 


We will start off by changing our ‘Wired connection 1’ on our mgmt box to the following


![image](https://github.com/user-attachments/assets/2bf15489-caad-4911-9e07-5ae7392214cb)


Make sure that nslookup works


![image](https://github.com/user-attachments/assets/8809cfb1-701c-4356-83b1-e336227b1422)


![image](https://github.com/user-attachments/assets/842bef8b-b718-483b-95f3-45d161585c87)


On ESXi Host Client, we want to go to Host>Manage>System>Time & date  and change as follows


![image](https://github.com/user-attachments/assets/6d110467-16dd-409b-b84f-bf65d69a4848)


Next we want to go to ‘Services’ and look for the NTP service, and make sure it is set to start/ stop with host


![image](https://github.com/user-attachments/assets/dae22308-51e4-4878-bc7d-1e9b59bb7f0b)



***

Now, because I have so many issues with MGMT, I will be creating a snapshot before I mount my VCSA ISO.


![image](https://github.com/user-attachments/assets/5f07577e-88d4-4076-bea8-7d5402988a50)


We will now mount it 


![image](https://github.com/user-attachments/assets/8f5fb96d-7cad-409d-a1e6-a8ed965f2d67)


![image](https://github.com/user-attachments/assets/128b5732-05a2-4e83-8a97-dae18f3574a2)


Now go back into the box and navigate to the installer as shown below


![image](https://github.com/user-attachments/assets/f106611f-0013-42cf-9faa-a1be487475d9)


And install


Click next


***

## Stage 1 of Setup


![image](https://github.com/user-attachments/assets/7cbab6c0-348f-4088-8cb8-e0bb9fb21af0)


Then accept the terms of the license


![image](https://github.com/user-attachments/assets/985b860d-481a-4386-973a-123564703e02)


Enter in the following 


![image](https://github.com/user-attachments/assets/50586150-2a82-43b9-9ba9-dbd3a48a384d)


Then click Yes


![image](https://github.com/user-attachments/assets/618d272e-9749-48c7-8ea0-487b36a72229)


Set up Name and Password 


![image](https://github.com/user-attachments/assets/972cf3c6-d03a-48ca-b5af-420a29b05c67)


And select deployment size


![image](https://github.com/user-attachments/assets/183389f9-8cc0-4ebf-8bdf-f6a4fca4a4e9)


Use datastore 2 (which was just reset so it is completely blank) and enable thin disk mode


![image](https://github.com/user-attachments/assets/297e37a2-f3b0-4f50-8360-15b5c6bd056f)


And now you can configure network settings


![image](https://github.com/user-attachments/assets/e15bcf88-c7d2-4353-9c22-1d79e5473676)


And click finish, this will take a while.



***

## Stage 2 of Setup

Click next to start Stage 2 


![image](https://github.com/user-attachments/assets/7db2ab78-de8b-49f7-abe6-b99e4b7d4670)


Change your time settings to NTP and to pool.ntp.org (make sure NTP is running, you can do this in the services section of Host)


![image](https://github.com/user-attachments/assets/4816aa36-19fa-4d87-8bef-9600c0bf6395)


I was given a login pop up, so log in when asked


![image](https://github.com/user-attachments/assets/4f06ac13-3379-4c9a-bea0-789ed4e632f2)


For SSO Configuration, we will be adding a domain name (vsphere.local) and setting a password, which I am using the same password as before


![image](https://github.com/user-attachments/assets/7221c018-6600-4bd4-a662-9b7d77174783)


And we will not be joining the CEIP


![image](https://github.com/user-attachments/assets/f09a9b01-e2b9-4d3d-81b5-7bad32fba00b)


And now we check that everything looks good


![image](https://github.com/user-attachments/assets/c36fa21d-8b67-4981-92c8-f5cd39363b0a)


![image](https://github.com/user-attachments/assets/c27a4516-d4dd-412c-879c-696d7bbc16ee)


And click okay


![image](https://github.com/user-attachments/assets/0bcc8469-526b-4982-9cad-14348a7ff60e)



***



