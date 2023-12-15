# Deliverables


# Steps
## Add 2 new networks on your host- DMZ and MGMT (both vSwitches and Port Groups)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/3984fb75-0b12-4446-8ec2-55c7f380afa0)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b6644fa8-0f56-4586-84c9-d9e5ce754cc7)

### Connect new adapters for those networks to your pfSense firewall
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/4266fdb9-3e27-4d0d-b977-060dddf2b91f)

### pfSense should now see the new adapters
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b93d921f-87dd-4bee-a5e1-cc27ecc67e57)

### Assign them as follows
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/5e788a98-5d80-4ec1-8dc2-b06779ddda0a)

### Select appropriate subnet/network addresses for those networks and assign IPs to the pfSense interfaces
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/34d7e0af-ee04-4469-bdff-e98211f45028)

### Final interface assignments
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/524e94ab-4497-44fc-9d61-e7093b2df935)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/2a56200a-db00-4d60-8ef0-28ef62efa30c)

## Clone Rocky Template to 2 new servers: web01-yourname and web02-yourname on Datastore2
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/6f8bd3eb-43e1-4587-8cb7-0628d543b706)

### Move both machines to the DMZ network
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b90a1546-961f-48b3-b9d4-59173334eef6)

### Configure network info via nmtui
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a972e0c5-93df-4982-9fde-4ddcdcd3d081)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/abf01e50-0233-41eb-9f34-1818329448c1)

## Clone Ubuntu Template for 2 new servers: Backup01-yourname and Monitor01-yourname on Datastore2
### Place the VMs on the MGMT network
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a667aa49-8803-4951-83f3-d4416746e583)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/3eed74bd-1f63-42a2-b84a-2e012c3360bc)

### I assigned IP information via the Ubuntu specification
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/7e3c8caf-cbd0-4522-b74e-f3d7ec86be45)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/87dcf56c-9095-4ed8-b8fa-d4ebdbe0d84a)

## Configure Firewall settings
### Navigate to pfsense firewall rules to Allow both DMZ and MGMT to access the Internet
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/14a57ca5-7f9f-4340-995e-48a2cf20e73e)

### Allow both DMZ and MGMT to access the Internet
### Start with MGMT; Choose the left-most add option and make the following changes (make sure to save the rule)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/f613cbde-2821-4aca-82ea-d8bc63733c23)

### Do the same for DMZ; Choose the left-most add option and and make the following changes (make sure to save the rule)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/9f168c4c-8725-4966-9254-6e906bffcb9e)

### Apply the changes
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/cb72ec98-eedc-438a-b98e-8f5e2143f9e6)

### Block DMZ from initiating connections to LAN and MGMT
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/7e6f895f-7dfc-4fcc-9405-bab17663c9ab)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/99fae05e-846e-4896-8ec1-1ba7c2e0d75a)

### Allow web (80,443) from anywhere to DMZ
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/58dfa8c8-5b27-4d62-a167-47235ea9d818)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/6ed003ff-3d5b-4b80-8916-4882c2abc5ad)

### Save and apply changes
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a4540b2b-94a8-44a2-af57-e471d89da05d)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ffa63593-aba1-48b8-bc2c-ebcee7e6fbc6)

## Install a web service on web01 & web02
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/fd2f27a4-8148-409f-a0ae-ae21c9000744)

### Create a simple web page on each with yourname, servername...
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/6e88655d-5cc2-44c4-9c22-6163a64ac6da)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/aacc9357-e3e7-4e29-9a97-41bba46ec469)

### Allow the service through the firewall on both web VMs and start nginx
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/941106f9-a3ad-40bb-ada0-82a5ba5552aa)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/34f75f74-8328-4fb0-9530-67292309babb)

### They should now both be accessible via MGMT01
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/26a417aa-0466-4899-9dfa-a5a23a33be0e)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/9f6990ac-62ac-431b-bb07-622550b463dc)

## Users/Roles
### In Active Directory - create 2 groups: webdev, sysadmin
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/6b1951cf-4009-45c6-b1cf-47a3fb13d795)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/845aeefe-bd4e-4076-b4b4-d949d40a1bd5)

### Add two users to each group
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/c9b74f44-06e5-4589-8794-e605c9210350)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/861baf54-8857-4141-93ca-d6fec888d3ac)

### Grant vCenter permission so the sysadmin group can only access web01, web02, backup01, and monitor01
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/6761659f-4b87-49a8-8f85-e33ebd269ec9)

### Grant vCenter permission so the webdev group can only access web01 and web02
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/fa38a40a-79c3-4547-bcd7-7e71a8c308a8)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d6554996-d116-4cc0-a728-fd2d4e65e725)

### VM perms:
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b9f18208-7e27-4e5d-8365-0c4e32b7e712)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/804d1cd2-fdd8-4eca-99d5-0bfbb9eaa285)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/7a73c893-feee-4133-82b2-1abb1d2236db)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/3d74121e-df31-4ae0-b9f5-fb291a51369f)