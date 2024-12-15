## Tutorial 3 services:

`microstack.openstack catalog list` is run to list services and their endpoints
"internal provides access for other OpenStack services.
admin provides access for the admin project.
public provides access for other projects.
For security reasons, those might be bound to different IP addresses, subnets or even physical networks in more advanced scenarios." -OpenStack Tutorials

![{851E3624-253D-4642-B299-8F2A282426A2}](https://github.com/user-attachments/assets/65bdb7d5-3c8a-4e64-a2e1-aab6d09db09f)


***

`microstack.openstack user list` was run to list OpenStack users

![{0E4BE6BD-4C98-4F92-A664-FFD2709C326C}](https://github.com/user-attachments/assets/e84b8d6a-ec31-4b26-93f7-ba94036751d5)


***


`microstack.openstack image list` is run to list all images uploaded to Glance

![{F26DBDEC-9C99-4EB4-9F09-72A6954C3C33}](https://github.com/user-attachments/assets/a23b691e-f5e7-4edf-b645-2cdda8483d4c)


***


`microstack.openstack network list` lists all virtual networks created by Neutron

![{4B4898E9-FD0C-4D3A-B1BB-2DCFF8946565}](https://github.com/user-attachments/assets/b98dd190-43e9-415e-924f-f6fb189d6218)


***

`microstack.openstack hypervisor list` lists all hypervisors that are managed by Nova

![{592D4421-F2E0-4982-B62D-9D73E2437382}](https://github.com/user-attachments/assets/b1ff3535-9cb7-492b-ab28-afe6f9d50c51)




***


## Tutorial 4 Services


To change the theme  click into Overview, then click the drop down of the active user (which in this case is admin) then under themes, you can click whatever option you would like 

![{0E645AB6-7AF4-4055-81A9-71BF26E52F01}](https://github.com/user-attachments/assets/2bb73f55-45ce-4ca7-96d6-442eba04bddf)


***



To create a new admin user, click into the Users tab under the Identity drop down

![{CE8DB241-FCC3-4A67-A245-A212A62AD9C0}](https://github.com/user-attachments/assets/c9e82ef6-7fa8-4384-8171-1aa099ef1503)


click create user, and do the following, making sure to put them in the admins group, and click create


![{8D1DD0AD-DF61-4448-B2F6-C5B7AB3D6662}](https://github.com/user-attachments/assets/5ba9b195-a0d8-4fe9-9326-a96f57115ca7)

***


On the top left of the page is a drop down menu that is titled "Project", where all of your projects would show up. This menu is split into three sections API access which has information about the API endpoints, Compute which has access to project compute resources like instances, and Network which has access to project network resources like virtual networks.

![{993F14A2-E036-4ABE-9B03-04ED0BDAB044}](https://github.com/user-attachments/assets/a2bce7fe-875a-467f-995f-081286242d5e)


***

The admin menu has five sections Overview, Compute, Network, System, and Optimization, some give information while others give access to systems.


![{702FCE95-F526-478F-8DD6-4293F1AD2160}](https://github.com/user-attachments/assets/3b6187d6-93b2-4ec9-ab75-e9c0ccf46848)


***

The identity menu has six sections Domains, Projects, Users, Groups, Roles, and Application Credentials, each gives access to their respective namesake. 

![{61087CED-8A4C-47D3-8F12-4B1672F22870}](https://github.com/user-attachments/assets/9fa0d704-3208-4edc-b766-e2d785d6d9b1)



***

## Tutorial 5 Templates


We will be going over how to manage images and we will start by downloading this https://cloud-images.ubuntu.com/focal/current/focal-server-cloudimg-amd64-disk-kvm.img?_gl=1*820mro*_gcl_au*MTQzNjE3MTc1NC4xNzM0Mjg5MDIw&_ga=2.85916314.2034667686.1734289017-2019725824.1734289017 and uploading it with the following command:
`$ microstack.openstack image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/Downloads/focal-server-cloudimg-amd64-disk-kvm.img --private ubuntu-focal`


![{5C554716-A177-46C3-8274-A64092521361}](https://github.com/user-attachments/assets/0945d5d0-7d11-4317-8a5d-087a29552fdc)


and then we can list all images with the command:

`$ microstack.openstack image list`


![{2FCF830C-BD7B-4228-93A9-04CA1E62321F}](https://github.com/user-attachments/assets/e14615f2-8fa5-478e-96d4-7545491c74dd)


You can manage your images as we had mentioned earlier 


***

To manage flavors through openstack, use the command:

`microstack.openstack flavor create --ram 1024 --disk 10 --vcpus 1 myflavor`


![{BBEB20D8-F97D-4B79-A3D3-E7583443FE12}](https://github.com/user-attachments/assets/7eab2011-0ce3-4453-8d74-586108c0a29e)


to list all flavors use the command:

`microstack.openstack flavor list`

![{0F2B181A-99A7-4E07-BCAA-A64FA61D4363}](https://github.com/user-attachments/assets/ab08e54f-0e9f-426e-bb4b-c186225ec760)



***


To create a new domain, we can use the command:

`microstack.openstack domain create --description "My domain" mydomain`


![{3E840FEE-4250-44C8-93F3-330CCB66B6B7}](https://github.com/user-attachments/assets/f79b9887-714c-44ae-9739-09c51050ac90)


To list all domains, run the command:

`microstack.openstack domain list`


![{85CA46DB-DCF3-41F9-88B8-27CCEFDC3336}](https://github.com/user-attachments/assets/e70ef474-1711-4c1b-b01f-cef2ab06f50f)


Because one is needed, to make an admin user in this new domain run the commands:


`microstack.openstack user create --domain mydomain --password admin admin`

![{E7F7FC09-F2E1-4403-973A-4C5D4D21FDBD}](https://github.com/user-attachments/assets/e8ea908a-59ba-4bb5-aeee-5ed46fa55de0)


`microstack.openstack role add --domain mydomain --user-domain mydomain --user admin admin`

![{5DAD9AD5-4912-4429-9353-A53F1380FE66}](https://github.com/user-attachments/assets/3987f203-492b-41da-b7da-30bdfc5eb92c)


![{E5DF0FE0-2D29-4CB2-8878-91BA4780721C}](https://github.com/user-attachments/assets/5a14af95-b190-43ff-9ce4-d51abb7cf776)


You can log in to the OpenStack dashboard using the following credentials:

Domain - Type mydomain

User Name - Type admin

Password - Type admin



***


So to create a member role, use the command:

`microstack.openstack role create _member_`


![{C46969DF-93FA-47DF-84CE-36A780B582C7}](https://github.com/user-attachments/assets/9b56a89e-1c22-415b-83fb-acdfc633ed26)


and to list all of the roles use the command:

`microstack.openstack role list`

![{D5727C81-07E7-474E-9457-42B939BE83D0}](https://github.com/user-attachments/assets/799342fa-29a8-42d5-9446-c0e72995faf8)


https://champlain.instructuremedia.com/embed/78638104-3c03-4692-8634-99c24e037ff2