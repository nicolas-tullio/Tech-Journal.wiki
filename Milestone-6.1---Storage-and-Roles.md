# Deliverables:
## Deliverable 1.  Provide a screenshot similar to the one below that shows the NFS properties of your NFS share.
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/03c33606-110d-4495-ae89-d07e4cde4ce4)

## Deliverable 2.  Provide a screenshot similar to the one below that shows the uploaded file in your NFS share.
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/6cd734bc-55bd-4e59-99ac-61b0ed96d80d)

## Deliverable 3 Take a screenshot similar to the one above showing the second NFS Datastore
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/f921cc17-2e23-4edc-850b-d0a7cbd68591)

## Deliverable 3.5: Take a screenshot of your new VM like the one below
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/89df15c7-41ef-40f9-9199-d7835f764114)

## Deliverable 4  Login as alice and demonstrate you are limited to the VM placed in the alice folder.  Provide a screenshot similar to the one below.
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/212e5d66-6756-46b3-a68b-5636c04c01b7)

## Deliverable 5.  Provide a screenshot demonstrating that Bob's Take snapshot option is grayed out.
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/7f9cd979-2b96-4bd5-a068-50ae0ccb89a7)

## Deliverable 6.  Ok, we've decided that the Virtual Machine console user role has far too much power.  Figure out how to clone the role, name it something like "Virtual Machine console no power user".  Edit this cloned role such that those assigned that role will not be able to perform power operations.  Change the permissions for share-vms so that the restricted user group gets your new limited role.  Provide a screenshot of Charlie's VM with the PowerOn, Off actions disabled.
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/c85c267e-7ff2-4feb-9714-9560a85e5508)

# Steps:
## NFS File Share on Host
First, create the NFS File Share with the correct configurations:
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/0c6f9a1b-c0eb-41be-9339-2438d47bacc5)

To add a text file I created one on my Kali desktop and uploaded it from vcenter:
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ea8d96ed-66f0-4056-8774-75558ab94aba)

## Another NFS Datastore for VMs
Using vcenter - add a second datastore with the following changes:
* Name = Super17-NFS-VMs
* Folder = /mnt/student_vms
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/3fe7d586-6cb9-41e6-bd25-0dc756e65e53)

Next, we will use the Rocky Template to launch a new VM called “Super17-Rocky-NFS”
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/eef2be09-3590-4bcb-8ae1-e41ee3a98330)

## Roles
First, we create some new folders for organization and setup:

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/715c5204-77fd-417e-a3e3-f779d07514b8)

After this is done, we add 3 AD users (Alice, Bob, Charlie):

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4e38dc2d-3b8e-4eaf-b1e5-9cb8c969c81d)

Next, we create 2 AD Groups
* sys350-power-user (members are: alice)
* sys350-restricted-user (members are: bob and charlie)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b2559c54-e3fd-4712-916b-4e82b68b23f6)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/dbb93424-c2f5-47d3-a581-859cae269c72)

When trying to connect to vCenter as bob permission should be denied:

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b4c1d510-1fbe-4cc2-848c-9b20570bc1ab)

Add the following permission to the alice folder:

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/29726164-a53f-4d3e-97a0-18d7cfac3db8)

Then move **rocky-01-nicolas** into the alice folder. Login as alice and you should be met with a limited user experience:
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/cc0cd5c5-93fa-421e-a98d-84d22b675215)

Move **ubuntu-01-nicolas** into the shared-vms folder and assign the following permissions to that folder:
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4e7c0a2b-8abe-423e-b781-c0024f0df836)

Alice should enjoy power-level privileges over VMs in the shared-vms folder.  Bob and Charlie should be limited to a handful of console operations.

### Role editing
Navigate to this menu so we can edit the role permissions:
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/cce478f0-23d7-4c14-97e2-e64dd2c6e996)

We want to clone the role first and call it "Virtual Machine console no power user". Then we can edit the new role by unchecking _Power off_ and _Power on_:
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/70a031e9-9a00-41c2-97bb-9e93c4c246fa)

Now change the permissions for share-vms so that the restricted user group gets the new limited role:
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/bb8e56a7-a056-41fd-9f06-52c333b125a5)

Logging in as charlie will reflect these changes:
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/1f5a5265-c2c4-44ca-bbc3-1545263d1beb)

# Reflection
This lab was very straightforward for me and I had little to no hiccups. For this assignment, I've adopted a new Tech Journal method which I think adds significantly more detail and value to my entries. I will continue to follow this format going forward.