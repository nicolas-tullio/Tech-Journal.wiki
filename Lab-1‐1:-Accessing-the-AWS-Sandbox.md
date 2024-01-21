# Deliverables:

## Deliverable 1: Screenshot of output from " aws sts get-caller-identity" from terminal

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e61379cd-7e9e-4060-8f88-41948122dd66)

## Deliverable 2: Screenshot of AWS Console from Sandbox

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/cd4743a6-79d6-4fa0-aa99-d19c7d6b540b)


## Deliverable 3: Screenshot of AWS console showing instance running

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/f7ef2bb7-b107-4b28-8c1c-6610ec193839)


## Deliverable 4: Screenshot of successful SSH access through PowerShell
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a647a088-7f03-44f0-a025-da833d0b0d66)

# Steps:

## Access the AWS Academy Cloud Foundations – Sandbox

### Start Lab (click button)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a1e81b65-04ce-49d3-a6b0-7a815bf3d181)

### Output of " aws sts get-caller-identity" from AWS terminal (command prompt within the lab)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e61379cd-7e9e-4060-8f88-41948122dd66)

### Click the AWS button to reach the console

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ae4056ed-e38a-4e77-8540-b26f62150fb4)

## Launch an EC2 Instance

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/faac9bcf-50b6-4c73-9cb4-07717b5ca0df)

### Settings
* Name it using your name
* Amazon Linux
* t2.micro free tier
* Default key pair (vockey)
* Create a new Security group that allows Inbound SSH from anywhere

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/553cb07d-5ded-4eff-a8e5-cf65117f2fac)

## SSH to Instance

### Access and download the key file as a .pem
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a0017c96-f4e9-48d5-bc82-6c3ce1bb34b7)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/c493c203-59e7-4a1e-b79b-3431090fa26e)

### Record the Instance's Public IPv4 DNS
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/8e3a1274-2e97-4398-9848-ac30cfe1966f)

### SSH via PowerShell using the .pem file and the instance IP (user is ec2-user)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a647a088-7f03-44f0-a025-da833d0b0d66)
