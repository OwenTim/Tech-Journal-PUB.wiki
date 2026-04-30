## Owen Roma
# Week 14



**Challenge 1**
<img width="676" height="645" alt="Screenshot 2026-04-30 070824" src="https://github.com/user-attachments/assets/d4c884ff-9fa6-4106-b861-08d10d86937b" />

**Troubleshooting Approach**
* Bottom-up Approach
* Starting at Layer 1, I checked the physical connections as they were originally orange, but not for long before resolving themselves.
* I moved to Layer 3, and checked the router interface with the show ip interface brief command, and both connections were up and were configured correctly.
* I checked both laptop IP configurations, which is when I noticed the Skiff laptop was missing its default gateway.
* It was fixed by by adding 192.168.1.1, following that the ping was succesful

**Would another approach have been better?**
I believe the divide and conquer could have been slightly faster; this was still an effective method.

**Challenge 2**
<img width="682" height="672" alt="Screenshot 2026-04-30 073647" src="https://github.com/user-attachments/assets/5dcaf621-bd95-4008-a98d-d8c36cf53f70" />

**Troubleshooting Approach**
* Bottom-up Approach
* Starting at Layer 1, I noticed a red indicator on the link between the router and the skuff switch. I then used show ip interface brief and found that FastEthernet0/1 had no addresses assigned.
* I configured the correct IP address and ran no shutdown on Fa0/1, and while the first ping got only 1 out of 4 replies, the second ping got 4 successful pings.

**Would another approach have been better?**
* The bottom-up approach worked perfectly here. 


**Challenge 3**
<img width="610" height="235" alt="Screenshot 2026-04-30 081416" src="https://github.com/user-attachments/assets/770b93e1-b51e-4c3a-879e-f52a1dec233d" />

**Troubleshooting Approach**
* Divide and Conquer
* Started in the middle by checking the router, both interfaces were shown as up with the correct IPs 
* Tested connectivity between PC0 to PC4 and it failed
* Tested PC0 to its own gateway, and it failed
* tested PC0 to PC1 on the same network with success
* Tested the router pinging PC0, and it failed, which narrowed the problem to the router and switch connections
* Tried connecting a cable to Fa0/0 on the router and noticed it was not avaliable, which led me to think they were connected to the wrong ports.
* I then deleted both router cables and reconnected them, which allowed for a successful ping  

**Would another approach have been better?**
The Follow-the-Path Approach would have been more efficient 


**Challenge 4**
<img width="663" height="263" alt="Screenshot 2026-04-30 083146" src="https://github.com/user-attachments/assets/bf824117-6b2b-4617-8411-3a1edcc48ec0" />

**Troubleshooting Approach**
* Bottom-Up 
* Starting at layer 1, I noticed the red links on Router2's connections.
* Checked all three routers with show ip interface brief, and they were all up.
* Moved to layer 3 and checked the routing tables on router1 and router3, this is where I found that Router1 had 4 subnets in its table, but Router3 had only 3.
* Fixed by adding the IP route on Router3, following which the ping was successful. 

**Would another approach have been better?**
Once again, the follow-the-path approach would have worked more efficiently. here 


**Challenge 5**
<img width="653" height="259" alt="Screenshot 2026-04-30 084524" src="https://github.com/user-attachments/assets/7212a850-760f-4542-b2ce-537c633416ef" />

**Troubleshooting Approach**
* Spot the Differences
* Started by looking at the multilayer switch, and found that VLANs 10 and 20 interfaces were configured but had no ports assigned to them 
* Checked 2nd Floor switches VLAN table, in which I discovered Guest Laptop 2 was on VLAN 1 instead of VLAN 20.
* I fixed Guest Laptop 22's port to VLAN 20 on the 2nd Floor Switch.
* I checked the 1st floor switch and confirmed that Clinic PC1 and Guest Laptop 1 were correctly assigned.
* I found that GigabitEthernet0/2 on the 1st floor switch was set to access instead of trunk, and the same for GigabitEthernet0/1 on the Multilayer switch. 
*The ping from Clinic PC1 to Guest Laptop 2 was then successful.

**Would another approach have been better?**
The bottom-up approach, alongside the spot-the-difference approach, was effective due to the multiple issues. 

