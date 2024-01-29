# Deliverables

## Deliverable 1: Provide a screenshot similar to the one below that shows 1 outbound ping and the captured request and reply.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/f1d4acb3-b617-42a6-acaf-e6d8fb9a60d2)


## Deliverable 2: Submit a screenshot that shows either your 1 liner command or source code, followed by a cat of sweep.txt.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ee5f96fe-1579-4e89-91f8-291f283e69d4)


## Deliverable 3: Now, do the same thing with fping. 

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/5abeae1a-0ce6-48a3-861b-fb6b6e741b51)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/e3ba2ef3-3993-4ee4-9a01-5364b401dbed)


## Deliverable 4. Use nmap's -sn switch to scan 10.0.5.21. Capture traffic on eth0 using Wireshark. Provide a screenshot of your wireshark output. 

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/38d7ad73-e632-4114-8b79-28bccc6448ce)


## Deliverable 5. Closely examine What destination ports and protocols were used in the use case? What observations do you have when comparing this to the ping and fping tests?

### It looks like nmap used TCP ports 443 and 80 to see if the host is alive. Ping and fping on the other hand use ICMP requests and replies.


## Deliverable 6.  Write a bash script that conducts a nmap -sn scan of 10.0.5.2-50 similar to ping and fping. Take a screenshot that shows the execution and output.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/70195e80-9a5b-44cb-ab3d-61bfcc70e14f)


# Steps

## Ping

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/bddcafbe-5678-435f-a5b9-2879e8ce97e9)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/f1d4acb3-b617-42a6-acaf-e6d8fb9a60d2)

### Ping script

```
#!/bin/bash
for i in {2..50}
do
  if ping -c 1 -W 1 10.0.5.$i > /dev/null
  then
    echo "10.0.5.$i is up" >> sweep.txt
  fi
done
```

### Output

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b6e8eeac-721b-42f4-bd31-17b4bcc3c218)


## Fping

### Fping script

```
#!/bin/bash
for i in {2..50}
do
  if fping -c1 -t100 10.0.5.$i > /dev/null
  then
    echo "10.0.5.$i is up" >> sweep2.txt
  fi
done
```

### Output

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/86385a3a-2044-4083-b7ab-5360a3b01504)


## NMAP

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d09839cf-79b2-4588-b0b5-ce1eef410460)
![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/38d7ad73-e632-4114-8b79-28bccc6448ce)

### NMAP script

```
#!/bin/bash
for i in {2..50}
do
  if nmap -sn 10.0.5.$i | grep "Host is up" > /dev/null
  then
    echo "10.0.5.$i is up" >> sweep3.txt
  fi
done
```

### Output

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/f2e83368-0cae-4b16-b1bc-5d9a6888f2b3)


# Reflection

### This assignment gave me some trouble when it came to scripting. It isn't really my strong suit so once I wrote the first one I used it as a building block to assist me with the others. This caused some issues as the commands require different parameters but some tweaking got it working.