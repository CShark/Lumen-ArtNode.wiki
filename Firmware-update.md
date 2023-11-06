1. You'll need the [STM32 Cube Programmer](https://www.st.com/en/development-tools/stm32cubeprog.html)
2. Connect your device to your PC and prepare the firmware file
3. In your device menu, select `Reboot DFU` and confirm. On success, the display will show the text `DFU Mode`
4. Start STM32 Cube Programmer

![image](https://github.com/CShark/usb_dmx/assets/3520922/d498958a-0a12-463f-868a-3cb66cdf3db9)

5. On the right, switch from ST-Link to USB. If your Port says `No DFU detected` your device is not in DFU mode.

![image](https://github.com/CShark/usb_dmx/assets/3520922/13ee618e-259a-4538-9ed8-18d5b485c87b)

6. Click `Connect` to connect to the controller inside the device

![image](https://github.com/CShark/usb_dmx/assets/3520922/ec2aded7-f315-449d-a3a1-d3ba4a78424a)

7. Switch to the `Erasing & Programming` tab

![image](https://github.com/CShark/usb_dmx/assets/3520922/db6ea3a4-a51e-44d6-a8f0-99d6de8c4cda)

8. Now select the firmware file, which should have the extension `.elf`. If you want to delete all settings as well, check `Full chip erase`

![image](https://github.com/CShark/usb_dmx/assets/3520922/a35209c3-cbcf-4372-b392-701017d2c440)

9. To download the firmware, click `Start Programming`
10. After verification is done, unplug and replug your device. It will start with the normal ArtNET-boot logo if everything went well.

If you messed up the firmware upgrade and nothing happens when you plug the device in, you'll have to manually enter DFU mode again. To do so, open the front plate with the USB-port, carefully get the main PCB out and locate the jumper that says `BOOT`. Now put that jumper from `■` to `DFU`. Unplug and replug the device. It will now permanently be in DFU-mode. After your update, put that jumper back on `■`, reassemble the device and power cycle.

