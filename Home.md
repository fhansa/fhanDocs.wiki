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

    country=SE
    ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
    update_config=1

    network={
        ssid="your_real_wifi_ssid"
        scan_ssid=1
        psk="your_real_password"
        key_mgmt=WPA-PSK`
    }

3. Enable SSH

* Create empty file "ssh" on root

4. Login and 
* raspi-config
* change password
* change host name
* enable password less ssh: https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md
* enable remote editing using visual code: https://codepen.io/ginfuru/post/remote-editing-files-with-ssh

## Enable VNC for MAC
Need to change authentication mode to VNC passwd
(https://www.realvnc.com/en/connect/docs/man/vncpasswd.html)

`sudo vncpasswd -type AdminPassword -service`

# Backup PI
http://www.daniel-net.de/index.php/it-technik/tutorials/154-remote-backup-your-raspberry-pi-with-ssh-via-terminal
https://www.megaleecher.net/Best_Raspberry_Pi_Hot_Backup_Shell_Script