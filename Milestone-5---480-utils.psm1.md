# Deliverables

## Video in Canvas
### Code: https://github.com/nicolas-tullio/Tech-Journal/tree/main/SYS-480


# Steps

## Licenses

### Request lisences for vSphere and vCenter via VMware Academy

https://itacademy.vmware.com/catalog?pagename=Software-Licenses-Repository

### Applying License to ESXi Host

* Navigate to Manage > Licensing > Assign license

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e776144d-4894-4d43-baf4-122162812f9a)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ea3cef7a-7da7-4471-a93a-b35f6790076a)

### VCenter License

* Navigate to Administration > Licenses > Add

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/5281f1b0-9589-495e-a772-962a46a44da4)

* Navigate to Assets > vCenter Server > Assign license

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/6ea6fc9a-ca74-4e80-9216-4b4302a33d98)

* Navigate to Assets > Hosts > Assign license 

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/daf301e1-92f1-404c-ad67-95d9b01ea42e)


## VScode Time

### Create subdirectories

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/77183ca2-72df-4ba3-bbd2-a81e6b9f0286)

### Create manifest

`New-ModuleManifest -Path .\480-utils.psd1 -Author 'nicolas-tullio' -CompanyName 'SYS480' -RootModule '480-utils.psm1' -Description 'vSphere automation for SYS480'`

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/36a392ba-c6a6-4728-9cb6-8b685a42ea9a)

### Update $profile to pull modules

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/0ed0f485-97a7-4355-bf46-44a597ba13f4)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4afa6574-26ba-480c-9eaf-9b08082ce500)

### Import module

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/fc87181b-1455-49cc-a515-7c5905155bab)

### Automate with 480driver.ps1

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/056989ef-f0d4-4c25-b62c-acd356736769)

### Begin coding in 480-utils.pms1
* NOTE: Add function call to 480driver.ps1
