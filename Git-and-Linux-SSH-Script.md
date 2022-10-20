## Git on docker01-nicolas
    > sudo apt-get git
> git clone https://github.com/nicolas-tullio/Tech-Journal
> Create a directory structure:
    > mkdir -p /Tech-Journal/SYS265/docker01
> Create a readme file and push it to your GitHub page
    > echo "docker01 configuration" >> README.md
        > git add .
        > sudo git commit -m "added a readme"
        > git push
> git checkout . (restores from last push)

## Git on mgmt01-nicolas
> Download git & open git bash
> Change directories to /Desktop
    > git clone https://github.com/nicolas-tullio/Tech-Journal
    > mkdir /Desktop/Tech-Journal/SYS265/mgmt01-nicolas
> Make README.md file with hostname
    > echo $HOSTNAME >> README.md
    > git add .
    > git status
    > git commit -m "hostname"
    > git push
> Git Pull on docker01-nicolas
    > sudo git pull

## Hardening SSH
> Repeat "Git on docker01-nicolas" on web01-nicolas
> git pull on other systems
> Back on web01 cd into the SYS265 directory then:
    > mkdir -p linux/{public-keys,centos7}
> Time to make a script!
    > cd into centos7 and create script named secure-ssh.sh

### RSA Keypair
> In the public-keys directory on web01:
    > ssh-keygen -t rsa -C "sys265"
    > Add, commit and push to github

### Hardening Script
> git pull on docker01-nicolas
> Create a script that creates a passwordless user such that the user with the associated private key on web01 can login without password
* See https://github.com/nicolas-tullio/Tech-Journal/blob/main/SYS265/linux/centos7/secure-ssh.sh 