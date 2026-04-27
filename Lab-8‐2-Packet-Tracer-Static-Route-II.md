## Owen Roma
# Week 8

In this lab, I built a two-site business network in Packet Tracer and configured static routes to allow the four subnets to communicate.


**Question 1**
* Sales West 154.103.16.0/23 255.255.254.0 154.103.16.1 154.103.17.254 154.103.16.1
* Finance West 154.103.18.0/24 255.255.255.0 154.103.18.1 154.103.18.254 154.103.18.1
* Sales East 154.103.19.0/25 255.255.255.128 154.103.19.1 154.103.19.126 154.103.19.1
* Finance East 154.103.19.128/26 255.255.255.192 154.103.19.129 154.103.19.190 154.103.19.129

**Question 2** 
- SalesWest checks the destination IP and determines if SalesEast is on a different network using the subnet mask.
- SalesWest then sends the packet to its default gateway through the west router.
- WestRouter then checks its routing table for a route. 

**Question 3*
<img width="683" height="679" alt="Screenshot 2026-04-26 204216" src="https://github.com/user-attachments/assets/877df246-56ee-4db6-be28-0f0226fdca5b" />
* 

**Question 4** 
<img width="686" height="677" alt="Screenshot 2026-04-26 204255" src="https://github.com/user-attachments/assets/f8de8c41-0c26-4459-9102-d799625c09bf" />

**Question 5**
- WestRouter ip route 154.103.19.0 255.255.255.128 192.168.0.2
ip route 154.103.19.128 255.255.255.192 192.168.0.2

- EastRouter ip route 154.103.16.0 255.255.254.0 192.168.0.1
ip route 154.103.18.0 255.255.255.0 192.168.0.1
