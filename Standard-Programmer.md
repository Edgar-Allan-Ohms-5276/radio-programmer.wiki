The Standard Programmer allows teams to program their robots for WIFI connectivity.

![Standard Programmer](https://i.imgur.com/WMETwCM.png)

- Team number should be the team's FRC number. Must satisfy 0 <= x <= 9999
- WPA Key is the optional wifi password. If present, must be a string of at least 8 characters to a maximum of 63 characters.
- Robot Name is an optional name to append to the SSID (WIFI Network Name).
- Wifi Band is the band (2.4GHz/5GHz) that the radio will broadcast on
- If Firewall is checked, the radio firewall will be configured to attempt to mimic the port blocking behavior of the firewall present on the FRC field. For a list of open ports, please see the FRC Game Manual.
- If Bandwidth Limit is checked,, the radio enforces a 4 Mbps bandwidth limit like it does when programmed at events

![Programming](https://i.imgur.com/RQZDrKf.png)

While programming plug the radio via Ethernet **directly to the computer running EAO Radio Programmer**. Power it, either via PoE or the power jack.