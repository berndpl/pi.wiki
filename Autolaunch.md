### On boot

`sudo crontab -e`

Add…

`@reboot /usr/bin/python /home/pi/pi/display/display $(/home/pi/pi/timestamp)`

### Every minute

`* * * * * /usr/bin/python /home/pi/pi/display/display $(/home/pi/pi/timestamp)`