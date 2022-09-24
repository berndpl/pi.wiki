## Setup

`sudo systemctl enable vncserver-x11-serviced`

`sudo vncpasswd -service`

`sudo vim /etc/vnc/config.d/common.custom —— Add "Authentication=VncAuth"`

`sudo systemctl restart vncserver-x11-serviced`

Open Screen on your mac with the instructions below, and use the password you provided to vncpasswd.

https://raspberrypi.stackexchange.com/questions/59605/access-to-raspberry-pi-vnc-session-from-mac-os-x