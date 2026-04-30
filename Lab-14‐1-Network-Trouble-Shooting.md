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

**Troubleshooting Approach**
**Would another approach have been better?**


**Challenge 4**

**Troubleshooting Approach**
**Would another approach have been better?**


**Challenge 5**

**Troubleshooting Approach**
**Would another approach have been better?**

