# Deliverables

# Setup
### The initial setup for this lab/class required some physical configuration, those steps were as follows:
* Ensure that the Super Micro server has an uplink connected and plug in the USB containing ESXI 8
* From a cyber.local workstation, use a browser to the IP of the Super Micro
* Login to the IPMI using the provided username and password
* Use the iKVM + F11 to boot from the USB with ESXI on it
* Follow the setup to install ESXI
* After ESXI is installed, go to the configured IP and you should see vSphere

## Datastores

### My super19 only has one drive so I just renamed it to include the super name

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/33e2606c-6386-4bbf-938f-813380602cff)

### Enable SSH

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d17eaf16-b5dc-402c-9423-6851229314cc)

### ISOs

For this step, the provided server was not responding so I uploaded the ISOs manually from the X: drive via ESXI

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/da7b0063-5831-4aaa-a5fc-cf6c82d3f523)


## Networking

### vSwitch

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/bddb891a-5960-41b2-b33c-05167f716b3e)

### Port groups

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/692064c1-7639-4a11-97e5-4b31d0a6cf69)


## 480-fw

### Create fw VM with the following specs

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/391e32d3-325c-4dc8-b290-194c2f8ae5ed)

