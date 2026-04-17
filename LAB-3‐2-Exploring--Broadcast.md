# Owen Roma 
## Week 3 

In this lab, I used Wireshark to capture and analyze ICMP traffic and observe how MAC addresses can change as packets travel across different networks.


** Commands I found helpful **

* ping (ip address)
* ipconfig /all
* ip config
* sudo arp-scan --localnet

**Problems and Troubleshooting**
* Client Isolation on College Network: The Champlain network prevents devices from communicating directly, making it difficult for me to use my personal laptop to ping another device. I worked around this using Google's public DNS server to demonstrate the concept instead.
* Default Gateway Blocking Pings: Similar to previous labs, I used Google's public DNS server instead to capture the ICMP traffic.

Deliverable 1: The source MAC address in the ICMP reply was 4c:6d:58:1a:df:3c, and the destination MAC was 08:00:27:20:b0:6a. The source MAC is not Google's; it belongs to the local router.

Deliverable 2: In the ICMP reply packet, the source MAC was 4c:6d:58:1a:df:3c (which is the router) and the destination MAC was 08:00:27:20:b0:6a(which is my VM). The reply is coming from the router rather than directly from the destination device. 

Deliverable 3: My other laptop's MAC address was 4C:EB:BD:23:10:11, but the source in the MAC capture was 4c:6d:58:1a:Df:3c. They do not match.

Deliverable 4: Source MAC 08:00:27:20:B0:6A (Kali VM)
Destination MAC: 4c:6d:58:1a:df:3c (router)
Unable to capture the other side due to client isolation.

Deliverable 5: The MAC addresses are different on each side because each device sees the packet from its own perspective. 
