# Deliverables

## Screenshot proof of running VMs within 480-nicolas datacenter

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b1c57f14-2e79-486f-97c0-58cb312ce02c)


# Steps

## Download the vCenter to your datastore

### Upload the VMware ISO via the datastore browser

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4a8c3ef5-c9e0-4366-a424-a639aed4c523)

### Edit xubuntu-wan and connect the VMware ISO to the CD ROM

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/bb3bd543-6a31-4903-89c0-fab0ed139687)


## Run the installer on xubuntu-wan

### Mount the ISO

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4a6c0604-c03d-4f67-82fc-307af33cc759)

### Navigate to the mounted installer and run it

* Choose install

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/07c99564-1c31-4dab-a186-b6179b8944b6)


## Installer Stage 1

### Enter the following setup information using the your ESXI IP address and login

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/307722a9-bd7a-4b67-a587-eac78191740a)

### Enter VM info 

* Name should be `vCenter` to make use of the DNS record we previously setup

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/7e9caa49-9a83-434c-8f34-cb8df30c7c64)

### Default deployment size of `tiny`

### Select datastore and enable thin provisioning

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/f11e0d28-cd76-4ffb-945f-2cf21c9f0fe3)

### Configure the following network settings using the IPs of our VMs

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/88d3a5c6-bf6a-43bf-af4c-6ee50f8ccb39)

### Review and finish

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/49b7af01-7289-4fdc-870a-d198b9631c21)

### Completed install

* TOOK FOREVER

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/284261d4-3a63-414a-b735-c3cdabf6d230)


## Installer Stage 2

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/3db9a48e-b060-4bfc-a376-e76ad6af5cea)

### Sync NTP servers (will help with LDAP)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/f4cdcfec-fff5-4798-806f-a669a7e19bd3)

### Login prompt

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b917e4df-f713-47a3-95fc-bcd079eff4c3)

### SSO Configuration

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b9dcf51c-a5c5-4ddc-aef4-abf215d344e2)

### Review and finish

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/7c5a0045-0254-4180-b167-4973aba11766)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ad3b7fbd-41f2-4fa0-afa2-be5e82024e5d)


## vCenter config

### Login to vCenter

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/430fd24b-e128-457f-beb7-75021e8577b4)

### Create datacenter

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e70ba228-4c5b-4815-9f6c-6e9ef6814123)


## Add ESXI as host

### ESXI IP

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/40038de0-807c-41dc-9abe-42eb30ce9a50)

### ESXI creds

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/264ce588-fde2-480e-8492-207d9ebda571)

### Host summary

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/618f7863-ccb6-4826-a9ac-a6697541689d)

### Apply license 

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/0f82a827-ed38-4aad-a2af-71081e39d359)

### Review and finish

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/1c925e1c-3cf5-448e-a94a-e94e45ab2ee5)