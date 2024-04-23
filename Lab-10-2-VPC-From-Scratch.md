# Deliverables 

## New VPC Details

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/933a6e99-0335-41ed-9b68-76e146a988d4)

## New Subnet Details

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/26ce6e60-0444-4c2b-8e7d-6017f50c2b39)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/5774e31a-4011-4379-b988-fea3a314b8b5)

## New Routing Table Details

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/bb4554a4-4531-429a-b739-1cb529ae4f87)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/3a947542-b208-4a3f-b470-4c2c4cb8652b)

## Pings from Private Instance (success to Public, Fail to Internet)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/9a026e41-77d7-43ff-9e90-8f396cf503e9)

## Pings from Public Instance (success to Private, Success to Internet)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d6f5cb40-3305-4500-b843-b57fd59d4893)


# Steps

## VPC Configuration

### Navigate to VPC > Your VPCs

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/181fdcaa-c1c9-4c70-b471-f6a86c382846)

### Click on Create VPC
* Name tag: `testVPC`
* IPv4 CIDR block: `10.0.0.0/16`
* IPv6 CIDR block: No need to change this, make sure No IPv6 CIDR Block is checked.
* Tenancy: No need to change this, make sure Default is selected.
* Now click on Create VPC

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/711e0adb-8b14-4fc7-b53f-b2188054dad9)

### Once VPC is created, click on Your VPCs

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/acf93d1c-26da-4c17-b002-92f2428ee37e)


## Subnet Configuration

### For the Public Subnet, click on Subnets from the left menu and click on Create subnet.
* VPC: Select `testVPC` from the list you created earlier.
* Name tag: `PublicSubnet`
* Availability Zone: Select `us-east-1a`
* IPv4 CIDR block: Enter the range `10.0.1.0/24`
* Click on Create subnet

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e90983fe-7a20-49bd-8246-d81e5143aa36)

### For the Private Subnet, click on Subnets from the left menu and click on Create subnet.
* VPC: Select `testVPC` from the list you created earlier.
* Name tag: `PrivateSubnet`
* Availability Zone: Select `us-east-1b`
* IPv4 CIDR block: Enter the range `10.0.2.0/24`
* Click on Create subnet

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a087aeb9-6986-4bcc-aa3a-9fc15a4bf7a2)


## Create and configure Internet Gateway

### Click on Internet Gateways from the left menu and click on Create internet gateway

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/f75d6d75-f855-48c5-a91c-a8ed7346b571)

### Select the Internet gateway you created from the list

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/9abfc24c-063e-480c-adde-fa89ea562bb2)

* Click on Actions
* Click on Attach to VPC
* Select test which you created from the list and click on Attach internet gateway

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ba8d9fd7-093e-424c-970d-ba136e0c588c)


## Create Route Tables

### Go to Route Tables from the left menu and click on Create route table

* Name Tag: `PublicRouteTable`
* VPC: Select `testVPC` from the list.
* Click on Create

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/2ecb75e0-3bfe-4ff5-849c-ae7a012dc82e)

### Repeat the same steps to create a route table for the RDS database tier (Private Subnet)

* Name Tag: `PrivateRouteTable`
* VPC: Select `testVPC` from the list
* Click on Create

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a863c473-571c-4426-ac0a-d3262d9a7879)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/8e8f297c-df40-4a3d-b52f-2c41c6377db2)


## Associate the public subnet to the public route table

### Select `PublicRouteTable` and go to the Subnet Associations tab
### Click on Edit subnet associations

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/fe07b45a-8e32-4502-b1dd-8a29a7c5862a)

### Select `PublicSubnet` from the list and save

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/885101cf-0687-4352-b151-00df9465fbbb)


## Associate the private subnet to the private route table

### Select `PrivateRouteTable` and go to the Subnet Associations tab
### Click on Edit subnet associations

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/444fd4f7-eba1-42a5-8ccb-6aa65e98edd4)

### Select `PrivateSubnet` from the list and save

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d1070fc1-00a7-4583-beb5-69b287b403f6)

### PublicRouteTable: Add a route to allow Internet traffic to the VPC.

* Select `PublicRouteTable` from the list.
* Go to Routes tab, click on Edit routes

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b5f259eb-3ee9-47eb-9865-f920021fb785)

### Specify the following values:

* Destination: `0.0.0.0/0`
* Target: Select Internet Gateway from the dropdown menu to select `IGW`
* Click save

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/7a2d48af-ddff-4a21-bf80-b8ae89067234)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e3d10523-0643-47ed-aa34-92de8aa3e9f9)


## EC2 Instances

### Launch 2 Free-Tier EC2 instances
### Make sure to assign your new VPC and subnets when configuring
### One on Public Subnet
* For this instance - make sure to "enable" auto assign Public IP

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/8bc015e5-f3ae-4a2f-84d8-3ea59fba66a1)


### One on Private Subnet
* For this instance - leave auto-assign IP as disabled

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/476d9024-6fb1-4aac-93e7-4f89935b5540)

### SSH into your Public Instance with your private key

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e5d40032-b70c-4f39-92a4-a6303bbc5208)

### Use scp to copy your aws ssh key to the Public instance

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/01b70ba7-ec7c-4986-87ba-87ab67d5853c)

### You should then be able to SSH from the Public Instance to the Private Instance

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/7d0c90d9-63c1-493a-88d6-c7a8dfae2ce7)

### The Private Instance should be able to ping the Public Instance but not the Internet (Screenshot)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/9a026e41-77d7-43ff-9e90-8f396cf503e9)

### The Public Instance should be able to ping Private Instance and the Internet (Screenshot)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d6f5cb40-3305-4500-b843-b57fd59d4893)
