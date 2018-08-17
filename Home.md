Welcome to the daegu wiki!

## raspberrypi zero Remote Network Driver
   http://khgkjg12.blogspot.com/2018/04/raspberry-pi-zero-w-usb.html

   * config.txt
      dtoverlay=dwc2
   * cmdline.txt
      modules-load=dwc2,g_ether
   * ssh
      create empty ssh
   * Bonjour for Network 
   * raspbian-stretch-lite version
   * etcher-setup for img to microSD
      * lite version for raspberry does not support vnc server.
      * re-write stretch version not lite

## WIFI Configuration
   https://core-electronics.com.au/tutorials/raspberry-pi-zerow-headless-wifi-setup.html

   * wpa_supplicant.conf

`  country=US` 
  `ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev` 
  `update_config=1` 
  `network={` 
 	`ssid="MyWiFiNetwork"` 
 	`psk="aVeryStrongPassword"` 
 	`key_mgmt=WPA-PSK` 
  `}` 

## minicom install
   `sudo apt-get install minicom`

## vnc
   * vnc install not tightvnc
   * sudo raspi-config
      * enable vnc
      * connect with vnc viewer in Windows PC

## SAMBA service
   * sudo apt-get install samba samba-common-bin
   * add SAMBA user
       * smbpasswd -a pi [pi new user]
   * default directory
       * /home/pi



