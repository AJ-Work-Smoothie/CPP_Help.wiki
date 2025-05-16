This short guide will show you how to assign a USB device to a port - kinda. It doesn't seem like you can exactly lock down the ports, but what you can do is assign a name (alias if you will) to a particular device. Then instead of using `/dev/ttyUSB0` you could use `/dev/tty<MY_DEVICE_NAME>`.

1. Plug in just the device you're interested in
2. Bash `dmesg | tail -20` this will show the names and information of your devices. You are looking for 2 things:
    * `idVendor=1a86`
    * `idProduct=7523`
3. Create a new rule file: `sudo nano /etc/udev/rules.d/99-usb-serial.rules`. `99` is the rule priority number, use a larger rule so that the other more important rules happen first. 
4. 