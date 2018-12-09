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

### Headless VncServer Configuration
If you need to configure accessing the pi with osx's Screen, but only have headless access to the pi, you can use a vnc config file.

sudo raspi-config > Interface Options > VNC > Enable. Reboot.

Generate the password you wish to use in screen with vncpasswd -print

> vncpasswd -print

> Password:
> Verify:
> Password=40cca9718ffb8e91d55cf290c3db86d5

Copy the output of that command (eg. Password=40cca9718ffb8e91d55cf290c3db86d5 ) for the config file.

Create and edit the following file here: /etc/vnc/config.d/common.custom
Enter the following config:

> Encryption=PreferOn
> Authentication=VncAuth
> Password=40cca9718ffb8e91d55cf290c3db86d5
Restart the vnc service:

sudo systemctl restart vncserver-x11-serviced
Open Screen with the instructions above, and use the password you provided to vncpasswd.

If you need to monitor the logs for vncserver, you can use journalctl:

sudo journalctl -u vncserver-x11-serviced.service
Other parameters you can use with VncServer configs are described here: https://www.realvnc.com/en/connect/docs/server-parameter-ref.html

# Backup PI
http://www.daniel-net.de/index.php/it-technik/tutorials/154-remote-backup-your-raspberry-pi-with-ssh-via-terminal
https://www.megaleecher.net/Best_Raspberry_Pi_Hot_Backup_Shell_Script