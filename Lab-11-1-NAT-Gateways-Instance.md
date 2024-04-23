# Deliverables

## Screenshot of your PrivateSubnet RouteTable showing it is using the NAT Instance

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/88e37f69-8dd5-4690-acd4-5ca5c142367e)

## Screenshot of a successful ping of 8.8.8.8 from your Private Instance

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/11025a21-646b-44a8-986a-ff9ebd50f2a1)

## Screenshot of successful nc install on Private Instance (just running nc and getting the error is fine)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/265069b4-8866-4a6d-a798-c66fa3fbd5a3)


# Steps

## Setting up NAT Gateway Instance

### Go to VPC > NAT gateways > Create NAT Gateway 

* Make sure it is on the VPC and Public subnet created in Lab 10
* Also tell it to assign a Public IP
* Click create

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/7be36252-7203-4598-b760-2f907d2191ee)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b8d19084-f7c8-431c-8eba-bb292ab7163c)


## Updating Private Subnet Routing Table to use NAT Gateway

### Navigate to Route tables > PrivateRouteTable

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/2f834f37-9de7-4acf-b93f-f34d232738d6)

### Specify the following values

* Destination: `0.0.0.0/0`
* Target: Select Instance from the dropdown menu to select the NAT Instance id #
* Click on Save routes

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e9a8e7ac-1388-4c15-bbab-935b2ee91532)

### Your Private Subnet Route should now look something like:

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/092f5ee1-d68f-4702-8401-796d036ddaba)

* Now the Instances launched within PrivateSubnet will have access to the Internet through the NAT Instance


## Validate NAT Instance

### SSH into your Public Instance from last week
### Then, from that Public Instance ssh into your Private Instance

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/80e0b15a-9960-4820-ae97-b12cd765ed6e)

### Your Private Instance should be able to ping 8.8.8.8

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/241e587a-ed53-49c8-a6ee-ebdd6350085a)

### Your Private Instance should be able to "sudo yum install nc" to install netcat from an Internet repo

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/adffaa00-52e0-4201-8879-f89f203045e6)





