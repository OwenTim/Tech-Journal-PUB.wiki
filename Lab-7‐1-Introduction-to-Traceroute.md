## Owen Roma 
# Week 7 

In this lab, I used Wireshark to capture and analyze a traceroute to see how packets pass through routers one by one to reach the destination. 

**Commands I Found Helpful** 
traceroute (ip address)

**Question 1**
Source IP: 10.0.0.112
Destination IP: 184.171.144.71
TTL: 63

**Question 2** 
Source IP: 10.0.0.112
Destination IP: 184.171.144.71

**Question 3**
3 Packets from 10.0.0.112

**Question 4**
Source IP of Time To Live Exceeded and TTL of preceding ping request :
10.0.0.112 -  63
184.171.151.254 - 255
10.0.2.2 - 253
132.198.255.246 - 252 

**Question 5** 
132.198.255.246

**Question 6** 
TTL 64

**Question 7**
Traceroute works by sending packets with a low Time To Live value and increasing it by 1 with each packet. With each router a packet is passed through, it is decreased by 1, and when it eventually hits 0, that is when the "Time-To-Live exceeded" message is displayed. This is how Traceroute uses messages to figure out who is on the path. At the end of the process, you have a complete list of where each packet went through to get there. 
