- Download the latest release of the [Raspberry Pi OS 64bit image](https://downloads.raspberrypi.org/raspios_arm64/images/raspios_arm64-2020-08-24/2020-08-20-raspios-buster-arm64.zip).  The 64bit version of Raspberry Pi OS is not available for download through the Raspberry Pi Imager.

- Extract the image from the zip file and burn to micro-sd card using [Raspberry Pi Imager](https://www.raspberrypi.org/downloads/).

- Boot to Raspberry Pi OS 64bit micro-sd card.

- Complete the initial setup wizard but skip Update Software.

- Click Later on Setup Complete window.

- Launch a terminal window via the quicklaunch button at the top left of the screen.

- Run:

`sudo raspi-config`

- Navigate to Boot Options/Boot Rom Version and hit enter on E1 Latest Use the latest version boot ROM software.

- Hit enter on YES.

- Hit enter on YES to confirm Boot ROM reset to defaults.

- Navigate to Boot Options/Boot Order and hit enter to select B1 USB Boot   Boot from USB Device if SD card boot fails.

- Hit enter to confirm USB device is default boot device.

- Select and hit enter on Finish.

- Hit enter on No when asked to reboot.

- Run:

`sudo shutdown now`

- You can now remove the micro-sd card and boot directly to a USB drive imaged with Raspberry Pi OS (32bit or 64bit) or HassOS.  Linux builds like Ubuntu, Ubuntu Mate, and Xubuntu that use uboot still do not support direct boot to USB.

