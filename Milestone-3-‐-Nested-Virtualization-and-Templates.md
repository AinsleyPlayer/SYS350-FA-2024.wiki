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


![{56B645E3-C2FE-4613-82B1-CE83905AAB66}](https://github.com/user-attachments/assets/870c0846-7c0b-48db-a52d-4ca3ee3e4a32)


![image](https://github.com/user-attachments/assets/763a0ab5-ba9a-4306-b5a5-abdcf32625e3)


Make sure to rename it to 'nested1'


![image](https://github.com/user-attachments/assets/d5fa0239-8680-408d-88fe-06073b1a8249)


Connect it to our super


![{57200126-BB69-4549-96EE-028DC65CA63F}](https://github.com/user-attachments/assets/e24c9e57-cc2e-4172-9d77-9bcdd090b722)



The template is fine


![image](https://github.com/user-attachments/assets/c3347f56-775f-423a-a7c4-219a51b3aa0e)


Accept the agreements


And select datastore 2 as that is the one that has our Vcenter info - and select thin provision


![{F8FC5C2F-7973-4488-8AAA-A5150E2BF94F}](https://github.com/user-attachments/assets/6c7b7c57-a5e7-4188-8dcb-7feeb95c9258)



Select 350 Internal


![{8BB4B74B-5557-4375-AB1F-420D540E8D94}](https://github.com/user-attachments/assets/24fc0044-d2ad-46e6-bcb7-14c60e691a0f)


For the Customize template, we will configure it as follows


![{9B0E0668-8CF4-49FB-A9A8-2331C2F4EF05}](https://github.com/user-attachments/assets/92c4cbab-0895-40af-92aa-2d1ebc9dfc3c)



![{316A5C2D-80A9-487D-A9FD-509A8B2F5D8B}](https://github.com/user-attachments/assets/9a637779-2c87-421c-96b0-11246f3642af)



![{DFC9D061-E474-4BCB-8A8D-99682184B388}](https://github.com/user-attachments/assets/93eb8dd8-b8e9-4758-a126-7c85ebf57f17)


![{B5F0D352-AF1C-46B5-A20C-4C398246B9B4}](https://github.com/user-attachments/assets/d138929b-b1df-485c-ac80-c8821a250149)


![{29C1DADC-6832-4B0F-8360-55508C5FC46A}](https://github.com/user-attachments/assets/1f1a636e-ac42-4685-83e1-fe8d00a04e77)


Then click finish.
