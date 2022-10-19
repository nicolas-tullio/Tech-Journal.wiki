# Documentation

## Make directory
> mkdir docker
> cd docker

## Create docker-compose
> touch docker-compoase.yml
> nano docker-compose.yml

### Populate docker-compose file
* Take note of ports and credentials for later use
![](https://i.imgur.com/HOCAYeM.png)

## Run docker-compose and connect to webpage
> docker-compose up -d

### From a network PC navigate to the docker machine's address
> docker01-nicolas:8080
* Login with the credentials set in docker-compose.yml

### phpMyAdmin can now be logged into and includes the MySQL database
* Use 'docker-compose ps' to verify container status