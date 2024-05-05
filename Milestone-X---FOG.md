# Deliverables


# Steps

## FOG base

### Create the following VM for FOG

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/16c59432-1a00-47a6-b18e-30a0b8a2bba3)

### Create a sudo fog user

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/97c57818-855f-47a0-b686-bac10e13f672)

### Install OpenSSH Server and disable ipv6

`sudo dnf install openssh-server`
`sudo systemctl start sshd`
`sudo systemctl enable sshd`

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/0dcd1a74-870f-4a3b-ba49-479a840f8823)

### Power down, detach ISO, snapshot for FOG Base

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b189aa4d-c234-47f9-a393-1113bf2794d0)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/0247a6a7-88c5-491e-a922-1049c2ea5bab)

### Create new linked clone

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/86f65db7-0f74-49c0-8b27-5cdefebf29f6)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/067d1493-a727-4cbd-82da-8571aa4d1425)


## FOG

### Set hostname

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4c8447d9-850b-44c0-b196-5ce16f6fd216)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e4e9415d-7eb1-4cc7-b87f-a269c7450b0e)

### Set static IP

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/8f8ac3fd-d507-4dae-8de6-fb6f2856c18e)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/6beca09a-6a86-40d7-9a9e-86a0fe4d59f7)

* NOTE ADD CIDR and SEARCH DOMAIN

### Add A and PTR records for your fog server

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/5d7d7f3e-7670-4a26-b9e1-dc14f79ccdd0)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/cc967860-4c2c-4bc0-ba64-e09861e7e91b)

### Configure the second disk (see demo)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/83dd9a4f-5665-425d-b012-42ef3dea0ed5)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/dd34cd18-a929-4352-9ca1-1b4e94475388)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/146232e7-3d0a-459e-bdd7-ec1cbc18c069)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d2ed0d74-c511-42b2-be64-72a66fcdf4a5)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/1824a558-d4cb-4e46-9145-e7fbe4d89003)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/8bf9477e-248a-4b8e-8474-604874f48b5d)

### Install FOG

* INSTALL GIT

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/9bde535a-7203-4ec1-9c5c-c311a0db9319)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4c14d101-1186-4f61-94a5-57a7f8f0b8eb)

### Edit /images perms and firewall rules

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ffa9973a-7b8b-4abe-a8fb-14efc2938700)

### Continue installer via web

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/0c6a3930-7bcb-45e3-9e95-aa0ed10870c9)

### Once install is done return to ssh console

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/070e9db7-e9cb-455f-b636-947635c28da4)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/23fb3c4e-ebbc-40e6-ad8a-f3d16eb7d761)

### Login to FOG and change fog user password

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d16d5b04-995f-4775-8b55-68bf6a19aecd)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/583b4908-acbc-49d2-b726-1a3e671595b8)


## 5.2

### Configure DHCP options

 * Option 066/next-server is the IP of the FOG Server: (e.g. 10.0.17.5)
 * Option 067/filename is the bootfile: (e.g. undionly.kkpxe or snponly.efi)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/94158ff8-4dbc-40cd-88d5-8770663c0502)

### Create Image

* Boot capture target to iPv4 and perform a quick registration and inventory via FOG

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/7df0a11e-0a8e-47dc-8358-41fa0ee063f8)

### Create deploy VM and apply captured image

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/da60dd1c-edb1-447a-b892-2350fa3b8f49)

### Finishedm deployment

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/015de194-667e-4ec8-83d9-098aad851d88)