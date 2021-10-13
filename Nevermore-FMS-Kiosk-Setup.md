![Nevermore Setup](https://i.imgur.com/5WcTFkM.png)

The Nevermore FMS setup is intended for the case where robots connect to a specific SSID with a secret WPA key. Although it is titled "Nevermore FMS Kiosk Setup", it is also compatible with the FIRST FMS.

- WPA Key import method has the following options:
    * **.csv**: Use a .csv file with the columns "team" and "wpaKey". This is the file format used by the FIRST FMS
    * **.nvmre**: Use a .nvmre file, which follows the same format as a .csv file with the columns "team", "ssid", and "wpaKey". This is the file format used by the Nevermore FMS
    * **Network**: This will grab WPA Keys and team data from Nevermore FMS via the network. Currently not implemented.

- Wifi Band is the band (2.4GHz/5GHz) that the network is on
- Event duration causes a warning to show to teams if they try to reprogram their radio before the event is over
- Network interface is the interface in which the radio will be plugged in to.
- If Firewall is checked, the radio firewall will block all ports not explicitly allowed in the FRC Game Manual.
- If Bandwidth Limit is checked, the radio enforces a 4 Mbps bandwidth limit.
- If Program Double Check is enabled, the programmer will ping the expected IP address to confirm that the radio was successfully programmed. This requires setting static IP addresses on the host computer ([see offseason kiosk page](https://github.com/Edgar-Allan-Ohms-5276/radio-programmer/wiki/Offseason-FMS-Kiosk#set-static-ip-addresses))

After pressing Start Kiosk, the Programmer will go Full-Screen. It will attempt to block a user from opening other programs, although it is not perfect.
![Kiosk](https://i.imgur.com/IQCDGM3.png)

Using the key combination N+V+R will bring up the status screen
![Status Screen](https://i.imgur.com/7oa0pQ8.png)

Here you can see which teams have been programmed, as well as exit the kiosk.