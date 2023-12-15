# Deliverables

# Steps
## Installing Server 2019
Make a Windows Bootable USB with Rufus using the Windows 2019 Server ISO from the X: or from 192.168.7.240/isos or 192.168.7.241/isos. Install Server 2019 - DataCenter (Desktop Experience). Make sure to delete the numerous ESXi partitions from your server before installation. When prompted enter an Administrator password. I then installed chrome and CRD via Powershell.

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

### Repeat these steps for a vSwitch called nat
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/fe873815-c064-47ac-a100-268f363dab88)

### Make the following changes under Server Manager > Local Server
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/1265ce70-c67b-45b3-92e2-60ce892a320f)
