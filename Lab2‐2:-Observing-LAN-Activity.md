Summary:
* Using the ping command I discovered the MAC addresses of my workstation, the Default Gateway's MAC address, and the IP of an out-of-LAN site. 

Commands:
* ping (IP address OR site) Works on websites as well as IP addresses.

Problem:
* At first I had trouble with the pinging due to an invalid format. I then remembered that HTTPS is a protocol, so it wouldn't make sense to add it to the ping. Removing the HTTPS did allow me to ping, but it was the wrong site, so I tried something new. Only using the part of the URL after the www., the root domain name, I was able to ping the site correctly and finish the lab. 

What is a MAC address and what are its components?
* A MAC address consists of six 8-bit chunks. To make the address more readable, the base 16 counting system is used to shorten the address from xxxxxxxx:xxxxxxxx:xxxxxxxx:xxxxxxxx:xxxxxxxx:xxxxxxxx to xx:xx:xx:xx:xx:xx. The first half is called the OUI and the latter half is the unique ID. The OUI defines which vender created the network interface card. The unique ID is to differentiate your MAC address from others. 

How to get a MAC address.
* Every network interface card comes with a unique MAC address. To get a MAC address, you must have a network interface card. To change a MAC, you must change your network interface card. 

What is Wireshark and how to use it. 
* Wireshark is a "packet sniffing" software, which will capture all the packets going to and from the local host. To use it you must first install Wireshark, run it, choose the interface you want to sniff, and the software will do the rest. 

How to find a protocol in Wireshark.
* Wireshark has a column called "Protocol" which differentiates each protocol used for incoming and outgoing packets to the gateway. To look for specific protocols, use the search bar near the top that has the text "Apply a display filter ..." and type the protocol you want to focus on. 