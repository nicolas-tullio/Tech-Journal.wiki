# Deliverables

Video in Canvas

# Steps

## Rocky

### Upload Rocky Minimal ISO and create Base VM

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/27f3721f-609f-4fc0-8e83-58d54782deaa)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/853ad997-ef4e-4f1b-a762-0181d53d571e)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/2978cb8d-7014-4adf-b312-792be7b972d4)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/27561488-fee5-425d-8c73-dd0bf3509489)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/88f65c6c-d706-4155-b096-7f23f4eb71e0)

### Install Rocky

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/3400562e-3641-4e5f-91bd-6d1851b35787)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/f0d64d7e-219f-452b-a8bf-6f60ee04ab70)

### Sysprep

```
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh
sudo su
/bin/bash rhel-sealer.sh
```

### Take base snapshot

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/27554507-8cd7-47ec-a20a-d0e21f31366c)


## 480-fw

### Create a static route on 480-fw such that 480-WAN traffic destined to the BLUE network IP space (10.0.5.0/24) is routed to the fw-blue1's eth0 interface

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/cf414539-b13e-45db-ad75-151a3bbcb898)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/aa73c448-a6c4-48ce-af5c-c8a98f09c8f1)


## Run ansible playbook for fw-blue1 DHCP config

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/30c547f3-9f67-4bb3-8d0d-612f248b92f4)


## Using your version of 480-utils, create 3 rocky linked clones that land on the BLUE network, picking up a DHCP address.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/a14158f6-e54f-4cb2-9eb6-127389972b5d)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/211d2ae4-0de0-4089-88f3-b391ed555f1a)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/c323aaab-88cf-409c-b68d-0ed2063fff54)

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/68d2d717-3dea-4ff6-baff-63370d8721fc)
