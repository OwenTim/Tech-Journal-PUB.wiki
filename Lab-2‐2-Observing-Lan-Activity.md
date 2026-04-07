# Owen Roma 
## Week 2 


In this lab, I used Wireshark to capture and analyze ICMP ping traffic on my local network to observe how MAC addresses are used in LAN communication.

**Commands I Found Helpful**
ipconfig /all - displays full network configuration.
ping (ip or host) - sends ICMP request to test connectivity.
Wireshark's display filter - was able to easily find the ICMP packets

**Problems Troubleshooting**

**Slow Downloading in VM**
Wireshark had been loading at extremely low speeds (6.4 KB/s) inside the VM due to an unknown reason; I eventually was able to access my Gmail from inside the VM and was able to email the Wireshark installer directly to me, which it downloaded in seconds. 

**Default Gateway Blocked Pings** When I pinged the default gateway, all 4 packets timed out. While still completely unsure of the reason, it may be due to the router blocking my ICMP requests. Alternatively, I pinged 8.8.8.8, which is a Google DNS server, and that worked fine. 

**Lab Specific Questions** 
**What is a MAC address, and what are its components?** A MAC address is a unique identifier assigned to a NIC. It is written as 6 pairs of numbers and letters, with the first 3 pairs identifying the manufacturer, and the latter identifying the specific device.
**How do you get a MAC address?**
**What is Wireshark, and how do you use it?** Wireshark is a program that captures and displays network traffic. Open Wireshark, Click Ethernet, and Start Capturing. 
**How do you find a protocol in Wireshark?** Type the protocol name in the filter bar. 
**Screenshots**
<img width="1025" height="776" alt="Request - part 1" src="https://github.com/user-attachments/assets/c75bc8b2-17c8-4389-84a9-4d9eb31df147" />
<img width="1029" height="765" alt="Reply part 1" src="https://github.com/user-attachments/assets/e7dc5393-c749-4d5b-a792-30359ddf0e07" />
<img width="514" height="210" alt="pt 2" src="https://github.com/user-attachments/assets/64e981b4-ff99-41d8-ac7f-31f431b7018a" />
<img width="783" height="146" alt="Request part 2" src="https://github.com/user-attachments/assets/22acd30a-2069-451c-95b3-ecf89e0cfd5c" />

