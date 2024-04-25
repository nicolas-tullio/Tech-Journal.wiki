# Deliverables



# Steps

## Created VPC for Lab

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/71f61112-5d9b-4cba-a836-64b2ae8dc187)


## Create Web Server AMI

### Launch an Amazon Linux Instance (T2-micro)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/1f366f07-eeb6-4d36-a62e-ddb45bcb1f69)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/9eedbfcb-1a9a-413c-842a-1b95592eda7f)

### Connect via SSH
### Install httpd

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/017eaad5-a0ec-4ece-a96b-bbb5ea70d3a8)

### Create an index.html file in /var/www/html. (can just be a text file with your name and SYS-360)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/c1fffc61-36d6-4e99-8b5c-8f135a218ba1)

### Start httpd and verify you can view page (may need to update Security Group to allow HTTP)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/33940ce6-f309-4210-9118-67a26b469c6b)

### Create a Amazon Machine Image from the Instance and call it something you will remember

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/42f6a0fa-13af-4dbb-832d-7f344a655c20)

### NOTE MAKE SURE AMI CREATION FINISHES

### Terminate Instance

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/434267c3-5687-4e41-a162-b4b4ad51b4ff)

## Create Launch Template

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d192fa8c-ae78-4ae7-9e29-a2fad9ccd5ef)

### Use your AMI

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/de2acac3-d040-49b1-8f04-fe1c34924e90)

### T2-micro for Instance Type

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/47fc471c-b489-46b3-b320-571f06074a06)

### Networking: You need to make sure that your VPC, subnets, and security group are all set correctly.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ceb90e81-9b94-40d3-b031-bfc5f5ad537f)


## Create an Auto-Scaling Group

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d273ece9-46f3-4c44-a59f-9f40357eaa58)

### Again: Networking: You need to make sure that your VPC, subnets, and security group are all set correctly.

* NOTE: Must select 2 subnets in same VPC, but different Zones

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/87b5ee78-96e9-4964-90e4-d4bfaef85ca8)

### Create a New Load Balancer that uses HTTP checks and is accessible from Internet

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ab8474bc-7998-438a-aa92-ccc5a4ef5633)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/90deeeb5-c31e-4ac8-a4dc-fc5e04c15a3f)

* Public subnets

### Create a new Target Group for the Instances that will be launched

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/46dc7f39-e301-4c88-ac92-aa4ec3d8f077)

### Group size

* Desired # of instances of 3, minimum # of instance of 2, and maximum # of instances of 5

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/1d6e9a07-6b45-4d2e-8ec1-07b9fa23880e)

### Scaling policy - use tracking and set something and change to a low value - it might allow you to see some auto-scaling

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/9ad5fef0-3a3c-411e-b4d1-a394ff6a169b)

### Add tag for "Name" (cap important) and a value that will help id your instances

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/fa4f12e2-9014-4a54-99dd-e6647e79943c)

### When group is created - it should fire everything up! (Load Balancer, Instances...)


## Testing

### As your systems come up - check the health checks through the Target Groups

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e366546e-58bd-4553-8a0b-24fccc0acd57)


STUCK AT UNHEALTHY
