curl -i -XPOST "http://alpha.local:8086/write?db=beta_battery" --data-binary "battery value=echo "get battery" | sudo nc -q 0 127.0.0.1 8423 | awk -F'battery:' '{print $2}'"
--
curl -i -XPOST "http://alpha.local:8086/write?db=beta_battery" --data-binary 'battery value=100'
echo 'get battery' | sudo nc -q 0 127.0.0.1 8423 | awk -F'battery:' '{print $2}'


————

VALUE="echo 'get battery' | sudo nc -q 0 127.0.0.1 8423 | awk -F'battery:' '{print $2}'"

curl -i -XPOST "http://alpha.local:8086/write?db=beta_battery" --data-binary "battery value=$VALUE"

---

#!/bin/bash

VAR1="echo 'get battery' | sudo nc -q 0 127.0.0.1 8423 | awk -F'battery:' '{print $2}'"
VAR2="$2"

MOREF=`sudo run command against "$VAR1" | grep name | cut -c7-`

echo "$MOREF"