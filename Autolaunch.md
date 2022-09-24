`sudo crontab -e`

### On boot

`@reboot /usr/bin/python /home/pi/pi/display/display $(/home/pi/pi/timestamp)`

### Every minute

`* * * * * /usr/bin/python /home/pi/pi/display/display $(/home/pi/pi/timestamp)`

`* * * * * /usr/bin/python /home/pi/pi/log-battery`