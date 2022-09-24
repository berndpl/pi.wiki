### Launch on boot

`sudo crontab -e`

Add…

`@reboot /usr/bin/python /home/pi/pi/display/display $(/home/pi/pi/timestamp)`

_Every minute_

`* * * * * /usr/bin/python /home/pi/pi/display/display $(/home/pi/pi/timestamp)`