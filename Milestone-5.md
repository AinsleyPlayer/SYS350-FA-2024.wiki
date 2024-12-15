For this lab, there isn't much to do notes wise, but I ran into several issues regarding a new license for vcenter, so at the bottom of the page I noted some possible fixes for the issues I ran into.

We already have Visual Studio Code up and running, so we are going to make a new code that will perform 6 functions from a list given to us. Due to my vcenter still not working or being accessible, I was not able to check and run the code, but when I had tested it before switching the license, it seemed to work okay.

Said code is listed under the Code section of github.

In regards to the issues I ran into, here are some possible issues and fixes:

Make sure DNS is working properly, you may have to check DC1, possibly configure a file, or fix it on the administration page.

Networking issue - if your IP does not say 10.0.17.3 in this instance, something is wrong, if your gateway isn't 10.0.17.2, and DNS 10.0.17.4, you may need to reconfigure what ever is incorrect.
 
Services - On your ESXI host, make sure that vpxa is running (that solved my 503 error on my admin page).

Time - Is your time synced up across boxes? If not, make sure they are.

Reboot - Try rebooting your vcenter box itself, and stopping and starting all services (service-control --status --all, then service-control --stop --all, and finally service-control --start --all)