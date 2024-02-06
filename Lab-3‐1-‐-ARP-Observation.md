Summary:
* Testing how the ARP requests work with systems on the LAN and outside the LAN.

Commands:
* arp -d - This command will clear the ARP cache on the computer.
* arp -a - This will read the ARP cache on the computer.

Problems:
* I was unable to gain the ARP broadcast between my workstation and the default gateway. After some troubleshooting and speaking to my professor, I found out that the problem was that the broadcast would happen right after I cleared the cache. This made is so I would need to capture the traffic before I cleared the cache.

Make sure to document among other things, how to dump your arp cache in linux (see videos from module 2) in linux.  Make sure to reflect on this exercise as well.:
* The second module did not contain the video mentioned, but after a quick search, the process is the same. Since the ARP cache contains information about connections between the machine and other machines on the network, I wonder how this can be used in a forensic investigations. Where is the ARP cache stored on the computer?

Optional, If you have administrator access to a Windows 10 system, can you figure out how to install wireshark, dump your arp cache, and capture the associated arp traffic to and from your default gateway?  You will likely need to do this in follow on networking classes or in the likely event that you get a Windows VM in near future.
* Going to the Wireshark website allows a person to download Wireshark. arp -d allows a person to dump their ARP cache, and using the installed Wireshark allows a person to capture the traffic. 