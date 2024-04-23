# Deliverables

## Screenshot of your CloudWatch Graph for CPU Utilization of your Running Instance

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a02670ce-bd00-47b9-9f65-50f976dc55b9)

## Screenshot of CPU Utilization Graph taken from EC2 Console

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a88b67cd-7499-4a4b-9a8d-d3effb480911)

## Screenshot of Alarm with details (click on the alarm link)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/8fc31724-8fcd-408b-80ca-72e949353c22)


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

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/7c87f7ee-eb4e-4062-a3f0-7c5cd1746faf)

### Set up a continual ping from your workstation to your EC2 instance

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d7007760-1e5b-4bdf-b7b4-b95ad9fbe8ba)

### Create an alarm using the Amazon EC2 console
### Select your instance and choose Actions, Monitor and Troubleshoot, Manage CloudWatch alarms

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/dc07d6e3-5874-4130-9dc0-6b275308f3ef)

### For Alarm notification, you can toggle off to configure Amazon Simple Notification Service (Amazon SNS) notifications for now

### For Alarm action, Review the options so you can see what actions could be available - but for this lab we will toggle off.

### For Alarm thresholds, use the `NetworkPacketsIn` metric

* Group Samples by Average

* Criteria is greater than or equal 10 packets (for some reason, in testing it was showing "Bytes" above the packet count filed - but when the alarm was created, it was correct.  It was likely a JavaScript issue

* For Consecutive period, enter 1. For Period, select 5 minutes.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/260544d5-b245-4998-8ba6-44d1b8c63453)

### Choose Create

### Let your ping run for a few minutes - now check:

* Instance NetworkPacketsIn metric graph in CloudWatch

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a3af75a2-6ac9-49a2-af99-f77641a09b2c)

* You should see an Alarm show up in CloudWatch

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/8f845c36-6d0c-471b-ac3d-e30e39991668)

* You should also see an Alarm for the instance show up in the EC2 Console 

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/6643ddb6-57b0-43d5-82ef-eba63e3ca208)


## Turn off Detailed Monitoring

### Once you have collected all your screenshots - go to EC2 Console - Instances - Select Instance - Actions - Manage and Troubleshoot - Manage Detailed Monitoring - uncheck Enable

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/fbbe7557-3d37-498b-9586-1bdbb5001467)

* That will prevent any CloudWatch Billing.