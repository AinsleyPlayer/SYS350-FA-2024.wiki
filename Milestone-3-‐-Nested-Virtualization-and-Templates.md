This lab will be in 2 parts, nesting ESXi Hosts as VMs on our existing ESXi physical host (super29), and then creating and using Templates for Ubuntu 22.04 and Rocky 8.


# Part 1 - Nested Virtualization

## Step 1: DNS Entries on ad350

We will start off by creating PTR records 

* nested1: 10.0.17.20
* nested2: 10.0.17.30
* nested3: 10.0.17.40

![image](https://github.com/user-attachments/assets/404273aa-a2c7-468e-8bb1-b363fb30f281)


![image](https://github.com/user-attachments/assets/64cbd42b-3a7a-4a62-a121-697c183f7c65)


![image](https://github.com/user-attachments/assets/c804177b-895e-47fa-b605-94fc0e42d744)



## Deliverable 1

Provide a screenshot showing the A records for nested 1-3.


![image](https://github.com/user-attachments/assets/a49275d9-522b-4a6e-9265-fdc5f00cbac2)


***

## Step 2: ESXi Auto-Start

Using the ESXi web console, we will make sure that pf, mgmt, DC, and vcenter autostart in that order

I started off by suspending all of the boxes just to be safe

Get to Autostart from Host> Manage> System> Autostart, and enable Autostart 

![image](https://github.com/user-attachments/assets/b34bdf0a-21f9-4071-80d7-c3a3a8d8b78b)

Then go into each VM and enable Autostart too, then change the order if needed


![image](https://github.com/user-attachments/assets/cf3e6374-72a9-4416-99dd-3974582b5515)


***

## Step 3: 3 ESXi Virtual Appliances

We should now be able to install the ESXi appliance using an OVA template file - we will be downloading the file via the class server web page (as noted in the Milestone 3 Lab page)

![image](https://github.com/user-attachments/assets/20518e31-13c6-4dc7-a3b2-0f2d4f0e5b9c)

(I also had to install 'unzip' because it wasn't already on the linux box (sudo apt-get install unzip))


![image](https://github.com/user-attachments/assets/0d19bed6-bb79-48a5-a1b4-79289b8f6474)



We will now deploy the template


![{DDCA844D-A16B-4687-9542-A7A50C2337B6}](https://github.com/user-attachments/assets/5eef2f77-89f8-4081-8e24-3247786bc7d6)


![image](https://github.com/user-attachments/assets/763a0ab5-ba9a-4306-b5a5-abdcf32625e3)


Make sure to rename it to 'nested1'


![image](https://github.com/user-attachments/assets/d5fa0239-8680-408d-88fe-06073b1a8249)


Connect it to our super


![{57200126-BB69-4549-96EE-028DC65CA63F}](https://github.com/user-attachments/assets/e24c9e57-cc2e-4172-9d77-9bcdd090b722)



The template is fine


![image](https://github.com/user-attachments/assets/c3347f56-775f-423a-a7c4-219a51b3aa0e)


Accept the agreements


And select datastore 1 as datastore 2 is mean to women and Ryan in stem - and select thin provision


![{884063F6-0DE0-478E-8D94-AD0B53200B01}](https://github.com/user-attachments/assets/e96bb584-a23b-49e5-9027-0010eaeae76c)



Select 350 Internal


![{8BB4B74B-5557-4375-AB1F-420D540E8D94}](https://github.com/user-attachments/assets/24fc0044-d2ad-46e6-bcb7-14c60e691a0f)


For the Customize template, we will configure it as follows


![{9B0E0668-8CF4-49FB-A9A8-2331C2F4EF05}](https://github.com/user-attachments/assets/92c4cbab-0895-40af-92aa-2d1ebc9dfc3c)



![{316A5C2D-80A9-487D-A9FD-509A8B2F5D8B}](https://github.com/user-attachments/assets/9a637779-2c87-421c-96b0-11246f3642af)



![{DFC9D061-E474-4BCB-8A8D-99682184B388}](https://github.com/user-attachments/assets/93eb8dd8-b8e9-4758-a126-7c85ebf57f17)


![{B5F0D352-AF1C-46B5-A20C-4C398246B9B4}](https://github.com/user-attachments/assets/d138929b-b1df-485c-ac80-c8821a250149)


![{29C1DADC-6832-4B0F-8360-55508C5FC46A}](https://github.com/user-attachments/assets/1f1a636e-ac42-4685-83e1-fe8d00a04e77)


Then click finish.

We will now complete the exact same steps above and make two more and name them nested2 and nested3.


![{2BD27D86-14E7-41BB-91AF-9DA8ADC0CACA}](https://github.com/user-attachments/assets/dc094714-e016-4136-b0b4-e0a75b13cfb1)


![{20F84703-F822-4B6E-8257-42FDB65E183F}](https://github.com/user-attachments/assets/18b84de4-da9f-4b24-8c46-de7739c95f49)



***



We now need to edit the vSwitch settings via ESXi ( we can do this within ESXi Host Client > Networking > 350 Internal > Edit Settings)


![{CB3C2485-9919-402D-A4E8-DFF8CFD3E82E}](https://github.com/user-attachments/assets/1afd9caa-0cc8-4183-a743-8613b6b63a98)



***



Power on all of the nested VMS, then add their IPs to new hosts in host view


## Deliverable 2

Screenshot showing my four hypervisors (nested and virtual)

![image](https://github.com/user-attachments/assets/82c780bf-9951-44f2-beff-fc5c554f9609)


***



# Part 2: Templates (Convert VM to Template, then clone)


## Step 1


![image](https://github.com/user-attachments/assets/c5d4688b-a7f2-4832-9f47-c7cea71b3336)


Install


![image](https://github.com/user-attachments/assets/4a3c8ffa-e673-4604-8fea-48be2810cb5d)


Add a new scope


![image](https://github.com/user-attachments/assets/f01a6708-8356-4048-bac6-b83966be347a)


![image](https://github.com/user-attachments/assets/80fb6770-3063-4007-be9a-6ad5e142c1ab)


![image](https://github.com/user-attachments/assets/b419916f-400c-4e04-ba7c-88866fb5de28)


![image](https://github.com/user-attachments/assets/57f6b272-b1aa-48b8-9769-1008519fe32b)


![image](https://github.com/user-attachments/assets/d6cc2580-5cae-489e-8e35-a0f16437dfee)



***

## Step 2

Create a new Ubuntu VM as we did in the first lab.



***


We will now need to allow 443 traffic on our ESXi firewall

Hosts>Super29>Firewall>Configure

click 'Outgoing' and check all and click okay.


![{683D270E-64AA-4414-B17C-CB0617A2BC25}](https://github.com/user-attachments/assets/111db229-71f6-44fd-99c2-7f50e03d126f)


***


We will be turning on SSH on our ESXi host 

![{7762A49D-04F7-4425-9641-8528634214B9}](https://github.com/user-attachments/assets/a527c912-34fd-47f1-8d0c-3e4b4b6e9e3a)

and ssh into our super box 

![{E431713F-B8BC-48C5-8972-721E72BDB612}](https://github.com/user-attachments/assets/0b332f53-f7e1-412e-8bd1-9cf8d86c337a)


we will now CD into /vmfs/volumes/datastore2-super29 and run the following command

![{40003F28-BEB9-45F9-859A-AE6E86E4ABCC}](https://github.com/user-attachments/assets/203c1f00-6334-47ef-b8c6-a4164df37c1a)


We will now enter back into our VCenter and make a new VM and use the ISO we just downloaded for it

![image](https://github.com/user-attachments/assets/5df1c208-279d-47e1-a6b6-b7ca8bcde940)


![image](https://github.com/user-attachments/assets/cfd8051e-21b6-4dee-b5bf-098bf2845dd3)


Change our IP so that it work with our DHCP

![image](https://github.com/user-attachments/assets/569599cc-eb4b-4b03-9da5-01e3154e9545)


![image](https://github.com/user-attachments/assets/1e0ef0dd-c8c2-4199-a981-b834151a3cf2)


if VM ware tools aren't already, install them now 


![image](https://github.com/user-attachments/assets/eeae3edf-f801-44dc-9c8a-f02a0d39920f)


and install pearl if not already installed -  to see if it's installed I went to /bin and used the ls command and searched for it


![image](https://github.com/user-attachments/assets/0445bc0f-a90e-477e-b66b-fdcd6e29e004)


We will power off the VM, remove the CD and point it to host device - then take a snapshot and call it base


![image](https://github.com/user-attachments/assets/af996ed5-9c40-4734-94cd-238bcc487a2f)



***


## Step 3

Convert your VM to a template


![image](https://github.com/user-attachments/assets/f5daae29-60ec-445c-a57b-c536d80e5159)


We will be going to VM Customization Specifications via Menu>Policies and Profiles>VM Customization Specifications


![image](https://github.com/user-attachments/assets/78e5dd36-d03e-427e-9e92-27e57806da8d)



***

## Step 4


We will now be creating a new VM from our template


![image](https://github.com/user-attachments/assets/da23e1f5-c937-43ac-8649-70cdf0ccb3ce)


![image](https://github.com/user-attachments/assets/64858f6f-c52a-41a6-a410-d3c4dc73803f)


![image](https://github.com/user-attachments/assets/63658f39-8fa4-4a68-828c-3bc471ee752d)


![image](https://github.com/user-attachments/assets/43ca0627-9450-4c5f-abe7-00a20c2c544a)


## Deliverable 3 - Screenshot showing cloning task in the vCenter Task Console of successful deployment


![image](https://github.com/user-attachments/assets/8cceb298-7d50-4eac-b80f-8a06b962077d)



***


## Step 5

We will now be downloading a Rocky8 VM ISO and do the same thing we had done above but with this


![image](https://github.com/user-attachments/assets/b5e82764-3faa-4730-b19c-742ff699d1f0)


Now create a new VM and configure as needed, then turn off the box and switch back CD to Client Device


![image](https://github.com/user-attachments/assets/da1abf2a-1249-4435-8844-9d4813e3536d)


Now create a new specification


![image](https://github.com/user-attachments/assets/57db8d9b-7fa3-4b13-ab18-25fff1d0fb0a)


![image](https://github.com/user-attachments/assets/8007a2b7-0ba0-4316-9542-11225485a789)


Convert to template





