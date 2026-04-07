# Owen Roma
## Week 3

In this lab, I used Wireshark on Linux to capture and analyze ARP traffic, observing how computers use ARP to resolve IP addresses on a LAN network.  

**Commands I found Helpful**
* ip route show - Displays your default gateway
* arp -a - displays your current arp cache 
* sudo ip -s -s neigh flush all - clears the ARP cache in Linux
* ping (ip address) - sends an ICMP request to test connectivity 
* sudo arp-scan --localnet - scans your local network and shows all connected devices with their IP's and MAC addresses
* Wireshark Display Filter

 **Problems Troubleshooting** 
Due to my completing this assignment late, I was unable to ask a classmate to ping.  Alternatively, I used sudo arp-scan --localnet to find other devices on the network and used a neighbor as a substitute.

**Deliverable 1**
<img width="1527" height="700" alt="Kali arp request" src="https://github.com/user-attachments/assets/38dc2b74-f9b5-4700-92fb-c783358f2da6" />
**Deliverable 2** 
<img width="1541" height="709" alt="kali arp reply" src="https://github.com/user-attachments/assets/b3312896-a0ec-48c9-9094-6cfcfc85e712" />
**Deliverable 3**
"Who has 194.171.151.250? Tell 184.171.150.82" the target MAC is all zeros because the sender does not know it yet.
"184.171.151.250 is at 00:00:5e:00:01:64" the gateway responds with its MAC address. 
**Deliverable 4** 
<img width="1919" height="880" alt="Screenshot 2026-04-07 181017" src="https://github.com/user-attachments/assets/6c4bb5d5-87b9-4ca4-b0db-e4a9d111dfaa" />
**Deliverable 5** 
![IMG_6461](https://github.com/user-attachments/assets/f0e47e68-8984-417d-a8af-f5069f9dec54)
**Deliverable 6** 
When pinging 8.8.8.8, the ARP request was not for 8.8.8.8 but for the default gateway instead (184.171.151.250). I believe this is because 8.8.8.8 is outside my local network, so the computer does not attempt to find the MAC address directly. 