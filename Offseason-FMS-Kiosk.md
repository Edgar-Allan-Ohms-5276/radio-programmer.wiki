![Offseason Setup](https://i.imgur.com/xTIEsdD.png)

The off-season setup is intended for the case where all robots connect to single access point with a single SSID and WPA key.

- SSID is the network name.
- WPA Key is the wifi password.
- Wifi Band is the band (2.4GHz/5GHz) that the network is on
- Event duration causes a warning to show to teams if they try to reprogram their radio before the event is over
- Network interface is the interface in which the radio will be plugged in to.
- If Firewall is checked, the radio firewall will block all ports not explicitly allowed in the FRC Game Manual.
- If Bandwidth Limit is checked, the radio enforces a 4 Mbps bandwidth limit.
- If Program Double Check is enabled, the programmer will ping the expected IP address to confirm that the radio was successfully programmed. This requires setting static IP addresses on the host computer (see below)

After pressing Start Kiosk, the Programmer will go Full-Screen. It will attempt to block a user from opening other programs, although it is not perfect.
![Kiosk](https://i.imgur.com/GZiHBKJ.png)
The kiosk can be closed with the key combination N+V+R

# Set Static IP Addresses

EAO Radio Programmer will attempt to set static IP Addresses automatically. However, if you need to do this step manually, here are some instructions:

### Windows

1. Go to Control Panel

![Control Panel](https://i.imgur.com/LcqXPSB.png)

2. Click on Network and Internet

![Network and Internet](https://i.imgur.com/eG5wpba.png)

3. Click on Network and Sharing Center

![Network and Sharing Center](https://i.imgur.com/sU7h6M9.png)

4. On the left, click Change adapter Settings

![Change adapter Settings](https://i.imgur.com/domnkKr.png)

5. Right click on the desired adapter, and select Properties

![Ethernet Properties](https://i.imgur.com/ItArqrz.png)

6. Select Internet Protocol Version 4 in the list, and press properties

![Adapter Properties](https://i.imgur.com/6rCa79O.png)

7. Select Use the Following IP Address, then click Advanced at the bottom

![Adapter Properties](https://i.imgur.com/AGTR9dt.png)

8. Click Add under IP Addresses

![Add Address 1](https://i.imgur.com/78RsrIx.png)

9. Enter the address 192.168.1.2 and Subnet Mask 255.255.255.0, and press Add

10. Click Add under IP Addresses again

![Add address 2](https://i.imgur.com/73J34co.png)

11. Enter the address 10.0.0.50 and Subnet Mask 255.0.0.0, and press Add

12. Press OK on all dialogs.

## Linux

Specific instructions vary by distro. Google should help :)

Set two static IP address of 192.168.1.2 with subnet mask 255.255.255.0, and 10.0.0.50 with subnet mask 255.0.0.0