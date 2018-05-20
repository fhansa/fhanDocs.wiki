##
Python PyBluez
sudo apt-get install libbluetooth-dev
sudo apt-get install python-dev
sudo pip install PyBluez

## BLE
https://www.jaredwolff.com/blog/get-started-with-bluetooth-low-energy/

##Useful links
https://www.raspberrypi.org/forums/viewtopic.php?t=199308
https://github.com/rlangoy/bluepy_examples_nRF51822_mbed

http://blog.whatgeek.com.pt/2015/09/bluetooth-communication-between-raspberry-pi-and-arduino/
http://www.uugear.com/portfolio/bluetooth-communication-between-raspberry-pi-and-arduino/

Interrupt: https://gist.github.com/sandeepmistry/6a6dfe9021b19bfddd60
https://github.com/RedBearLab/nRF51822-Arduino

## BLE -> 
NodeJS : https://github.com/noble/noble


## ISSUES
Yes, my friend, ive updated to the lastest version of debian and the lastest version of bluez... Than i received another issue, that ive resolved with some help from another forum. The bluez is not able to deal with low energy modules directly, you must enable this function explicit with:

btmgmt le on
btmgmt bredr off

## I2c on NANO
https://github.com/RedBearLab/nRF51822-Arduino/issues/38#issuecomment-186752735


