# Deliverables

### Submit screenshot of aws --version output

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/9d946ddb-c51f-431d-9e49-b359d0f7fa4f)

### Screenshot showing that the Instance was started (Instance ID and Launch Time included)

```
aws ec2 run-instances --image-id ami-080e1f13689e07408 --count 1 --instance-type t2.micro --key-name nicolas --security-groups default --region us-east-1
```

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/5f75e757-9150-48fc-aaa1-a93fc6c3e7e4)

### Submit screenshot of running the "date" and "uname -a" commands on your instance

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ee28b42f-8ba3-4cfc-bcc0-40ea8c832c65)

### Submit - from the AWS Console - EC2 - Instances - Screenshot showing the terminated instance (you may need to refresh if it still shows running)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ead6592d-7f6d-4ba2-84c5-72a752b88e52)


# Commands

### List AWS instance info 
```
aws ec2 describe-instances
```

### Terminate an instance by id
```
aws ec2 terminate-instances --instance-ids i-INSTANCE_ID_HERE
```