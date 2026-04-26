## Owen Roma 
# Week 8 

In this lab I configured statics routes through three routers in Packet Tracer to allows the PCs on a different network so that they are able to communicate with one another. 

**Commands I found Helpful**
ip route (network, subnet mask, next path)
write memory
show ip route

**Question 1** 
PC0 Information 
IP Address : 192.168.30.3
Default Gateway: 192.168.30.1
Both the pings to the default gateway and PC1 were successful, while unable to ping PCs 2-5.

**Question 2** 
The ping to other networks fails due to the routers not having routes yet configured to networks they are not directly connected to. 

**Question 3** 
ip route 192.168.20.0 255.255.255.0 10.10.10.1
ip route 192.168.30.0 255.255.255.0 10.10.10.1
ip route 10.10.20.0 255.255.255.0 10.10.10.1

**Question 4**

<img width="698" height="1018" alt="PC0 8-1" src="https://github.com/user-attachments/assets/6e88a357-104b-47a3-abae-457ccf329772" />
<img width="694" height="684" alt="PC2 CROSS NETWORKS" src="https://github.com/user-attachments/assets/5f857756-be66-4b20-bde0-32ef8386f4d5" />

**Question 5**
The show ip route command is showing R1's list of all the networks it knows it can reach. Routes marked with C are physically connected, so it already knows they exist, while the routes marked with S are the ones that I manually entered. 

**Question 6** 
R3's routing table is similar to R1's. The C routes, which in this case are the 10.10.10.0 and 192.168.10.0, are the networks that are directly connected, while the S routes are the ones I configured manually, and they all point back to R1 as it communicates the information that R3 does not have. 

*Question 7**
The challenge with using 25 different network segments is that with static routing, things can get really complicated fast. Not only would every router need to be manually typed out for every network, as we did in this lab, but also have to update each individual router, if anything were to change. It would be a very overwhelming process, which is why dynamic routing is often the more useful method compared to static routing.




