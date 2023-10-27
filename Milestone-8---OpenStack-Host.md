# Deliverables
### Deliverable 1.  Provide a Screenshot that Shows the CRD Banner and the running version of Xubuntu similar to the screenshot below
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/30804495-b4b6-4492-b9e5-023e597e7bb1)

## Deliverable 2.  Provide screenshots that shows your running OpenStack Dashboard similar to the one below that includes your running instance and has identifying information about your group!
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/de98e155-160f-493f-b72f-a805b530282a)


# Steps
## Prepare USB Installer
Simple bootable USB setup (the only issue I had here was trusting a USB with Ubuntu server on it instead of Xubuntu)

## Prepare Super for installation
Using the IPMI IP address and the provided password, connect to the super via IPMI. Connect the bootable USB and launch iKVM

## Install Xubuntu on Super
Reboot the super and enter the F11 boot menu. Boot from UDISK USB. Install Xubuntu as normal using DHCP to gain internet access. Once Xubuntu is installed, install Chrome Remote Desktop. This is something I've had issues with in the past and again encountered a few hiccups. I was able to successfully install CRD via SSH.

## Install OpenStack
* Install MicroStack from the beta channel:
```
sudo snap install microstack --devmode --beta
```
* MicroStack needs to be initialized:
```
sudo microstack init --auto --control
```
* This takes around 10-15 minutes to complete
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ba7e2574-8d73-4f1d-b72c-a332c8f28b83)

## Accessing OpenStack
* Obtain the admin password:
```
sudo snap get microstack config.credentials.keystone-password
```
* Open https://10.20.20.1 in the Xubuntu browser and login with “admin” and the password
* Browse to Compute -> Images and there is an image of CirrOS added during the build
* Launch your first OpenStack instance (VM) called “test” based on that CirrOS image
* (the default cirros password is “gocubsgo”)
```
microstack launch cirros --name test
```
* The resulting output should provide the information you need to SSH to the instance:
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/3883e255-1303-4b17-8c78-e9338e5411b7)
* Now that you are connected to the instance you can use normal Linux commands
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/45751061-c3f7-4b67-9634-3d2e1adcf989)
