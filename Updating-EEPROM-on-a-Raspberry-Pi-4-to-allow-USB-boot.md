- Boot Raspberry Pi 4 with Raspbian via sd card

- Run these commands:

`sudo apt update`
`sudo apt full-upgrade`
`vcgencmd bootloader_version`

- Check the date of the current bootloader

- Run:

`sudo nano /etc/default/rpi-eeprom-update`

- In Nano change FIRMWARE_RELEASE_STATUS  to "stable"

- In Nano you have to use arrow keys to navigate, once you've made the change use ctrl x to exit and hit Y to save changes

- Run:

`ls /lib/firmware/raspberrypi/bootloader/stable/`

- You should see a list of available pieeprom updates

- Highlight and copy the name of the latest pieeprom update

- Run:

`sudo rpi-eeprom-update -d -f /lib/firmware/raspberrypi/bootloader/stable/paste the name of the pieeprom you copied here`

- You should be prompted to reboot

- Run:

`sudo reboot`

Run:

`vcgencmd bootloader_version`

- Verify you are now on the latest version of the Raspberry Pi 4 bootloader

- You should now be ready to boot via usb




