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

