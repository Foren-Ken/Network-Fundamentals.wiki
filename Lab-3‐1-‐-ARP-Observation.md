Summary:
* Testing how the ARP requests work with systems on the LAN and outside the LAN.

Commands:
arp -d - This command will clear the ARP cache on the computer.
arp -a - This will read the ARP cache on the computer.

Problems:
I was unable to gain the ARP broadcast between my workstation and the default gateway. After some troubleshooting and speaking to my professor, I found out that the problem was that the broadcast would happen right after I cleared the cache. This made is so I would need to capture the traffic before I cleared the cache.

