# Activity 2.1 - Host Discovery

### Ping sweeper script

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

### fPing sweeper script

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

### nmap sweeper script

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

## Reflection
This assignment gave me some trouble when it came to scripting. It isn't really my strong suit so once I wrote the first one I used it as a building block to assist me with the others. This caused some issue as the commands require different parameters but some tweaking got it working.