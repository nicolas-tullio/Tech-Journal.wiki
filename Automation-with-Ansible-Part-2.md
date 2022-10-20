### Prepare MGMT01 for ansible
    > Make sure OpenSSH SSH Server is running om mgmt01
    > ssh from the controller to mgmt
    > update your inventory.txt file with mgmt01 should look like:
![image](https://user-images.githubusercontent.com/62860262/111656530-feab5f00-87e0-11eb-9f8e-ac2edd9565d9.png)

    > Then run a ping test by running:
    > ansible windows -i inventory.txt -m win_ping -u noah.stiles-adm@noah.local --ask-pass
    > Do the same to wks01 but you will get a fail message
    > To fix this either ssh into wks01 or create a file in /home/deployer/ansible/ansible.cfg
    > Make it look like:
![image](https://user-images.githubusercontent.com/62860262/111656993-6a8dc780-87e1-11eb-90f1-4554b7d13a7a.png)

## Chocolatey
    > Construct this playbook in roles/windows_software.yml
 
![image](https://user-images.githubusercontent.com/62860262/111657189-94df8500-87e1-11eb-9d15-79993b39f035.png)

    > Run the playbook:
    > ansible-playbook -i inventory.txt roles/windows_software.yml -u noah.stiles-adm@noah.local --ask-pass