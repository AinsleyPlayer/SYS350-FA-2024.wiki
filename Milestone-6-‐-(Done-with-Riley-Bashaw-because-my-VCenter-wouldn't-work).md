Started off by creating my additional vswitches, MGMT and DMZ.

{76644EA3-D937-4544-A0CD-1C32A0E87683}

Connected them to PFSense

{6F4CC332-86B4-4D09-B77A-41CA04BCBF13}

Configure DMZ and MGMT with IPs for the lan: {9CF055DC-23E7-485D-AAA8-4FC7E9CEA830}

Create users for the groups sysadmin and webdev all within your AD Users and Computers:

{6D8074A5-8891-4E8F-B4E0-7067A2AF0709}

{EE34BF72-527F-4002-8858-0F7834021628}

{A9EDEE6C-BC0A-44CF-B301-31A20CC73039}

{BF7A7315-5A68-42E3-B9AD-38F6AC9E44CE}

Folders for cloned vms. {71733C89-D4E3-4CC4-9443-51C88A7879C9}

Attempted to get the firewall fully working (Should work fully in theory) {E05787AA-21CE-441F-A991-D13493D2625F}

{B5DD3011-5392-4972-A2CF-A465298CE162}

{B38AB2BE-FFC0-482F-BB37-6A9BDFF897EE}

Reflection: Tried various times to get the network properly accessible, was able to ping both 10.0.6.2 AND 10.0.5.2 *(DMZ and MGMT) from my other machines but were inaccessible from the cloned VMS. permissions were set properly as you can see and AD accounts and groups. Networks were set up properly per my documentation but something kept going wrong. folders were created and properly set. Firewall was also set up as seen in the above pics. The only reason we couldn't get servers fully going was due to the ongoing networking issue. Fortunately however, most deliverables have been completed and time is limited.