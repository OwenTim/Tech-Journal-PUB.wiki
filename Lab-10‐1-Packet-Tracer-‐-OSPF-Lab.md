## Owen Roma
# Week 10 

In this lab, I configured OSPF on the routers in the Packet Tracer starter file and observed how it automatically locates the best path between routers using cost.

**Commands I found Helpful**
* router ospf 1 
* network
* show ip ospf, neighbor
* show ip route ospf
* show ip ospf 1 


**OSPF NEIGHBORS**

<img width="654" height="127" alt="Screenshot 2026-04-30 010341" src="https://github.com/user-attachments/assets/a3cfa9de-5d6d-424c-b92e-63f15c1c0989" />
<img width="664" height="148" alt="Screenshot 2026-04-30 010425" src="https://github.com/user-attachments/assets/52303191-b2a7-49bb-a74a-9c7b0221a792" />
<img width="656" height="96" alt="Screenshot 2026-04-30 010500" src="https://github.com/user-attachments/assets/c1daa67a-637f-41b7-810b-10b560847f97" />

**Routing Tables**
**R1**
<img width="649" height="110" alt="Screenshot 2026-04-30 010629" src="https://github.com/user-attachments/assets/3812663d-2f49-498d-abb7-144872edfde2" />
* 192.168.10.0 - 65
* 192.168.30.0 - 65
- Both networks have an equal cost of 65.
**R2**
<img width="654" height="78" alt="Screenshot 2026-04-30 010728" src="https://github.com/user-attachments/assets/4d1bc25f-2767-4563-a237-db961119c016" />
* 10.10.10.0 - 128
* 192.168.10.0 - 129
* 192.168.20.0 - 65
- The lowest cost network of R2 is 192.168.20.0 at a cost of 65. 192.168.10.0 has the highest with 129. 
**R3**
<img width="644" height="112" alt="Screenshot 2026-04-30 010757" src="https://github.com/user-attachments/assets/f93fdfc3-0e73-4cc8-af73-97f6299465da" />
* 10.10.20.0 - 128
* 192.168.20.0 - 65
* 192.168.30.0 - 129
- The lowest cost network of R3 is 192.168.20.0 at a cost of 65. 192.168.30.0 has the highest cost with 129

**Detailed OSPF Configuration 
<img width="651" height="391" alt="Screenshot 2026-04-30 011128" src="https://github.com/user-attachments/assets/b7110189-c74f-4437-b44d-5685fcd76bb9" />
<img width="651" height="392" alt="Screenshot 2026-04-30 011017" src="https://github.com/user-attachments/assets/09b02dc8-215b-4a0a-af25-49610059d51f" />
<img width="664" height="408" alt="Screenshot 2026-04-30 011150" src="https://github.com/user-attachments/assets/d9692251-ae5b-4c40-becc-ac7a7a52e015" />

**Configuring OSPFv2 on Cisco**
enable
configure terminal
router ospf 1
network <address> <mask> area 0
end 
write memory



