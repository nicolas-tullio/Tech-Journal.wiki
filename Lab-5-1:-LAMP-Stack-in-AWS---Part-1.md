# Deliverables

## Screenshot of Apache Test Page (showing address bar with your EC2 DNS name)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/10e1b90f-0cb5-4ee6-b2f5-6252a4fe7520)

## Screenshot of PHPInfo page (showing EC2 Public DNS name in Browser)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/710b4539-a95a-4556-ae55-4acbe4f8a5be)


# Steps

## Launch a new "free-tier" instance using Amazon Linux 2 image

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/fb4c0562-81eb-434e-b8f8-d5dd43ef285d)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/5b8b8c9b-1f25-45f9-b3d7-886ed8687acc)

## Prepare the LAMP server

### Connect to your instance via SSH.
* Make sure security group allows SSH

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d98b3286-5f05-4a87-b0bf-bc1869c2c4d8)

### Run updates

`sudo yum update -y`

### Install the lamp-mariadb10.2-php7.2 and php7.2 Amazon Linux Extras repositories

`sudo amazon-linux-extras install -y lamp-mariadb10.2-php7.2 php7.2`

### Install the Apache web server, MariaDB, and PHP software packages

`sudo yum install -y httpd mariadb-server`

### Start and enable the Apache web server

`sudo systemctl start httpd`
`sudo systemctl enable httpd`

### Add a security rule to your Security Group to allow inbound HTTP (port 80)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ce39d706-e74c-44a7-9a04-294e8ccf67bc)

### Test your web server (Use public DNS address)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/10e1b90f-0cb5-4ee6-b2f5-6252a4fe7520)

### Set file permissions for EC2 users

`sudo usermod -a -G apache ec2-user`

* Log out and log back in to refresh the group

### Change the group ownership of /var/www and its contents to the apache group.

`sudo chown -R ec2-user:apache /var/www`

### To add group write permissions and to set the group ID on future subdirectories, change the directory permissions of /var/www and its subdirectories.

`sudo chmod 2775 /var/www && find /var/www -type d -exec sudo chmod 2775 {} \;`

### To add group write permissions, recursively change the file permissions of /var/www and its subdirectories:

`find /var/www -type f -exec sudo chmod 0664 {} \;`

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a31bce8a-42cc-4d0b-bbcb-333d1387bc18)


## Test your LAMP server

### Create a PHP file in the Apache document root

`echo "<?php phpinfo(); ?>" > /var/www/html/phpinfo.php`

### Navigate to the URL of the file

`http://ec2-3-83-145-101.compute-1.amazonaws.com/phpinfo.php`

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/710b4539-a95a-4556-ae55-4acbe4f8a5be)


### Delete the phpinfo.php file

`rm /var/www/html/phpinfo.php`