# Deliverables

## Take Screenshots (2) showing Public Instance webpage from workstation browser on port 80 and 8080

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/908bb8a3-673f-40bb-b44f-610657b0ff5e)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/738c6c4d-9939-4c57-83f9-5f760e12e7a8)

## Curl from Private instance to Public Instance webpage on port 80 and 8080

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/506d1204-d688-4c11-bbc1-6231e9311b59)

## cosmosweb FTP banner from Private Instance

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/0afd2d48-12e3-49e9-9033-4fd72671dbe1)

## Blocked port 8080 to Public Instance Web from your workstation

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/c02dcbeb-f0a0-48cb-8374-47ebb75e471d)

## Successful port 8080 curl from Private Instance

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/9aac3554-d9fa-498d-8e94-87cb6266aa68)

## Blocked/Timed out nc on port 21 from Private Instance to cosmosweb.champlain.edu

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/0e55c500-0953-49e3-b351-4a7f91a9688e)

## Public NACL rules

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/424e639b-4807-4287-9226-f4be20365b16)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/2025d4a4-9bc3-4b8c-a07e-66050bcf97e5)

## Private NACL rules

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/eab9ca96-a466-43c0-8200-b5c361540810)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e7c10dd7-257f-4f9c-91fa-60ee64c243f0)


# Steps

## You should set up two instances on your Public subnet - one will be a Jump Box-Bastion Host, the other we will use as a web server

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4e3575fe-01bc-473c-ace2-6e3bad038012)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/2f195f27-8ad9-4c66-a48d-d8ff0dd6d3b1)

### SSH into the instance to be web server

`ssh -i nicolas.pem ec2-user@54.81.142.24`

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/26a38520-1f76-46a2-ab9f-ee0994c8e244)

### Install apache

`sudo yum install httpd`

### Create a text file as /var/www/html/index.html and out your name, class name, and other identifying info (this will be the home page)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/80b99eec-e1ea-49de-8173-4779eec119dd)

### Edit /etc/httpd/conf/httpd.conf - find "Listen 80" and add a new line that says "Listen 8080" so that your server will listen on both ports

* Should look like:

```
Listen 80
Listen 8080
```

### Start the httpd service

`sudo systemctl start httpd`


## Jump Box

### SSH into your public instance to be used as a Bastion Host

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/73c9aad4-227f-41dc-b972-6521301cf480)

### Make sure you can ssh into the other Public Instance from the NAT Instance

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/dbc26087-9818-4302-a62d-9e768377f518)

### Make sure you can ssh into the Private instance from the NAT Instance

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/22b01757-4584-4b0f-a56c-9f72e6389113)


## Security Groups Update

### Public-Web instance should allow port 80 and 8080 inbound and all outbound

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/6343f2fd-5828-44e1-a287-bbcf06833c13)

### Public-Bastion should allow SSH inbound from All and all outbound

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/eddc86dc-43ff-456d-8c45-ae836d4d20c1)

### Private-Instance should allow SSH Inbound from all and all traffic outbound

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/22164cb7-3e00-498b-a14b-e946e113c22f)

* NOTE: MAKE SURE TO ASSIGN GROUPS

### Test access to your web server, should be able to access

* Webpage from workstation browser on port 80 and 8080

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/908bb8a3-673f-40bb-b44f-610657b0ff5e)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/738c6c4d-9939-4c57-83f9-5f760e12e7a8)

* Curl from Private instance on port 80 and 8080

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/506d1204-d688-4c11-bbc1-6231e9311b59)

### Test FTP access from Private instance

* Run "nc cosmosweb.champlain.edu 21" from terminal
* This opens a direct TCP/21 socket to the FTP server
* Take Screenshot of banner

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4e35cbb6-999c-4aef-9016-c66d92ef848d)


## NACLs

### In VPC console, create 2 NACLs (Public and Private)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ec4af53b-0026-47df-a531-0c2d498ea0d1)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/be0a0b0c-7abb-4652-9288-a146d6d0cdeb)

### Public Subnet:
* Allow Internet access to port 80 on your Public Instance (web server)
* Allow Private Subnet access to port 8080 on your Public Instance (web server)
* Block Internet access to port 8080 on your Public Instance (web server)
* Allow all other inbound access
* Allow outbound Internet access 

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/cdd1e50c-f570-48c4-9546-4d48a86ccb7e)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a42e15a2-388a-404a-b48e-d7d556e96a2d)


### Private Subnet:
* Allow inbound SSH to your Private Instance from your Bastion-Jump Box Only
* Allow all other inbound access
* Block outbound access to FTP (port 21) from Private subnet
* Allow all other outbound access from the Private subnet

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ffe85a96-f7f6-4260-8079-5e67abc9bf1b)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/17225295-db29-4831-8662-06d49699f699)

### Update subnet associations for new NACLs