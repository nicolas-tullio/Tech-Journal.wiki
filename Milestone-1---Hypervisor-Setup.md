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

### Install pfsense with default settings and assign interfaces

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/c3a4bb85-e0d8-48ec-8427-8af6242bb1c5)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d9a4bbcd-379b-40e3-a8d1-1e77f82767e2)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ad840e7d-141d-4e47-909e-c42f2d9446b9)

### WAN setup
* Do not use DHCP to configure WAN
* Enter your address 192.168.7.205
* 24-bit subnet mask
* For the WAN, the upstream gateway is 192.168.7.250
* Enter to bypass IPv6 Config
* Click n when asked about HTTP

### LAN setup
* Do not use DHCP to configure LAN
* Enter your address 10.0.17.2
* 24-bit subnet mask
* There is no upstream gateway on LAN
* Enter to bypass IPv6 Config
* Click n when asked about HTTP

### IP config

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/fa284f66-ed3b-4694-a356-46428a463d49)

### Take a snapshot

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4e780aba-cfe1-4087-a5e0-909d90a8fe39)

### Adjust fw VM settings 

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/99e861c1-9f69-4a01-a940-555fff12cc0e)


## xubuntu-wan

### Create a xubuntu VM with the following specs

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/9df6e8f0-ccad-43b2-b68b-a3682b30e70b)

### Install xubuntu via the uploaded ISO and take a base snapshot

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/834a9fec-f214-4cc1-b5dc-2a9048425990)

### Configure static IP

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/63afee8a-9853-4145-843d-8a85c9dc4337)

### pfSense config via web

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/dd24305a-23ea-4ac1-8982-6fd80efc3434)

## Record proof