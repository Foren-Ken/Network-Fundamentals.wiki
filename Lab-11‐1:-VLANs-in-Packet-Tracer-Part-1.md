Summary:
* By using three routers, make three VLANs which cross between all three routers by using the trunk ports and copper-crossover cables.

Commands:
* To create a VLAN number, the following steps should be followed:
1. enable > configure-terminal > vlan (number) > name (name of VLAN)

Problems:
* This lab served no problems.

How to add VLANs and set up a trunk:
* After setting up a trunk port (by changing the port's type from "Access" to "Trunk" in the Ethernet port menu), going to the "VLAN" dropdown menu will allow certain VLANs to communicate through the switch.  