Summary:
* Connecting VLANs with the use of a router and solving the encapsulation issue. 

Commands:
* To remove this encapsulation problem, the following steps can be taken:
1. Enable the router
2. config terminal
3. interface (Port)
4. no encapsulation dot1Q 10 native 
5. encapsulation dot1Q 10 native
6. ip address (chosen IP) (subnet mask)
* This series of commands can be redone to change a port from native to subbed. 

Problems:
* This lab did not provide issues. 