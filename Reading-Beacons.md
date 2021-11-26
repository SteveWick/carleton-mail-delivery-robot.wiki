## Software
Install pi-bluetooth:

`sudo apt install pi-bluetooth`

Install Bluez:

`sudo apt  install bluez`

Enable service:

`sudo systemctl enable bluetooth`

May need to edit this file and add "--experimental" flag after "bluetoothd" (for BLE devices):

`sudo nano /lib/systemd/system/bluetooth.service` 

`sudo systemctl daemon-reload`

Reboot:

`sudo reboot`

Running this command should come up with a device:

`hcitool dev`

## Scanning

To scan for Bluetooth devices:

`bluetoothctl`

`> scan on`

EE:16:86:9A:C2:A8

## Python

??? In progress

`sudo apt-get install libbluetooth-dev`

`sudo ln -s /usr/lib/aarch64-linux-gnu/libboost_python38.so /usr/lib/libboost_python34.so`



