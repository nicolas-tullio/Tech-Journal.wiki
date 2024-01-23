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

* From there I configured my datastores, vSwitches, and corresponding port groups
* Using the uploaded ISOs I created VMs for a pfSense Firewall VM and a Xubuntu management VM.

