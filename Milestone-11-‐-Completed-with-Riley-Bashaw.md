Windows Server Installation using Supermicro.

![{FE37C3D0-ABA7-4753-B767-01D94D067653}](https://github.com/user-attachments/assets/23fb9679-30d6-4120-b10c-86d12d4d3963)
Make sure to wipe drives for clean install.

![{C143A7E4-70B6-47C5-8305-112233896208}](https://github.com/user-attachments/assets/080eecc1-4dc1-49ed-b458-146d96be0c0a)

Installation complete:
![{6B20D751-2285-4BFE-BCC2-7062DEB9E96D}](https://github.com/user-attachments/assets/d6c743f5-5b2e-4e22-abbf-3fe3997cc28b)


Network configured:
![{443351B5-3383-4D60-89E4-7AED891B61EE}](https://github.com/user-attachments/assets/e694986b-4b73-41a1-b537-46d1a1d69df9)

Hostname changed to super1-riley. (for simplicity since it's being done on my own Server)

Install HyperV role in Server Manager
![{8BBB7D40-F582-4E1C-9B19-15E61F52E173}](https://github.com/user-attachments/assets/0616fc13-204d-4985-987d-9f493ea75553)


Set up Hyper V Switches
![{B67FFA3E-56C0-472B-A68F-572CC8017334}](https://github.com/user-attachments/assets/d774d5c8-852d-4569-a8e9-a30e5877ad04)

![{00127EE6-F7E7-4572-B8AB-29543231C39D}](https://github.com/user-attachments/assets/ae7b5e44-0b0d-410f-a863-8ebf44c1cdc8)

NAT NOT NEEDED!


End Result:
## DELIVERABLE 1
![{A2D47A36-18FF-464C-96A3-F8E133823414}](https://github.com/user-attachments/assets/d03b9724-5533-4b17-a652-160fb846f6fd)
As you can see, my HyperV-WAN is showing up as Ethernet 8, which still functions as necessary.
The settings are still there in HyperV's virtual switch configs.

Install Chrome on the server, and then install the following afterwards via the Chrome browser:

Follow this link for Chrome Download via Powershell:
https://www.snel.com/support/install-chrome-in-windows-server/

https://aka.ms/WACDownload

Once installed with default settings you will be brought to this page:
![{93647705-F677-4730-B877-14FD549EBD01}](https://github.com/user-attachments/assets/8f7a3657-7b4f-4e9f-a8cf-6cc0007de35d)

Use Windows Server credentials you set previously to sign in:

![{F07FEEA3-7F49-4851-867D-8D82E24AFCA6}](https://github.com/user-attachments/assets/03bd0640-d3f9-4e69-837b-f5d17a812b57)

Go to extensions and install Virtual Machines and Switches if not installed already.

Deliverable 2:
![{8C4B9A38-0ED1-4392-8CF8-3267DB779E42}](https://github.com/user-attachments/assets/9a862d9f-ada5-4a17-b1ce-913cbbf027bd)

Next, grab PFSense to download on and setup on Hyper-V Manager.

(I put mine on google drive since the class server is down)

Follow defaults and set the name, make the HDD space 30gb and make sure to select the proper ISO file.

![{84BA46A2-31F5-46E6-B918-8604D50689E1}](https://github.com/user-attachments/assets/8bc12f85-ce15-4c50-aedd-d7f775877c58)

Click fw-super-1 and go to settings:
![{F9D06135-C095-41DF-A19A-9E4C092B2F0A}](https://github.com/user-attachments/assets/a0c0c494-f11e-4dae-96c4-bf735d40a747)

Add network adapter and add to LAN-Internal:
![{F0B80381-C6AE-4553-B8D4-087C6EAB2A7D}](https://github.com/user-attachments/assets/7b90fee4-c902-43c0-8903-f3421dcf8317)

Disable Secure Boot:
![{B5A1AD25-E228-44C8-A8CB-3F36576B6690}](https://github.com/user-attachments/assets/02f5611c-fb03-45de-be93-8e6ad618cf03)


Once that's all set, go ahead and get an ISO for Windows 11 (I got it via my google drive)

![{06D68FA8-95B9-4744-8833-0C4870C7902A}](https://github.com/user-attachments/assets/c1e11a48-6a5c-47d1-a161-afe84a173593)

Assign it 4gb of ram!

![{42DF0E4E-C56D-45FE-ACCA-BB52778F66ED}](https://github.com/user-attachments/assets/ae2f71ef-e2c2-439f-98aa-d60b47300ba4)

![{4B6078FB-8D6F-49A7-93F4-8D1D37EBF13C}](https://github.com/user-attachments/assets/45d04a66-dcc5-4354-8752-bb8b2ae06e61)
Give it 80gb of storage.

Give it two virtual cores:
![{BC362258-EA27-4EDF-AEC9-70D56926F856}](https://github.com/user-attachments/assets/4339d19b-8b6f-4ed0-ab6e-e919d4404690)

Also enable virtual TPM and disable secure boot.
![{7E070826-4949-4055-915F-B7E28A47B041}](https://github.com/user-attachments/assets/6b078204-5f3d-4d76-bd65-653ea2ca1468)


Now time to boot up PFSense and set it up:

![{4D061BF8-CC71-4995-8B5C-E2F7873FDD5B}](https://github.com/user-attachments/assets/8fb570db-5321-437f-b1d7-ad8e15af542f)
Connected!

Installing with defaults:
![{1D8B6D0E-A207-4794-BF15-AABCB5DE890F}](https://github.com/user-attachments/assets/2acb855d-8305-4e6f-bea6-2bd084d18668)

Reboot once finished:

Configure!

![{A3B536E7-00B3-493D-ADFD-ACD45BDC846E}](https://github.com/user-attachments/assets/e5a5f0cb-43cf-4d24-9c36-7132e15db32b)

Make sure to add the IPs for the given WAN and LAN!

![{8CD40E42-45BE-415D-B5DA-865DBDC14302}](https://github.com/user-attachments/assets/3b140ed7-5f89-436d-acc3-b9a8d5f0bfe7)

Once set up, boot up the Windows 11 VM and start to install!


![{24E170AF-1D09-4FBC-9676-1D7A23EF8782}](https://github.com/user-attachments/assets/0270894d-be25-4a70-b9de-e93af2ebdc34)

![{CEA16B03-2BE9-45A0-A306-0E056517238E}](https://github.com/user-attachments/assets/a2374520-ad02-4a71-87d8-2e1a3ff2d33f)

Use Shift+F10 and enter the command OOBE\BYPASSNRO to skip microsoft account creation+internet setup.

Deliverable 3:
![{4E20294D-AE14-4751-A1A4-8478C0B3412C}](https://github.com/user-attachments/assets/70cd942a-4e46-4e47-b696-407708bed1b2)
Part of it (connectivity not fully there due to dns config)


Reflection:
Initially had difficulty with the virtual switch setup via HyperV, however fortunately we were able to figure it out and still maintain internet access. Everything went quite well in terms of general installation and setup, however the Windows 11 VM had some issues with connectivity due to DNS, however given time constraints we were limited on what we could do. Aside from this one hiccup, all good!













