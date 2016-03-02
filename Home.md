# Installation

1. Apply [Raspbian](https://www.raspberrypi.org/downloads/raspbian) jessie to an SD card and use it to boot the Raspberry Pi

1. Run `$sudo apt-get update && sudo apt-get upgrade`

1. Remove default installation of nodejs `$sudo apt-get remove nodejs`

1. Install LTS version of node js:

 ```sh
$curl -sL https://deb.nodesource.com/setup_4.x | sudo bash -
$sudo apt-get install -y nodejs
```

1. Checkout this repository and enter its folder

 ```sh
$git checkout git@github.com:CheesecakeLabs/raspberry-pi-wifi-config.git
$cd raspberry-pi-wifi-config
```

1. Change hostapd binary:

 ```sh
$sudo cp assets/bin/hostapd.rtl871xdrv /usr/sbin/
$sudo mv /usr/sbin/hostapd /usr/sbin/hostapd.original
$sudo ln -sf /usr/sbin/hostapd.rtl871xdrv /usr/sbin/hostapd
$sudo chown root:root /usr/sbin/hostapd
$sudo chmod 755 /usr/sbin/hostapd
```

1. Install dependencies:

 ```sh
$npm update
$bower install
$sudo npm run-script provision
```

1. Set the correct driver, in _config.json_ change the line that says `"wifi_driver_type": "nl80211",` to `"wifi_driver_type": "rtl871xdrv",`
 * [Optional] Change AP SSID and password:
   *  In _config.json_ change the lines `"ssid": "rpi-config-ap"`, and `"passphrase": "zzzzzzzz",` to the desired settings.
1. Start the app `$sudo npm start`

## Usage:

* If a wireless network is not set the app will create a new network with the SSID and password set in _config.json_ to allow configuration. 

* Connect to this network and access the PI on the address set in _config.json_ (default is 192.168.44.1 on port 88) http://192.168.44.1:88.

* A list with visible networks should be displayed. Selecting a network will prompt its password, after the password is submitted the network should be closed and the raspberry pi should be connected to the selected network