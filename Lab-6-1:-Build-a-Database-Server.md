# Deliverables

## Screenshot of address book with contacts including your name or other identifying info

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/20503f3a-f728-4fc4-a61b-16612b6b5b51)

# Steps

## Create a Security Group for the RDS DB Instance

### Select VPC > Security groups

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/de0b8e6b-c921-4ef3-8308-57035c0c3f49)

### Choose Create security group and then configure:

* Security group name: DB Security Group

* Description: Permit access from Web Security Group

* VPC: Lab VPC

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/c37f7f59-7d4c-407c-955f-9ae2649f8cb1)


### Choose Add rule and configure the following settings:

* Type: MySQL/Aurora (3306)

* Source: Place you cursor in the field to the right of Custom, type sg, and then select Web Security Group.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/08b447ee-ae36-4aee-bf6c-6f0013d2498f)


### Choose Create security group

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/cb8c4c8e-9c0f-4a28-8fd8-816e14c8b117)


## Create a DB Subnet Group

### Select RDS > Subnet groups

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ec9c5369-5176-46ba-8967-5b2f5269d78e)

### Choose Create DB Subnet Group then configure:

* Name: DB-Subnet-Group

* Description: DB Subnet Group

* VPC: Lab VPC

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a7de3f1f-b692-4c60-aa71-1e1a5634fdba)

### Add subnets

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d8c4ead7-fdd2-4d00-a99b-830fda943c15)

### Choose Create

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ba93f7aa-f6cf-4cdb-bfca-77634b829c7c)


## Create an Amazon RDS DB Instance

### Select RDS > Databases

### Choose Create database

### Select MySQL under Engine Options.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4745a78c-436f-4572-89e9-8b5ca6490221)

### Under Templates choose Dev/Test

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/47596bb5-9740-45b7-b140-e721ca4835eb)

### Under Availability and durability choose Multi-AZ DB instance

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/f4cc6510-366c-4aa0-b52e-a12866db6008)

### Under Settings, configure:

* DB instance identifier: `lab-db`

* Master username: `main`

* Master password: `lab-password`

* Confirm password: `lab-password`

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b426c946-944d-486b-bffb-c3052154ff1a)

### Under DB instance class, configure:

* Select  Burstable classes (includes t classes).

* Select db.t3.micro

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e9cbd01b-bd3d-476c-896b-a9084a90ee6f)

### Under Storage, configure:

* Storage type: General Purpose (SSD)

* Allocated storage: 20

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/0a68aa18-2e9a-44e9-b0cb-2a1ce287ee82)

### Under Connectivity, configure:

* Virtual Private Cloud (VPC): Lab VPC

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/63538a10-d77d-4958-ac65-4afb5f1b4783)

### Under Existing VPC security groups, from the dropdown list:

* Choose DB Security Group.

* Deselect default.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/69e12a98-6d8a-4767-800c-12b2282f351d)

### Under Monitoring expand Additional configuration.

* Uncheck Enable Enhanced monitoring.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/5d2e7cc3-27d0-4d63-b35e-68025ce89289)

### Under Additional configuration, configure:

* Initial database name: `lab`

* Uncheck Enable automatic backups.

* Uncheck Enable encryption

* This will turn off backups, which is not normally recommended, but will make the database deploy faster for this lab.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/23b43a87-0bd9-4d60-9037-f58feb3975cc)

### Choose Create database and wait for it to complete

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/0294480e-e2a4-40ee-b0ce-064cab1e044b)

### Wait until Status changes to Modifying or Available

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/1a10957a-56b5-4178-9a6f-43f8350b602f)

### Scroll down to the Connectivity & security section and copy the Endpoint field

`lab-db.cq7xrz1l0ydf.us-east-1.rds.amazonaws.com`


## Interact with Your Database

### To discover the WebServer IP address, choose on the AWS Details drop down menu above the lab instructions. Copy the IP address:

`54.237.240.37`

### Open a new web browser tab, paste the WebServer IP address and press Enter

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/30ce3465-c95b-4d59-871d-78328dbbbe50)

### Choose the RDS link at the top of the page

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/10d80528-b1c8-46b4-85e8-1185b419a4d8)

### Configure the following settings:

* Endpoint: `lab-db.cq7xrz1l0ydf.us-east-1.rds.amazonaws.com`

* Database: `lab`

* Username: `main`

* Password: `lab-password`

* Choose Submit

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/c6721eed-f5ad-4356-9bff-81f758ab91ad)

### Test the web application by adding, editing and removing contacts

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/99b8edf7-4190-4078-9e48-470cfb5ade78)
