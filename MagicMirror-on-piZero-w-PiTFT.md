# Setup

## Installation on Stretch Lite
* https://github.com/MichMich/MagicMirror/wiki/Jessie-Lite-Installation-Guide
## Pi Zero
* https://forum.magicmirror.builders/topic/1183/how-i-got-my-magic-mirror-working-on-a-raspberry-pi-0-zero/2
* http://emmanuelcontreras.com/how-to/how-to-create-a-magic-mirror-2-with-pi-zero-w/

https://forum.magicmirror.builders/topic/1183/how-i-got-my-magic-mirror-working-on-a-raspberry-pi-0-zero/157

### GPIO
* GPIO: `sudo apt-get install wiringpi`

http://gpiozero.readthedocs.io/en/stable/index.html

gpio -g mode 18 pwm 
gpio pwmc 1000

gpio -g pwm 18 100

gpio -g pwm 18 1023

##Adafruit 3.5'' display
* Install
https://learn.adafruit.com/adafruit-pitft-3-dot-5-touch-screen-for-raspberry-pi?view=all

* Midori - xinit !!! DO NOT USE MIDORI - USE CHROMIUM BROWSER FOR BETTER SUPPORT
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

## CSS 
FullScreen overlay (used for touch navigation)

https://www.w3schools.com/howto/howto_js_fullscreen_overlay.asp

## Alternatives
https://github.com/pfarnach/magic-mirror
Tkinter - python
https://stackoverflow.com/questions/7966119/display-fullscreen-mode-on-tkinter

## EVDEV - touch handling on server side
http://python-evdev.readthedocs.io/en/latest/tutorial.html#accessing-evdev-constants

https://github.com/shbatm/MMM-KeyBindings/blob/master/evdev_daemon.py

## APDS 9960 - Raspberry Pi Gesture reqonizer
https://github.com/liske/python-apds9960 <== GOOD

Wiring:
https://justinwoodman.wordpress.com/2014/11/15/using-the-apds-9960-rgb-proximity-and-gesture-sensor-with-the-raspberry-pi-2/

## Enable i2C and install python support
    `sudo apt-get install python-dev python-rpi.gpio`
    `sudo apt-get install -y python-smbus`
    `sudo apt-get install -y i2c-tools`
https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c

## pm2
mmstart.sh

    #!/bin/bash
    cd ~/MagicMirror
    node serveronly &
    sleep 20
    FRAMEBUFFER=/dev/fb1 sudo xinit /home/pi/start_browser.sh

startbrowser.sh

    #!/bin/sh
    unclutter &
    xset -dpms # disable DPMS (Energy Star) features.
    xset s off # disable screen saver
    xset s noblank # don’t blank the video device
    matchbox-window-manager &
    chromium-browser --kiosk --no-sandbox http://localhost:3000

Stop MM
    pkill -15 Xorg
 
