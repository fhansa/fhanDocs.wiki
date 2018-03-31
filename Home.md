Welcome to the mydocumentation wiki!

Misc documentation for PI and Arduino of things that are commonly used in projects. 

## Raspberry PI

# Headless setup of Stretch and Stretch Lite

1. Prepare SD-card
* Download image https://www.raspberrypi.org/downloads/raspbian/
* diskutil list => note disk number for the SD card
* diskutil unmount diskn
* sudo dd bs=1m if=donloaded file.img of=/dev/rdiskN conv=sync => N = disk number from above

2. Setup WiFi
* Create wpa_supplicant.conf file on root

` country=SE`

`ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev`

` update_config=1`

` network={`

`     ssid="your_real_wifi_ssid"`

`     scan_ssid=1`

`     psk="your_real_password"`

`     key_mgmt=WPA-PSK`

` }`

3. Enable SSH

* Create empty file "ssh" on root

4. Login and 
* change password
* change host name
* enable password less ssh: https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md
* enable remote editing using visual code: https://codepen.io/ginfuru/post/remote-editing-files-with-ssh

## Enable VNC for MAC
Need to change authentication mode to VNC passwd
(https://www.realvnc.com/en/connect/docs/man/vncpasswd.html)

`sudo vncpasswd -type AdminPassword -service`

## Magic Mirror on Stretch Lite


* https://github.com/MichMich/MagicMirror/wiki/Jessie-Lite-Installation-Guide
# Pi Zero
* https://forum.magicmirror.builders/topic/1183/how-i-got-my-magic-mirror-working-on-a-raspberry-pi-0-zero/2
* http://emmanuelcontreras.com/how-to/how-to-create-a-magic-mirror-2-with-pi-zero-w/


https://forum.magicmirror.builders/topic/1183/how-i-got-my-magic-mirror-working-on-a-raspberry-pi-0-zero/157

* GPIO: `sudo apt-get install wiringpi`

http://gpiozero.readthedocs.io/en/stable/index.html

gpio -g mode 18 pwm
gpio pwmc 1000

gpio -g pwm 18 100

gpio -g pwm 18 1023

#Adafruit 3.5'' display
* Install
https://learn.adafruit.com/adafruit-pitft-3-dot-5-touch-screen-for-raspberry-pi?view=all

* Midori - xinit 
https://www.raspberrypi.org/forums/viewtopic.php?t=29883


* Backlight: 
https://learn.adafruit.com/pages/5579/elements/2859120/download

To turn the backlight off run

`sudo sh -c 'echo "0" > /sys/class/backlight/soc\:backlight/brightness'`

To turn it back on, run

`sudo sh -c 'echo "1" > /sys/class/backlight/soc\:backlight/brightness'`



## Framebuffer Driver
https://github.com/notro/fbtft/wiki/Framebuffer-use
sudo apt-get install xserver-xorg-video-fbdev

Create file: /usr/share/X11/xorg.conf.d/99-fbdev.conf
Section "Device"  
  Identifier "myfb"
  Driver "fbdev"
  Option "fbdev" "/dev/fb1"
EndSection

FRAMEBUFFER=/dev/fb1 startx