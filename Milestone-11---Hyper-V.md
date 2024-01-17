# Deliverables
## Deliverable 1.  Provide a screenshot similar to the one below.
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b347bddb-7a94-44c5-97c1-9a2d81b5ca1f)

## Deliverable 2.  Provide a screenshot similar to the one below that illustrates that you have installed WAC and the extensions.
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a4bf6a61-d0ad-4d5a-822a-6d9955f94a52)

## Deliverable 3.  Provide a screenshot similar to the one below that shows connectivity from INTERNAL->WAN->GOOGLE Similar to the one below.
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/468e4743-5b55-42b3-b28c-d347b5a45422)


# Steps
## Installing Server 2019
Make a Windows Bootable USB with Rufus using the Windows 2019 Server ISO from the X: or from 192.168.7.240/isos or 192.168.7.241/isos. Install Server 2019 - DataCenter (Desktop Experience). Make sure to delete the numerous ESXi partitions from your server before installation. When prompted enter an Administrator password. I then installed Chrome and CRD via Powershell.

## Hyper-V
### Install the Hyper-V role on super17
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/32d094de-8258-433c-bf2f-c75f5614c7d0)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4da97d80-d8e7-42d0-83c1-ce252c94fee3)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/51734d82-aadb-4a7b-bf13-98aeb7b20b15)

### Open Hyper-V Manager to begin config
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/8a676575-7fe1-4279-acd5-495ac18ba54c)

### Open Virtual Switch Manager and make the following changes to the default vSwitch
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/74aee805-6692-4d2b-9a9c-0cf46c470845)

### Create a new Internal vSwitch with the following specifications
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/3a8ebb38-2b3c-43b3-9035-4d5f4bf49e83)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ff284488-773f-44a3-be0d-9e9fb085cc88)

### Make the following changes under Server Manager > Local Server
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/1265ce70-c67b-45b3-92e2-60ce892a320f)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d6367ec7-ba6b-4582-9cd2-acee2da7916c)

## Installing WAC
### Navigate to https://aka.ms/WACDownload and run the setup wizard with default options
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/f8af15f6-1f15-48ff-9548-13d905b3537b)

### Navigate to https://super17:443 and sign in
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/679c5493-161a-41ea-956b-e137b2a2b3cf)

### Click on the gateway
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/dca4d766-9487-45a5-886f-3a8c14a8ff99)

## HyperV VMs
### fw17 setup
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/971eb9e9-8f40-410b-b494-5ee154b62bb8)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d1aa9374-28ba-478f-9aa1-e4adab8e99ce)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d9c659f0-5203-44d9-9f49-debb9909dab0)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a569c0a1-70ac-4223-8351-f88fc0bbb338)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e2e16f20-449b-4e76-b775-dfd56d16cdb3)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/853ca6e1-284a-4028-afa3-b35e9c1d1543)

### Add a new network adapter for LAN-Internal to the FW VM; also disable secure boot
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ece5c9f9-6648-48da-af29-8b6434c52b65)

### Win11 setup
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/280fb72b-b86f-46e5-b44e-69769642164a)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/131e51e9-f6e8-4ef1-b355-451bde8a8b7b)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/35781f2b-503b-4e60-969b-77ec95a5fbea)

NOTE: Should be on Internal

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/0997520e-f70d-4037-9528-6b0512b8998b)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/bd880bfc-4280-47c6-a31c-e0c1442a1058)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/c2b13d21-c737-4224-9a3b-2fdd868cf043)

### Install pfsense on fw17 and configure the following IP assignments
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/7d829d5d-33c1-450a-b86a-139189f14032)

### Start Win11 VM and assign the following IP information
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d53352a5-88dc-41f1-8625-1ef7d1460269)