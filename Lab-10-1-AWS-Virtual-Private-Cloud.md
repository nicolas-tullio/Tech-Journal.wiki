# Deliverables

## Submit Screenshot of your new VPC

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/69c496c1-b0ed-4644-b0fa-037b3f5f1563)

## Submit Screenshot of the created subnet

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/2b9be231-c1f9-40eb-bd61-6f290fd46514)

## Submit Screenshot of the attached Internet Gateway

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/5d2eccf3-4721-4b19-88b7-bce0dd21dd05)

## Submit Screenshot of the Route Table

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/aa37e335-ce91-4b2a-8951-42efce303017)

## Submit Screenshot of your Running Instance using your new VPC

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4a2dd320-108c-4e7e-a5b0-90a85f6fec20)

## Submit Screenshot of apache page loaded using Elastic IP

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/14973adb-007f-4e1e-ad53-3baaafad0580)

## Screenshot of your server web page loaded using a dns name

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/dd621ae9-52d8-44dd-bbc3-0c07023fb7d7)


# Steps

## Create a New Non-Default VPC

### Open the Amazon VPC console from Services in the AWS Console

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/18593e66-7ab3-4e5e-92ca-dff3126723ba)

### Choose Create VPC

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/1c89e835-413c-4bb4-82d7-191cd172e819)

### On the configuration page
* Choose VPC and More
* Enter a name tag for your VPC in the Auto-Generate field
* Select 1 Availability Zone
* Select 1 Public Subnet
* Select 0 Private subnets
* Customize the CIDR block to be a /24
* Leave defaults for everything else
* Click Create VPC

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/dc45c00e-86e1-4520-90c5-93d4b19d4d9a)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/12f10edb-dbed-4e18-816d-41b73515eb53)


## View information about your VPC

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/459ab54c-4105-46ae-aac2-3abab5167f7d)

### Choose Subnets and find the subnet that was created when you created your VPC

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/71597c07-79d1-4e5a-a384-10747e731d0c)

### Choose Internet Gateways and find the internet gateway that's attached to your VPC

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a5127e62-4a9e-4d4d-ba3f-540af0acbbea)

### Choose Route Tables. Select the custom route table (the Main column displays No), and then choose the Routes tab to display the route information in the details pane.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/90ab91c4-9844-4871-9c23-482d31fe141b)


## Launch an instance into your VPC

### Navigate to EC2 > Instances > Launch an instance
### Choose a Free-tier Eligible Ubuntu 20.04 AMI

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/9a1aca1b-54b0-4545-a893-ff26b6d7595a)

### Edit Network settings and choose the new VPC and subnet

* Add a rule to allow inbound HTTP

* Add a rule to allow inbound SSH

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ac186b6e-bd63-4a27-b7c1-d5a0bc6a3a93)

### Add Name Tag

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/318c7fb3-ef1a-472e-9420-a8921486b35d)

### Choose Launch instance and select keypair

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/1d7f2f22-dbca-4942-9827-9bf13a7267ba)

### View Instance details

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ca9c234c-1f07-4b92-9ce5-7ed020188a82)

* The Private IPs field displays the private IP address that's assigned to your instance from the range of IP addresses in your subnet.

* You will notice that no Public IP is assigned, so you cannot SSH into the system remotely


## Assign an Elastic IP address to your instance

### Navigate to VPC > Elastic IPs

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/3852a69b-124d-4edc-bdda-b6ced8fdc003)

### Choose Allocate new address, and then Allocate

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/550d3bab-b409-4301-b6df-28cc8423e71a)

### Select the Elastic IP address from the list, choose Actions, and then choose Associate Address

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/c6c7553c-c99f-4e1a-be89-14eda6efd2d8)

### For Resource type, ensure that Instance is selected. Choose your instance from the Instance list. Choose Associate when you're done.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/0fb49173-6fb7-4303-9e0d-e7285e5a00b5)

* Your instance is now accessible from the internet


## Configure a Web Service and Connect

### SSH into your instance

`ssh -i nicolas.pem ubuntu@100.25.253.125`

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/21f4b3aa-ba30-401e-befc-e3cc07052f0a)

### Install Apache2

`sudo apt-get install apache2`

### Start apache2 with systemctl

`sudo systemctl start apache2`

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e4dd56ed-e484-41d6-addf-f77e02f2467b)

### Can add/update your DuckDNS account for your new server (duckdns.org)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/db45d667-9b3e-42e1-8472-961c38dae170)

### It can take a bit to propagate across DNS
* Try: https://dnschecker.org/
* You can put in your hostname and run tests - after a while you will see it start to propagate across the world!

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/c9961627-d573-4520-9d7c-7e88253f73a6)


