## Setup 

Launch CLI

`influx`

`SHOW DATABASES`

`CREATE DATABASE gas`

`USE gas`

`INSERT gasmeter value=42.0`

## Insert

`curl -i -XPOST "http://alpha.local:8086/write?db=beta_battery" --data-binary "battery value=$VALUE"`

## Export 

CSV

`influx -database "gas" -execute "SELECT * FROM gasmeter" -format csv > gastest.csv`

https://docs.influxdata.com/influxdb/v1.8/introduction/get-started/




---

#!/bin/bash

VAR1="echo 'get battery' | sudo nc -q 0 127.0.0.1 8423 | awk -F'battery:' '{print $2}'"
VAR2="$2"

MOREF=`sudo run command against "$VAR1" | grep name | cut -c7-`

echo "$MOREF"