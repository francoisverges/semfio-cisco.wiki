![](https://www.semfionetworks.com/uploads/2/9/8/3/29831147/configure_a_cisco_ios-xe_ap_for_apos_site_survey.png)

## Description
This script can be used to configure an Cisco AP for an APoS site survey.
This will only work if the AP is running IOS-XE.
This will only work if the AP is running the EWC image with factory configurations.

This script will rely on you to setup a console connection to the AP in order to work properly.

_Note: this script has only been tested on macOS using an AirConsole._

## Prerequisites
This script require you to have the following modules installed in your Python environment:
* pyserial

If the module is not installed, run the following command to install it: `pip install pyserial`

We cannot guarantee that this script will work if the AP has already been configured. If it is the case, before running this script, please reset the AP to its factory configuration using this command: `wireless ewc-ap factory-reset`

Before running the script, make sure that you perform the following:
1. Connect the AP to the network (and provide power via PoE)
2. Wait for the AP to go through its initial booting sequence (this initial boot sequence lasts about 5mins, you should see a solid green LED when it is completed).
3. Connect your console cable to the console port of the AP
4. Connect the other end of the console cable to your computer

![Cisco AP Console Connection](https://www.cleartosend.net/wp-content/uploads/2020/07/20200714_205232-scaled.jpg)

## Script Configurations
The config.json file is used to configure the following settings:
* Your console connection details:
     * YYT used by the serial connection (Ex: /dev/tty.AirConsole-68-raw-serial)
* Settings related to the Embedded Wireless Controller:
     * Name
     * IP address
     * Netmask
     * Username
     * Password
* Settings related to the SSIDs you want the AP to broadcast:
     * Name of the WLAN profile
     * Name of the SSID
     * PSK
* Settings related to the AP we are using:
     * MAC address (can be found at the back of the AP. Make sure to use the "XXXXXXXXXXXX" format)
     * FRA AP (Dual-5GHz compatible AP)
     * Name
     * IP address
     * Netmask
     * Gateway
* Configurations of the 5GHz radio settings:
     * Channel
     * Tx Power (using the Cisco Index value)
     * Channel Width
* Configurations of the 2.4GHz radio settings:
     * Channel
     * Tx Power (using the Cisco Index value)
* Configuration of the FRA radio setting:
     * Channel
     * Tx Power (using the Cisco Index value)
     * Channel Width

Here is an example:
``` json
{
  "tty": "/dev/tty.AirConsole-68-raw-serial",
  "ewc": {
    "name": "C9800-APoS-Survey",
    "ip": "192.168.20.100",
    "netmask": "255.255.255.0",
    "username": "admin",
    "password": "SemFioAPoS123!"
  },
  "wlans": [
    {
      "name": "Survey-5",
      "ssid": "Cisco Survey-5",
      "psk": "SemFio123"
    },
    {
      "name": "Survey-24",
      "ssid": "Cisco Survey-2.4",
      "psk": "SemFio123"
    }
  ],
  "ap": {
    "mac": "2CF89B216E1C",
    "fra_ap": "true",
    "name": "Survey-AP",
    "ip": "192.168.20.101",
    "netmask": "255.255.255.0",
    "gateway": "192.168.20.1",
    "band_5": {
      "channel": "44",
      "bandwidth": "20",
      "tx-power": "6"
    },
    "band_24": {
      "channel": "1",
      "tx-power": "5"
    },
    "band_fra": {
      "channel": "1",
      "bandwidth": "20",
      "tx-power": "5"
    }
  }
}
```

Make sure that you set the proper variables in this config.json file before running the script.
