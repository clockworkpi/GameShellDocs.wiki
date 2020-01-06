First thing you want to do after you get a GameShell is to connect it with your PC. You can do so via WiFi or USB. After that you can SSH into GameShell or use FTP client to transfer files.

## Via WiFi
Follow [skywalker101's tutorial](https://forum.clockworkpi.com/t/how-to-transfer-files-with-tinycloud-through-ssh/833)

## Via USB

Go to **Settings** and choose **Network gateway switch**

![](http://gameshell.unblog.fr/files/2019/02/bmnw3-29ogm-300x225.png)

Choose USB Ethernet

![](http://gameshell.unblog.fr/files/2019/02/hhca2-vzt7d-300x225.png)

Now if you connect your GS to PC via USB cable, it should be recognized as a COM Gadget or something like that. You have to install drivers to use it.

### On Windows
If you are on windows, please follow the [Petrakis's tutorial](https://forum.clockworkpi.com/t/usb-eth-how-to-transfer-files-if-you-have-unstable-wifi/958) and start on the step **Setting up Windows driver**.

### On Mac
1. Download HoRNDIS driver from: https://joshuawise.com/horndis
1. Once the GameShell connects with the USB cable, go to System Preferences -> Sharing and enable Internet Sharing to RNDIS.

## References
1. [How to transfer files with TinyCloud through SSH](https://forum.clockworkpi.com/t/how-to-transfer-files-with-tinycloud-through-ssh/833)
1. [[USB-ETH] How to transfer files if you have unstable wifi](https://forum.clockworkpi.com/t/usb-eth-how-to-transfer-files-if-you-have-unstable-wifi/958)