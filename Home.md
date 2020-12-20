Welcome to the MagicMirror wiki containing some projects done over lockdown(s)...  2020 ™️ 

# Table of Contents

* [MagicMirror](#Magicmirror-sparkles)
    - [Introduction](#introduction)
    - [Hardware](#hardware-hammer_and_wrench)
    - [Software](#software-floppy_disk)
    - [Scripts](#scripts)
    - [Crontab Schedules](#crontab-schedules)
    - [MagicMirror Modules Used](#MagicMirror-Modules-Used)
    - [Autostart on Boot](#Autostart-on-Boot)
    - [](#)
* [Google Home Doorbell](#google-home-doorbell-door-bell)
    - [Introduction](#introduction-1)
    - [Hardware](#hardware-hammer_and_wrench-1)
    - [Software](#software-floppy_disk-1)
    - [Wiring Diagram](#Wiring-Diagram)
    - [My Node-RED Flow](#My-Node-RED-Flow)
    - [Scripts](#scripts-1)
    - [](#)
* [Security Camera](#security-camera-video_camera)
    - [Introduction](#introduction-2)
    - [Hardware](#hardware-hammer_and_wrench-2)
    - [Software](#software-floppy_disk-2)
    - [](#)
* [Credits](#credits)




***




## MagicMirror :sparkles:

### Introduction
* This was built to act as a "master" control unit for my Smart Home. It controls the MagicMirror display, Doorbell & push notifications, and security camera footage. It is built upon the [MagicMirror Builders](https://magicmirror.builders/) repo. 

<img src="images/MagicMirror.png" width="480">

### Hardware :hammer_and_wrench:
* Raspberry Pi 4 Model B 2GB RAM
* Monitor Display
* [SD Card](https://www.amazon.co.uk/gp/product/B073JYC4XM/ref=ppx_yo_dt_b_asin_title_o03_s00?ie=UTF8&th=1)
* [USB Type C](https://www.amazon.co.uk/gp/product/B07D7PM1VN/ref=ppx_yo_dt_b_asin_title_o03_s01?ie=UTF8&psc=1) cable for power
* [Micro HMDI to HMDI](https://www.amazon.co.uk/gp/product/B014I8TZXW/ref=ppx_yo_dt_b_asin_title_o03_s01?ie=UTF8&psc=1)

### Software :floppy_disk:
* node
* git

#### Scripts:
Description                                      | Script                                       
:------------------------------------------------|:-------------------------------
Powers off the display monitor for night | 30 22 * * * /home/pi/MagicMirror/[powerOffScreen.sh](https://github.com/micklay93/MagicMirror/blob/main/src/MagicMirror/scripts/powerOffScreen.sh)
Powers on the display monitor for morning | 30 7 * * * /home/pi/MagicMirror/[powerOnScreen.sh](https://github.com/micklay93/MagicMirror/blob/main/src/MagicMirror/scripts/powerOnScreen.sh)
Truncates logs so the don't grow and cause storage space issues | 31 7 * * * /home/pi/MagicMirror/[truncateLogFiles.sh](https://github.com/micklay93/MagicMirror/blob/main/src/MagicMirror/scripts/truncateLogFiles.sh)
Downloads footage from Security Cameras and uploads to Cloud | 0 * * * * /home/pi/SecurityCameras/[downloadDailyFootage.sh](https://github.com/micklay93/MagicMirror/blob/main/src/MagicMirror/scripts/downloadDailyFootage.sh)
Deletes old Security Camera footage so it doesn't cause storage space issues | 0 23 * * 0 /home/pi/SecurityCameras/[deleteOldFootage.sh](https://github.com/micklay93/MagicMirror/blob/main/src/MagicMirror/scripts/deleteOldFootage.sh)

#### Crontab Schedules:

`crontab -e`                                         
```
30 22 * * * /home/pi/MagicMirror/powerOffScreen.sh
30 7 * * * /home/pi/MagicMirror/powerOnScreen.sh
31 7 * * * /home/pi/MagicMirror/truncateLogFiles.sh
0 * * * * /home/pi/SecurityCameras/downloadDailyFootage.sh
0 23 * * 0 /home/pi/SecurityCameras/deleteOldFootage.sh
```

#### MagicMirror Modules Used:
* [Default Modules](https://github.com/MichMich/MagicMirror/tree/master/modules/default)
* [MMM-Globe](https://github.com/LukeSkywalker92/MMM-Globe)
* [MMM-MyCommute](https://github.com/qistoph/MMM-MyCommute)
* [MMM-HTMLBox](https://github.com/ulrichwisser/MMM-HTMLSnippet)
* [MMM-Logging](https://github.com/shbatm/MMM-Logging)
* [MMM-SystemStats](https://github.com/BenRoe/MMM-SystemStats)
* [Other 3rd Party Modules](https://github.com/MichMich/MagicMirror/wiki/3rd-party-modules)

#### Autostart on Boot:
`sudo nano /etc/xdg/lxsession/LXDE-pi/autostart`
```
@lxpanel --profile LXDE-pi
@pcmanfm --desktop --profile LXDE-pi
@xscreensaver -no-splash
@/home/pi/GoogleHomeDoorbell/doorbell.sh &
point-rpi
@xrandr --output HDMI-1 --rotate right
@xset s noblank
@xset s off
@xset -dpms
@unclutter -display :0 -idle 3 -root -noevents
```


***




## Google Home Doorbell :door: :bell:

### Introduction
* To create my own "Smart doorbell" without the cost of a buying a Google Ring (+ subscription) 💰 💵  with features I didn't need. I created the below for my requirements. When a wireless doorbell is pressed/rung, it transmits an RF frequency that its counter-part transceiver unit is listening for and acts upon; DING DONG! As well as the doorbell RF transceiver, the MagicMirror has once of its own to do "Smarter" actions with. I chose this approach so that if the MagicMirror/Wi-Fi was down, the doorbell would still work due to having its own RF transceiver. 
* When the doorbell is pressed, its rings as normal; but it also uses Google text-to-speech so my Google Home notifies around my house "`DING DONG! there is someone at your Front Door`"; and a Push notification is sent to my phone so I know when someone is at the door when I am not in. 

```
                           |-----------------------|        |-----------|
                  |------->|Doorbell Transceiver   |------->| Ding Dong!|
|----------|      |        |-----------------------|        |-----------|
| Doorbell |------>
|----------|      |        |-----------------------|        |------------------|        |------------------|
                  |------->|MagicMirror Transceiver|------->|Notify Google Home|------->|Push Notifications|
                           |-----------------------|        |------------------|        |------------------|
```



### Hardware :hammer_and_wrench:
* [RF Reciever Kit](https://www.amazon.co.uk/gp/product/B00UL3FRGS/ref=ppx_yo_dt_b_asin_title_o02_s00?ie=UTF8&psc=1) or standalone RXB6 433MHz wireless receiver WITH aerial
* [Doorbell](https://www.amazon.co.uk/gp/product/B01LQBRJFA/ref=ppx_yo_dt_b_asin_title_o03_s00?ie=UTF8&psc=1) that transmits correct frequency
* [Wiring](https://www.amazon.co.uk/gp/product/B01ERP6WL4/ref=ppx_yo_dt_b_asin_title_o04_s00?ie=UTF8&psc=1) if needed
* [Google Nest Mini](https://store.google.com/gb/product/google_nest_mini?gclid=Cj0KCQiAifz-BRDjARIsAEElyGINygADZ9Im88vvAkN64FhxvolL_sFh0I0IIQBNZ1hrKc_R6Kj6QxwaAhNHEALw_wcB&gclsrc=aw.ds); _you can use any Nest audio device_
 
### Software :floppy_disk:
* [Pushover](https://pushover.net/) used for device notifications
* [Node-RED](https://nodered.org/docs/getting-started/raspberrypi#running-as-a-service) as a service for controlling Google Home devices

### Wiring Diagram:
<img src="images/RpiDoorbellWiring.png" width="480">

When fitting this for reals you may want to soldier wires where appropriate and not use a bread board.

### My Node-RED Flow:

<img src="images/nodeREDflow.png" width="680">

To control text-to-speech from node-RED to your Google Home device, use the [Cast Module](https://github.com/Hypnos3/node-red-contrib-cast) module.

<details>
  <summary>Click to Expand...</summary>

```yaml
[{
  "id": "e28d3a41.600118",
  "type": "tab",
  "label": "TriggerGoogleHome",
  "disabled": false,
  "info": ""
}, {
  "id": "f1e6c6f0.ee17e8",
  "type": "rpi-gpio in",
  "z": "e28d3a41.600118",
  "name": "",
  "pin": "18",
  "intype": "up",
  "debounce": "25",
  "read": false,
  "x": 210,
  "y": 420,
  "wires": [
    ["89e8e0a2.5d06d", "2829d9a.6081b26", "e3b55e44.ae488", "44a0f955.498728"]
  ]
}, {
  "id": "89e8e0a2.5d06d",
  "type": "debug",
  "z": "e28d3a41.600118",
  "name": "",
  "active": true,
  "tosidebar": true,
  "console": false,
  "tostatus": false,
  "complete": "payload",
  "targetType": "msg",
  "x": 530,
  "y": 560,
  "wires": []
}, {
  "id": "2829d9a.6081b26",
  "type": "trigger",
  "z": "e28d3a41.600118",
  "op1": "Ding Dong! There is someone at your Front door.",
  "op2": "0",
  "op1type": "str",
  "op2type": "str",
  "duration": "0",
  "extend": false,
  "units": "ms",
  "reset": "0",
  "bytopic": "all",
  "name": "",
  "x": 540,
  "y": 460,
  "wires": [
    ["89e8e0a2.5d06d"]
  ]
}, {
  "id": "2196cf6c.1f616",
  "type": "http request",
  "z": "e28d3a41.600118",
  "name": "PushOver API",
  "method": "POST",
  "ret": "txt",
  "paytoqs": false,
  "url": "https://api.pushover.net/1/messages.json",
  "tls": "",
  "persist": false,
  "proxy": "",
  "authType": "",
  "x": 820,
  "y": 100,
  "wires": [
    ["9d25b24.231d85"]
  ]
}, {
  "id": "9d25b24.231d85",
  "type": "debug",
  "z": "e28d3a41.600118",
  "name": "",
  "active": true,
  "tosidebar": true,
  "console": false,
  "tostatus": false,
  "complete": "false",
  "x": 810,
  "y": 200,
  "wires": []
}, {
  "id": "e3b55e44.ae488",
  "type": "trigger",
  "z": "e28d3a41.600118",
  "op1": "{\"token\":\"<YOUR_PUSHOVER_TOKEN>\",\"user\":\"<YOUR_PUSHOVER_USER>\",\"message\":\"Ding Dong!\"}",
  "op2": "0",
  "op1type": "json",
  "op2type": "str",
  "duration": "0",
  "extend": false,
  "units": "ms",
  "reset": "0",
  "bytopic": "all",
  "name": "Http Request - My iPhone",
  "x": 550,
  "y": 100,
  "wires": [
    ["2196cf6c.1f616", "9d25b24.231d85"]
  ]
}, {
  "id": "90e281f7.da0bb",
  "type": "cast-to-client",
  "z": "e28d3a41.600118",
  "name": "",
  "url": "",
  "contentType": "",
  "message": "",
  "language": "en",
  "ip": "",
  "port": "",
  "volume": "",
  "x": 730,
  "y": 320,
  "wires": [
    ["a7aefb5a.e7e8a8"]
  ]
}, {
  "id": "6b46dc17.164764",
  "type": "inject",
  "z": "e28d3a41.600118",
  "name": "",
  "topic": "",
  "payload": "",
  "payloadType": "date",
  "repeat": "",
  "crontab": "",
  "once": false,
  "onceDelay": 0.1,
  "x": 220,
  "y": 320,
  "wires": [
    ["44a0f955.498728"]
  ]
}, {
  "id": "44a0f955.498728",
  "type": "change",
  "z": "e28d3a41.600118",
  "name": "",
  "rules": [{
    "t": "set",
    "p": "ip",
    "pt": "msg",
    "to": "<YOUR_GOOGLE_HOME_IP>",
    "tot": "str"
  }, {
    "t": "set",
    "p": "message",
    "pt": "msg",
    "to": "Ding Dong! There is someone at your Front door",
    "tot": "str"
  }, {
    "t": "set",
    "p": "language",
    "pt": "msg",
    "to": "En-gb",
    "tot": "str"
  }],
  "action": "",
  "property": "",
  "from": "",
  "to": "",
  "reg": false,
  "x": 560,
  "y": 320,
  "wires": [
    ["90e281f7.da0bb"]
  ]
}, {
  "id": "a7aefb5a.e7e8a8",
  "type": "debug",
  "z": "e28d3a41.600118",
  "name": "",
  "active": true,
  "tosidebar": true,
  "console": false,
  "tostatus": false,
  "complete": "payload",
  "targetType": "msg",
  "x": 890,
  "y": 320,
  "wires": []
}, {
  "id": "7bf86d2e.c88e74",
  "type": "comment",
  "z": "e28d3a41.600118",
  "name": "Text to speech GoogleHome",
  "info": "",
  "x": 160,
  "y": 280,
  "wires": []
}, {
  "id": "44fa7f28.5e3ed",
  "type": "comment",
  "z": "e28d3a41.600118",
  "name": "RPi Pin Triggger",
  "info": "",
  "x": 190,
  "y": 380,
  "wires": []
}]
```
</details>

#### Scripts:

Description                                      | Script                                       
:------------------------------------------------|:-------------------------------
Script to output what your doorbell RF ID is | [getDoorbellRfCode.sh](https://github.com/micklay93/MagicMirror/blob/main/src/GoogleHomeDoorbell/scripts/getDoorbellRfCode.sh)
This always running due to `while true;` this is what listens for the doorbells RF transmission on button press | [doorbell.sh](https://github.com/micklay93/MagicMirror/blob/main/src/GoogleHomeDoorbell/scripts/doorbell.sh)
Triggers node-RED flow by changing the Pi's GPIO pin outputs | [triggerGoogleHome.py](https://github.com/micklay93/MagicMirror/blob/main/src/GoogleHomeDoorbell/scripts/triggerGoogleHome.py)


***




## Security Camera :video_camera:

### Introduction
* The main bulk of this component has its own [repo](https://github.com/micklay93/SecurityCamera/wiki)
* I wanted to have a Camera with 2-way Audio, Motion detection & Night vision. But not pay for the subscriptions that go with them to use their own cloud storage when I already pay and have my own.

### Hardware :hammer_and_wrench:
* [16GB Micro SD Card](https://www.amazon.co.uk/gp/product/B073K14CVB/ref=ppx_yo_dt_b_asin_title_o04_s00?ie=UTF8&psc=1)
* [YI Outdoor Camera 1080p](https://www.amazon.co.uk/gp/product/B0794TN8J5/ref=ppx_yo_dt_b_asin_title_o04_s00?ie=UTF8&psc=1)

### Software :floppy_disk:
* [Cracked OS Firmware](https://github.com/micklay93/SecurityCamera/tree/main/Firmware)
* [SecurityCamera repo](https://github.com/micklay93/SecurityCamera/wiki)


***

## Credits
* https://magicmirror.builders/
* https://github.com/ninjablocks/433Utils/tree/master/RPi_utils