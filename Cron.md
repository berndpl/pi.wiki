`sudo crontab -e`

`grep CRON /var/log/syslog`

`tail -f grep CRON /var/log/syslog`

### On boot

`@reboot /usr/bin/python /home/pi/pi/display/display $(/home/pi/pi/timestamp)`

### Every minute

`* * * * * /usr/bin/python /home/pi/pi/display/display $(/home/pi/pi/timestamp)`

`* * * * * /home/pi/pi/log-battery`