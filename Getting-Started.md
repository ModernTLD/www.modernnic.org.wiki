The following guides will help you get up and running with [[ModernNIC]]. Prior to beginning, you will need to choose at least two [[Tier 2]] servers from [modernnic.org/servers](https://www.modernnic.org/servers/). 

## Windows (7, 8, 10)

Step 1: Right click the WiFi or Ethernet icon in the taskbar, and choose "Open Network and Sharing Center" 
![Open Network and Sharing Center](http://i.imgur.com/NKkSFcg.png)
  * Alternatively, you can open "Network and Sharing Center" from the Control Panel

Step 2: Select the link next to "Connections" on your network:

![Click Your Connection, likely says "Wi-Fi" or "Ethernet"](http://i.imgur.com/xZ1C3ll.png)

Step 3: Select "Properties":

!["Properties," in the "Activity" section](http://i.imgur.com/4r5N0No.png)

Step 4: Select "Internet Protocol Version 4 (TCP/IPv4)", and then "Properties"

![Internet Protocol Version 4 > Properties](http://i.imgur.com/h0oqRlD.png)

Step 5: Select the radio option "Use the following DNS server addresses" at the bottom of the window, then enter the two server IP addresses you chose at the beginning of this guide (at [modernnic.org/servers](https://www.modernnic.org/servers/). (Note: do not use the IP addresses in the picture below, they are for example purposes only). Then, select "Validate settings upon exit" and apply your changes.

![](http://i.imgur.com/5iX5iSp.png)

Step 6: Select "Internet Protocol Version 6 (TCP/IPv6)", and then "Properties"

![Internet Protocol Version 6 > Properties](http://i.imgur.com/1pajTjv.png)

Step 7: Select the radio option "Use the following DNS server addresses" at the bottom of the window, then enter the two server **IPv6** addresses you chose at the beginning of this guide (at [modernnic.org/servers](https://www.modernnic.org/servers/). (Note: do not use the IP addresses in the picture below, they are for example purposes only). Then, select "Validate settings upon exit" and apply your changes.

![](http://i.imgur.com/ZZzNhPY.png)

Close all the windows, and you'll be successfully connected to the [[ModernNIC]] network! If you want to test your configuration you can try browsing to our testing website at [http://test.o/](http://test.o/). If your connection isn't working, see [Troubleshooting](#Troubleshooting).

## macOS

1. Click on the Apple menu and choose "System Preferences"
2. Double-Click on the "Network" icon.
3. Go to the "TCP/IP" tab. If your computer is configured to use a dynamic IP address, (notice "Using DHCP" in the drop-down box next to "Configure"). This is where you can change your DNS settings, by entering the appropriate DNS servers (IP addresses you chose from the beginning of this page) in the "DNS Servers" box.
4. Enter two or more OpenNIC DNS server IP address, preferably the nearest to your location, which you can find here.
5. Apply your settings by clicking the "Apply Now" button.

Close all the windows, and you'll be successfully connected to the [[ModernNIC]] network! If you want to test your configuration you can try browsing to our testing website at [http://test.o/](http://test.o/). If your connection isn't working, see [Troubleshooting](#Troubleshooting).

## Ubuntu (Terminal)

1. In a Terminal, enter: sudo nano /etc/resolvconf/resolv.conf.d/tail
2. Delete the entire contents of the file, if anything exists.
4. Enter the following as a new line, replacing the IP address with whichever IP you chose from the servers page (linked at the beginning of this page): `nameserver 45.55.97.204`
5. Repeat Step 4 for as many nameserver IP addresses you’ve chosen to use, replacing the IP each time with another one. We recommend using at least 2 to 4 to ensure adequate uptime. Your file should now look something like this:
```
nameserver 45.55.97.204
nameserver 40.77.111.213
```
6. Press Ctrl + O on your keyboard, then Ctrl + X to exit Nano.
7. Restart your machine, and that's it! You should now be able to resolve domains on the ModernNIC network.
