# Deliverables

## Instances in Targets tab

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/6f894844-a233-4610-8b9f-25911a97b5b4)

## Load Balanced app in browser

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/14ed1ff6-ff4f-4474-8f63-d715dd8d56c9)

## AlarmHigh

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/659b956c-0b2f-4125-89ea-735daa9d0e71)

## Auto-scaled Instances

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/33723dd2-8c0a-494f-8927-4c364f3426ee)


# Steps

## Create an AMI for Auto Scaling

### Navigate to EC2 > Instances > Web Server 1

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/6bf5a4da-af59-4ddb-a9a8-bd36a77d3521)

### In the Actions  menu, choose Image and templates > Create image

* Image name: `WebServerAMI`

* Image description: `Lab AMI for Web Server`

* Create Image

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/8df4d3d8-bee2-4468-a058-c22e1d75f90b)


## Create a Load Balancer

### In the left navigation pane, choose Target Groups

* Choose Create target group

* Choose a target type: Instances

* Target group name, enter: `LabGroup`

* Select Lab VPC from the VPC drop-down menu

* Choose Next

* Review the settings and choose Create target group

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/bbffe34c-4c69-46ad-9bf4-3747b38caa4e)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/cb7da0de-6b28-41b4-8a47-aed790605244)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/f4cabdc6-6e26-44e9-8007-6a7260cecded)

### Navigate to Load Balancers and choose Create load balancer

* Choose Application Load Balancer

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/7180da0a-4763-499c-bd42-8bc9f5868340)

### Configure with the following settings

* For Load balancer name, enter: `LabELB`

* For VPC, choose Lab VPC

* Choose the first displayed Availability Zone, then select Public Subnet 1 from the Subnet drop down menu that displays beneath it.

* Choose the second displayed Availability Zone, then select Public Subnet 2 from the Subnet drop down menu that displays beneath it.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d44c88e4-8524-4d5d-8117-77ba497044dd)

### In the Security groups section:

* Choose the Security groups drop down menu and select Web Security Group

* Deselect default security group

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d9612d4b-d73a-461d-a99b-3b9134b7909d)

### For the Listener HTTP:80 row, set the Default action to forward to LabGroup

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/69bd172c-cc0c-45de-911a-c74784e65a50)

### Choose Create load balancer

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/6de2316e-3f4d-4f1b-82ce-0318d3de8460)


## Create a Launch Template and an Auto Scaling Group

### In the left navigation pane, choose Launch Templates
### Choose Create launch template

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a9ddaa5c-c2c5-4fc5-915a-42d68ff59c67)

### Configure the launch template settings and create it:

* Launch template name: `LabConfig`
* Under Auto Scaling guidance, select  Provide guidance to help me set up a template that I can use with EC2 Auto Scaling

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/54ea16e3-2d4c-44a1-90dd-821f67a1c3a9)

* In the Application and OS Images (Amazon Machine Image) area, choose My AMIs.
* Amazon Machine Image (AMI): choose Web Server AMI

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/f9a9e22b-8240-4b49-9e66-86e371ac93ec)

* Instance type: choose t2.micro
* Key pair name: choose vockey

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e2327643-3670-4a98-a3d2-87b772723f15)

* Firewall (security groups): choose Select existing security group
* Security groups: choose Web Security Group

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/7d8d5867-a7d8-404d-890e-9746b24ad525)

* Scroll down to the Advanced details area and expand it.
* Scroll down to the Detailed CloudWatch monitoring setting. Select  Enable

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/6c0b4ef6-6306-4a6c-a3ca-b832c13ca7f9)

* Note: This will allow Auto Scaling to react quickly to changing utilization.

* Choose Create launch template

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/c1a8e842-e481-4915-a8c9-64f5bc0a3dd0)

### From the Actions menu, choose Create Auto Scaling group

### Configure the details in Step 1 (Choose launch template or configuration):

* Auto Scaling group name: `Lab Auto Scaling Group`

* Launch template: confirm that the LabConfig template you just created is selected.

* Choose Next

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ca45429e-5b89-4449-8724-810d6f96c671)

### Configure the details in Step 2 (Choose instance launch options):

* VPC: choose `Lab VPC`

* Availability Zones and subnets: Choose Private Subnet 1 and then choose Private Subnet 2.

* Choose Next

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e2c95193-0b12-4a6b-8ba0-cba3307e7423)

### Configure the details in Step 3 (Configure advanced options):

* Choose Attach to an existing load balancer

* Existing load balancer target groups: select `LabGroup`.

* In the Additional settings pane:

* Select Enable group metrics collection within CloudWatch

* This will capture metrics at 1-minute intervals, which allows Auto Scaling to react quickly to changing usage patterns.

* Choose Next

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/342e1a3d-ebf9-4854-b251-2f75c9dee7b1)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/c3722cdb-8aa7-4fb6-8690-7e04a5cde2c4)

### Configure the details in Step 4 (Configure group size and scaling policies - optional):

### Under Group size, configure: 

* Desired capacity: 2

* Minimum capacity: 2

* Maximum capacity: 6

* This will allow Auto Scaling to automatically add/remove instances, always keeping between 2 and 6 instances running.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e29a7b28-a939-4b55-bffb-38bc3072f023)

### Under Scaling policies, choose Target tracking scaling policy and configure:

* Scaling policy name: `LabScalingPolicy`

* Metric type: Average CPU Utilization

* Target value: 60

```
This tells Auto Scaling to maintain an average CPU utilization across all instances at 60%. Auto Scaling will automatically add or remove capacity as required to keep the metric at, or close to, the specified target value. It adjusts to fluctuations in the metric due to a fluctuating load pattern.
```

* Choose Next

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/13b1156e-4d9c-4f71-bcb4-9e66b9773970)

### Configure the details in Step 6 (Add tags - optional):

* Tags applied to the Auto Scaling group will be automatically propagated to the instances that are launched.

### Choose Add tag and Configure the following:

* Key: `Name`

* Value: `Lab Instance`

* Choose Next

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/7f62c461-44be-45dc-81ce-56b3e60aed4a)

### Configure the details in Step 6 (Review):

* Review the details of your Auto Scaling group

* Choose Create Auto Scaling group

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4e6baad8-8540-4106-aba4-1a285cae7096)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/3d833214-00d4-40bd-b6ce-dffc067b4ded)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/35671606-4974-46ac-995d-ee03aebfed01)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/7d657031-5cac-4306-90b2-9b30a61e4331)


## Verify that Load Balancing is Working

### Navigate to EC2 > Instances

* You should see two new instances named Lab Instance. These were launched by Auto Scaling.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/6f894844-a233-4610-8b9f-25911a97b5b4)

### Navigate to EC2 > Target groups > LabGroup
### Choose the Targets tab

* Two target instances named Lab Instance should be listed in the target group

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/74cc898e-ee59-47b3-b7d8-cf9a180c2b11)

### Navigate to EC2 > Load balancers > LabELB 

* In the Details pane, copy the DNS name of the load balancer, making sure to omit "(A Record)".

`LabELB-1682420663.us-east-1.elb.amazonaws.com`

### Open a new web browser tab, paste the DNS Name you just copied, and press Enter.

* The application should appear in your browser. This indicates that the Load Balancer received the request, sent it to one of the EC2 instances, then passed back the result.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/7c82851b-de8f-4387-9371-37c5f81413ad)


## Test Auto Scaling

### Navigate to CloudWatch > All Alarms

```
Two alarms will be displayed. These were created automatically by the Auto Scaling group. They will automatically keep the average CPU load close to 60% while also staying within the limitation of having two to six instances.
```

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/5a14189c-d686-4efa-823e-42b6dc16d3b5)

### Choose the OK alarm, which has AlarmHigh in its name

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/21e4c349-cf6c-46b1-b2b3-2c39b07e866a)

```
The OK indicates that the alarm has not been triggered. It is the alarm for CPU Utilization > 60, which will add instances when average CPU is high. The chart should show very low levels of CPU at the moment.
```

### Return to the browser tab with the web application
### Choose Load Test beside the AWS logo

```
This will cause the application to generate high loads. The browser page will automatically refresh so that all instances in the Auto Scaling group will generate load. Do not close this tab.
```

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/030447c7-847c-4de4-95d2-511f1cd7d236)

### Return to the CloudWatch console

* In less than 5 minutes, the `AlarmLow` alarm should change to OK and the `AlarmHigh` alarm status should change to In alarm.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/659b956c-0b2f-4125-89ea-735daa9d0e71)

### You can now view the additional instance(s) that were launched

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/33723dd2-8c0a-494f-8927-4c364f3426ee)

## Terminate Web Server 1

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/8e79394e-4c24-4506-a234-79ea137b0b61)

