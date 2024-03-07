# Deliverables


# Steps

## Installing Win Server 2019

### Pull ISO to your datastore on ESXI

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/681da92a-5dbe-44db-9322-4fbd50d3245c)

### Create new VM

* 4gb RAM
* 90gb HDD
* Network adapter on VMNet for now
* SELECT THIN PROVISION!
* Don't forget to connect ISO

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/fe27619a-d8b2-45be-af0d-d36f0027975f)

### Win Server Install (Standard - Desktop Experience)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d14697e2-a3d3-48bb-a297-05cdd68ee2ed)

* On this screen, use CTRL+SHIFT+F3 to enter audit mode

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/bd266e3e-afed-4b7d-b148-5e894cb9413b)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/f22a192d-18b1-44ff-910c-687348fb57d1)

### Sysprep
* Do NOT touch the open dialogue until finished sysprepping
* Open Powershell, enter ‘sconfig’

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d3e36274-a352-4ae4-bf19-5fba54aef1a3)

* Select 5: Change to manual windows updates
* Select 9: Change timezone to Eastern
* Select 6: Install updates - ALL

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/2d8270f6-d167-4ff1-99ba-092fca0294da)

* Install VMware tools

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/aee8120d-cec5-471a-a8b3-f69894b8af70)

* After you have installed all updates, VMWare tools, and restarted, then pull down the following Sysprep script: https://tinyurl.com/480sysprep 

Edits to script:
* Comment last 2 lines
* Uncomment all lines pertaining to creating the deployer user

Run the script and reboot:

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b4e2e7c4-e464-471b-b10d-03f11851a486)

Finish sysprep:

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a97338fd-b0fc-4d44-9263-2eb9190fd880)

### Cleanup and snapshot

Shut down and remove the CD/ISO from the VM

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/aab1b834-0925-4033-b073-0578abbb5a6c)

Snapshot the VM as Base

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4533b4bd-13d8-4323-9806-aaf16411ce84)

