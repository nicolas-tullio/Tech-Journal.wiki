# Deliverables

Video in Canvas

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

## AD config


* Set admin password DONT FORGET IT

* Change the segment to 480-WAN

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/f081a2b6-8bc8-48cf-b62d-a2f3f5162a42)

* Give it an ip of 10.0.17.4/24 and a hostname of dc1

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b244b395-e983-4a21-8171-6f68b4f3ca68)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/2609c644-0f06-4f5a-9ba1-5c08a54bc21e)

### Powershell config via xubuntu-wan

* SSH into dc1

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/94044513-230a-4b78-8b62-73b402c85c2a)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ec94f5eb-de0a-4140-8faa-70a95a27103b)

### Install ADDS and tools

```
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools
```

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/497d2371-919b-4c2f-a6e5-018aa06b1512)

### Create AD forest

```
Install-ADDSForest -DomainName "nicolas.local"
```

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/de4ca5b1-216f-43c1-bd33-9d8a0141bc60)

### Install DNS and setup DNS records

```
Install-WindowsFeature DNS -IncludeManagementTools
Add-DnsServerPrimaryZone -NetworkId 10.0.17.0/24 -ZoneFile "17.0.10.in-addr.arpa.dns"
Add-DnsServerResourceRecordA -CreatePtr -Name "vCenter" -ZoneName "nicolas.local" -AllowUpdateAny -IPv4Address "10.0.17.3"
Add-DnsServerResourceRecordA -CreatePtr -Name "480-fw" -ZoneName "nicolas.local" -AllowUpdateAny -IPv4Address "10.0.17.2"
Add-DnsServerResourceRecordA -CreatePtr -Name "xubuntu-wan" -ZoneName "nicolas.local" -AllowUpdateAny -IPv4Address "10.0.17.100"
Add-DnsServerResourceRecordPtr -Name "4" -ZoneName "17.0.10.in-addr.arpa" -AllowUpdateAny -AgeRecord -PtrDomainName "dc1.nicolas.local"
```

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4ce8142a-6689-4449-86a6-e3656632f699)

### Enable remote desktop and allow through Windows FW

```
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name 'fDenyTSConnections' -Value 0
```

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4205cff8-3d62-4d40-8735-6101d7cb7480)


### Install and configure DHCP

```
Install-WindowsFeature DHCP -IncludeManagementTools
Restart-Service DHCPServer
Add-DHCPServerv4Scope -Name “Nicolas-Scope” -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active
Set-DhcpServerv4Scope -ScopeId 10.0.17.0 -Name "Nicolas-Scope" -LeaseDuration 1.00:00:00
Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain nicolas.local -DnsServer 10.0.17.4 -Router 10.0.17.2
```

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/85973429-d4aa-4f2e-9f8e-733e83bfb8d9)

Use Administrator for the last few commands:

```
Add-DhcpServerInDC -DnsName "dc1.nicolas.local" -IPAddress 10.0.17.4
Restart-Service DHCPServer
```

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/9eed40a3-933b-4795-91af-37063ab98386)


### In xubuntu update the DNS server and search domain

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/55e690ca-2d57-4ccd-83aa-254a2a4c45a6)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/dbe2edb1-53e4-4d8d-8873-73f9085e191c)

### Create named domain admin

```
$pw = Read-Host -Prompt 'Enter Password' -AsSecureString
New-ADUser -Name nicolas -AccountPassword $pw -PasswordNeverExpires $true -Enabled $True
Add-ADGroupMember -Identity "Domain Admins" -Members nicolas
Add-ADGroupMember -Identity "Enterprise Admins" -Members nicolas
```

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/633249e3-dac8-40e9-92a3-bebd23bc3a2f)
