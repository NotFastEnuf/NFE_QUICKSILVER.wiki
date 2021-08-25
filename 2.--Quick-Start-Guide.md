## Download and Install the QS_Configurator
QS_Configurator is a browser-based application that allows you to flash, and configure NFE_QUICKSILVER on your quad through the USB port. The configurator can be downloaded here:

[QS_Configurator releases page](https://github.com/NotFastEnuf/QS_Configurator/releases)

Download and unzip the version which matches your operating system.
* quic-config-windows-amd64.zip for Windows
* quic-config-darwin-amd64.zip for Mac
* quic-config-Linux-amd64.zip for Linux
![](https://cdn.discordapp.com/attachments/877236134063767644/877247736628539442/unknown.png)

## Flashing a Hex File
Open the "quic-config" app (on Windows you may get a warning asking you whether you want to trust an unsigned app, click yes). This will open a new browser tab with the configurator app. There will also be a small prompt window launched in the background, do not close this! Click on the **FLASH** button to go to the firmware flash page.
![](https://cdn.discordapp.com/attachments/877236134063767644/877249501419700274/unknown.png)

Connect a compatible flight controller via usb cable. To flash the QUICKSILVER firmware, the flight controller must be in DFU mode (bootloader mode); this can be done by holding the boot button while plugging in the flight controller, otherwise you can use the **RESET TO BOOTLOADER** button on the GUI.  
The **NO DFU DETECTED** warning message will disappear when the flight controller is recognized to be in DFU mode.  If it is not recognized automatically, the **SCAN** button can be pressed to search for a connected dfu device. If it is still not recognised, you may need to run the [ImpulseRC Driver Fixer tool](https://impulserc.com/pages/downloads)
![](https://cdn.discordapp.com/attachments/877236134063767644/877252543191863388/unknown.png)

Select the _Source_ from which you want to retrieve a hex file to flash.  NFE_QUICKSILVER will download the firmware from github, or select LOCAL if you have built your own hex file from the source code. 

Next select the version (_Release_) to flash - make sure the hex file version is compatible with the gui version you are using by checking the release notes [here](https://github.com/NotFastEnuf/NFE_QUICKSILVER/releases).  

Finally, select a _Target_ file which matches your hardware.  If you don't know which file to flash, make sure to ask [here](https://discord.gg/V7dsXM4Dd7), and get advice from someone experienced with the firmware.  The naming convention for hex files is target_name.motor_type.receiver_type.  Receiver types with names like frsky or redpine are onboard spi connected receivers, and serial refers to any serial receiver connected to a uart.
![](https://cdn.discordapp.com/attachments/877236134063767644/877255353593638942/unknown.png)

Select the **FLASH** button to initiate the flashing process.  Progress bars will appear as the flashing process is performed and a feedback will be displayed in the upper right hand corner when complete
![](https://cdn.discordapp.com/attachments/877236134063767644/877256937723531264/unknown.png)

After flashing, proceed to the next stage of the wiki - CONFIGURING QUICKSILVER.  If your flash was unsuccessful for any reason - do not stress.  The stm32 microprocessors will not be damaged or bricked through the flashing process but may appear unresponsive after a failed flash.  The quic-config app will generate a log file which will aid developers in solving the problem so please make a copy of this log and pass it along to a dev.  Then, restart the quic-config app (also close the command window in the background), and manually initiate dfu by plugging the flight controller in with the boot button pressed, and try again. 