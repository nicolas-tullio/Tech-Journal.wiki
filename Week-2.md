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