# Deliverables

## Screenshot of your CloudWatch Graph for CPU Utilization of your Running Instance

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a02670ce-bd00-47b9-9f65-50f976dc55b9)

## Screenshot of CPU Utilization Graph taken from EC2 Console

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a88b67cd-7499-4a4b-9a8d-d3effb480911)


# Steps

* By default, Amazon EC2 sends metric data to CloudWatch in 5-minute periods
* To send metric data for your instance to CloudWatch in 1-minute periods, you can enable detailed monitoring on the instance

## Enable Detailed Monitoring

### Select your instance and choose Actions, Monitor and Troubleshoot, Manage detailed monitoring

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d69929c2-902d-42ac-80d1-aa2bf5b9c6d8)

* NOTE: Basic Monitoring (5 minute metrics)  for EC2 in CLoudWatch is free. Detailed Monitoring for EC2 in CloudWatch can cost money if you have multiple instances and operations.

## Use CloudWatch to determine the maximum CPU utilization of a specific EC2 instance

### To display the CPU utilization for a specific instance, navigate to CloudWatch > Metrics

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4c1074d3-0a52-4562-acc5-e24353132400)

### Choose the EC2 metric namespace

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/29c2dfc6-e422-4801-99e1-124edd5f3361)

### Choose the Per-Instance Metrics dimension
### In the search field, enter CPUUtilization and press Enter
### Choose the row for the specific instance, which displays a graph for the CPUUtilization metric for the instance

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/99662cac-fd25-4323-a679-7c9f0e0ead69)

### To change the statistic or the period for the metric, choose the Graphed metrics tab. Choose the column heading or an individual value, and then choose a different value.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a02670ce-bd00-47b9-9f65-50f976dc55b9)

## CloudWatch Graphs in EC2 Console

### Return to the EC2 Console
### Select your Instance
### Click on the Monitoring Tab
### The following graphs are available:

* Average CPU Utilization (Percent)

* Average Disk Reads (Bytes)

* Average Disk Writes (Bytes)

* Maximum Network In (Bytes)

* Maximum Network Out (Bytes)

* Summary Disk Read Operations (Count)

* Summary Disk Write Operations (Count)

* Summary Status (Any)

* Summary Status Instance (Count)

* Summary Status System (Count)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/bd458e3a-70dc-43a1-a895-9397540137a3)


## Generating Alarms in CloudWatch

### Update the SecurityGroup for your Instance to allow ICMPv4 Inbound from Any



