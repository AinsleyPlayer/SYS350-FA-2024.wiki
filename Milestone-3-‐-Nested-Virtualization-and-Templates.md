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


![image](https://github.com/user-attachments/assets/e4f2744f-7459-4150-b0f4-679c0d1a1597)


![image](https://github.com/user-attachments/assets/763a0ab5-ba9a-4306-b5a5-abdcf32625e3)


Make sure to rename it to 'nested1'


![image](https://github.com/user-attachments/assets/d5fa0239-8680-408d-88fe-06073b1a8249)


Connect it to our super


![image](https://github.com/user-attachments/assets/e7604779-4806-4a10-a5c9-4f26d6e1ffad)



The template is fine


![image](https://github.com/user-attachments/assets/c3347f56-775f-423a-a7c4-219a51b3aa0e)


Accept the agreements









