# Deliverables

## Submit: Screenshot of successful SSH connection to instance

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/2fb5cece-8495-4f8e-a897-2b423967de59)

## Submit: Screenshot of successful connection to web service from your workstation browser

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/33c223e2-36d1-40ff-9a33-ac720e75dfe5)

## Submit: Screenshot of successful connection to your custom web page

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b5ee8fa1-c60a-467d-b90b-4240306301c1)

## Submit: Screenshot of successful ssh auth to server from your new user

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/fadf10a9-52b8-41d1-a4bc-6737161fefc9)

## Submit: Screenshot showing terminated instance

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ef662caa-a8a1-4573-a8d6-5ff2a5898b0f)


# Steps

## Step 1: Launch a Free-Tier EC2 AWS instance

### Follow Lab 1-1 to create and connect to an EC2 instance
[Lab 1-1](https://github.com/nicolas-tullio/Tech-Journal/wiki/Lab-1%E2%80%901%3A-Accessing-the-AWS-Sandbox)


## Step 2: Install a web service

### Edit security group

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/69ec1420-b00b-49f6-a2bb-25d394851840)

### Install and start apache

* `sudo yum update`
* `sudo yum install httpd`
* `sudo systemctl start httpd`

### Connect via browser

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/33c223e2-36d1-40ff-9a33-ac720e75dfe5)


## Step 3: Create a custom homepage for your web server

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/f50ddb3c-daa3-4468-a52b-0a03274a43fa)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b5ee8fa1-c60a-467d-b90b-4240306301c1)


## Step 4: Create a new user on your instance and allow password SSH for that user

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/6dece02d-0804-4195-8ceb-2981d3328b94)

### Restart sshd

`systemctl restart sshd`

### Connect via SSH with new user

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/fadf10a9-52b8-41d1-a4bc-6737161fefc9)


## Step 5: Terminate Instance

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ef662caa-a8a1-4573-a8d6-5ff2a5898b0f)
