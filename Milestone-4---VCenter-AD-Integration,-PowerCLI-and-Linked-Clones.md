# Deliverable

### Video in Canvas Studio

# Steps 4.1

## Set up AD Certificate Authority via Powershell

### Install ADCS

`Add-WindowsFeature Adcs-Cert-Authority -IncludeManagementTools`

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ba8cc077-569f-409e-92ea-ba9a6b740197)

### Create certificate authority

`Install-AdcsCertificationAuthority -Credential (Get-Credential) -CAType EnterpriseRootCa -CryptoproviderName "RSA#Microsoft Software Key Storage Provider" -KeyLength 2048 -HashAlgorithmName SHA512 -ValidityPeriod Years -ValidityPeriodUnits 5 -CACommonName "nicolas-local-CA"`

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/06fe3e21-0306-4994-9f57-be9fde6f49c3)

### Command breakdown

```
* Install-AdcsCertificationAuthority: This PowerShell cmdlet performs the installation and configuration of the Active Directory Certificate Services (AD CS) Certification Authority (CA) role service1. It sets up a CA that can issue and manage digital certificates.
* -Credential (Get-Credential): This parameter allows you to specify the credentials for the installation process. The Get-Credential cmdlet prompts you to enter a username and password interactively.
* -CAType EnterpriseRootCa: Specifies that you want to install an Enterprise Root CA. An Enterprise Root CA is a trusted authority that issues certificates within an organization.
* -CryptoproviderName “RSA#Microsoft Software Key Storage Provider”: Specifies the cryptographic provider to use. In this case, it’s using RSA with the Microsoft Software Key Storage Provider.
* -KeyLength 2048: Sets the key length for the CA’s private key to 2048 bits.
* -HashAlgorithmName SHA512: Specifies the hash algorithm to use for certificate signing. SHA-512 is a strong and secure hash algorithm.
* -ValidityPeriod Years -ValidityPeriodUnits 5: Sets the validity period for issued certificates to 5 years.
* -CACommonName “nicolas-local-CA”: Specifies the common name (CN) for the CA. In this example, it’s named “nicolas-local-CA.”
```

### Created CA

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/9d973558-53b5-4a21-9d37-9d298a45ec56)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/3b56f41c-a5c4-4475-9310-f17ff3f555ca)


## vCenter config

### Navigate to SSO > Configuration > AD Domain

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4bd60455-d935-4823-8729-eb44430a08c9)

### Select join AD and enter the domain info

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/9347c230-afc5-4ab4-b755-9521c96686fd)

### Reboot vCenter

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/5005db5b-599c-405b-9f23-0e68026db516)


## AD Config

### Create OUs

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b3f3ea4a-3780-4c4f-8164-57004a102a6c)

### Create `vcenterldap` user

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/34b46876-cab8-4960-bde1-187e1756f999)

### Move named domain admin into Accounts OU

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/96189ec6-cba5-4ebd-ae27-86bd1d7ec378)

### Create vcenter-admin group and add named admin

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/1b8b923e-b539-4ed4-aa3f-b73eddc31670)


## Certs

### Use this command to pull the cert we created on dc1

`openssl s_client -connect dc1.nicolas.local:636 -showcerts`

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/382e3432-2602-4666-931d-2a271ab9740e)

### Save to file

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/9ef8dfd8-824c-403e-9c9e-c8001dfaf1e1)


## vCenter continued

### Navigate to Administration > SSO > Configuration > Identity sources > Add

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/eedaf765-6529-42dd-907f-6a706aa2d6af)

### Select AD over LDAP and configure the following info

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/6b1c1fd3-a060-4604-a1b9-f055d51ac1e7)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/1caa0d6b-9bd9-4275-a0aa-1ed434078646)

### Navigate to SSO > Users and Groups > Groups > Administrators > Add members

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/7e15b7f8-fd24-427f-91c1-a5b149e9ac74)

### Search nicolas.local for the vcenter-admins group and save

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b6c9c759-3ca4-490b-ae3d-1383017bbceb)

### Log out and log back in with your named domain user

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/98856852-10fd-4bbf-ae35-1f4583fa0a43)


# Steps 4.2

## Follow Xubuntu dependencies for Powercli and Ansible on xubuntu-wan

`https://greenmountaincyber.com/docs/topics/vmware/powercli/xubuntu-dependencies`

### Ansible

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/89f66bd6-32b3-4de6-adad-b27c4504dd2f)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d786a06a-9a8b-4a5e-82ac-78be1b2b8bde)

### Powershell

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/45c3247a-f962-4ca2-b64d-989224080e38)


## Powershell config

```
$vserver="vcenter.nicolas.local"
Connect-VIServer($vserver)
$vm=Get-VM -Name VMNAME
$snapshot = Get-Snapshot -VM $vm -Name "Base"
$vmhost = Get-VMHost -Name "192.168.7.29"
$ds=Get-DataStore -Name "datastore1-super19"
$linkedname = "{0}.linked" -f $vm.name
$linkedvm = New-VM -LinkedClone -Name $linkedName -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
$newvm = New-VM -Name "NEW VM NAME" -VM $linkedvm -VMHost $vmhost -Datastore $ds
$newvm | new-snapshot -Name "Base"
$linkedvm | Remove-VM
```

### dc1

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/76d542bf-4162-403b-883b-af31d2c8f74a)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/1a99a56c-babe-4f31-bb40-7b07dae8017c)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ce294489-c600-438f-92ca-e5f7ee372f09)

### Xubuntu

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/c227c7d0-7e25-4edf-8f0d-430595fb9ea2)

### pfsense

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a6322f03-435b-4d19-87d0-00f65b3e20d8)


# Steps 4.3

### Sort VMs into folders

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4db913b6-86d0-4e89-8507-66ecd36dc342)

## Ubuntu

### Upload ubuntu 22.04 ISO to your datastore

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/095ddc38-d6e7-470a-85e9-9ec11d83f0b8)

### Create ubuntu.server.base with the following settings

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/594938bb-1d92-4330-b757-5018f9226604)

### Start the VM and install Ubuntu server

`https://greenmountaincyber.com/docs/topics/vmware/base-vms/ubuntu-server/`

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/3fb15705-773d-435c-851a-26216171e932)

### Disable ipv6

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e55be979-0f45-4ef1-8278-3b4fc00c5efc)

### Pull down the following script and execute

`https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-server.sh`

### Shutdown, remove CD and take a snapshot called base

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e7e9cf5d-da60-44e5-a331-7c41d809399b)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/be7a51dc-5cab-45fe-9ea3-58b6803fa143)

### Linked clone config via PowerShell

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/738f7591-56b9-419e-81ef-c5a1ce3f3ad3)

### Move AWX to PROD and start the VM

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/86955951-5741-4cbb-9bff-66fa891683fb)

* `ip a` shows DHCP address was grabbed