# Deliverables

### Submit Screenshot: Use the describe-instances command to just output the instance-ids  of running instances  (Hint: "instance-id" (query) and "instance-state-name" (filter)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/0bcc6acc-3a4e-4133-b31d-9689caaf130f)

### Submit Screenshot: Use the describe-instances command to just output the instance-ids and public IP address of running instances (add query for PublicIpAddress - may need to study reference or google for syntax)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/69f56228-57c1-4d9f-a9e5-2ce5321c91cd)

### Submit Screenshot:  Use the describe-instances command to just output the instance-ids and public IP address of only Windows,  running instances (Hint "platform")

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/cc43276d-fe6c-4759-af3e-6c91ba33af64)

### Submit Screenshot: Connection to instance via RDP

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e7823c3d-8cc4-4133-be5d-dcc5ad3b0d9d)

### Submit Screenshot showing that the Instances are terminated

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/2c38b650-4039-4df6-9e1e-574fc2535e7f)

# Steps

## Launch Instances from CLI

AMI IDs:
* Ubuntu: ami-080e1f13689e07408
* Win: ami-03cd80cfebcbb4481

### Ubuntu Instance
```
aws ec2 run-instances --image-id ami-080e1f13689e07408 --count 1 --instance-type t2.micro --key-name nicolas --security-groups default --region us-east-1
```

### Windows Instance
```
aws ec2 run-instances --image-id ami-03cd80cfebcbb4481 --count 1 --instance-type t2.micro --key-name nicolas --security-groups default --region us-east-1
```

### Describe Instances
```
aws ec2 describe-instances
```
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/02eabdb3-9772-42e1-9c72-2eaf66e9c6b8)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/7b79ba34-6fd2-4458-95f9-b742b7515c95)


## Query specific information on Instances from CLI

### Use the describe-instances command to just output the instance-ids  of running instances  (Hint: "instance-id" (query) and "instance-state-name" (filter)

```
aws ec2 describe-instances --query "Reservations[*].Instances[*].[InstanceId]" --filters Name=instance-state-name,Values=running --output json
```

### Use the describe-instances command to just output the instance-ids and public IP address of running instances (add query for PublicIpAddress - may need to study reference or google for syntax)

```
aws ec2 describe-instances --query "Reservations[*].Instances[*].[InstanceId, PublicIpAddress]" --filters Name=instance-state-name,Values=running --output json
```

### Use the describe-instances command to just output the instance-ids and public IP address of only Windows,  running instances (Hint "platform")

```
aws ec2 describe-instances --query "Reservations[*].Instances[*].[InstanceId, PublicIpAddress]" --filters Name=instance-state-name,Values=running Name=platform,Values=windows --output json
```

## Use RDP to Connect to your Windows Instance

### Allow RDP through security group via my IP

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/5b7c22f5-65a1-4232-9923-e67e3f3145b9)

### Use AWS to download the RDP file and get the Windows password

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/0ec51358-8c07-41d5-92ef-f44846cf60f6)

Username: `Administrator`
Password: `epvMcSrS*8YO9&.ht1T.m3O&F!Qo4hYg`

### Connect via RDP using the gathered creds

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/69c75074-6121-4446-9b39-64409de2e60a)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/70d15252-fa2e-439f-bb43-c3d20c6984f8)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/059644b5-61ab-4759-966b-58b98dc67b4c)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e7823c3d-8cc4-4133-be5d-dcc5ad3b0d9d)


## Terminate Instances
```
aws ec2 terminate-instances --instance-ids i-034e71d012b038e81 i-00bbe601e37e92091
```

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ce6a337b-fad0-4855-b9f4-4120e6b71d2a)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/2f12c9cd-d20b-4085-84e4-c81ba64966a2)
