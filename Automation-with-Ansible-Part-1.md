### Networking
* controller 10.0.5.90
* ansible1 10.0.5.91
* ansible2 10.0.5.92
* create deployer account on all machines and give it sudo
* Add in the DNS records

## Ansible
* On controller run: > sudo apt install ansible sshpass python3-paramiko
    > Sudo apt install ansible sshpass python3-paramiko
    > on each machine create a file in /etc/sudoers.d/sys265
    > In this file write: