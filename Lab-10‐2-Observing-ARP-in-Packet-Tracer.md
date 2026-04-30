## Owen Roma 
# Week 10 

In this lab, I built a small network in Packet Tracer with 4 PCs and a switch. I assigned IP addresses to each PC and observed how MAC addresses and ARP tables worked to communicate with devices.

**Commands I found helpful**
* arp -a 
* show mac-address-table

**PC0 Info**
* MAC Address: 00:60:2f:C1:05:46
There was no IP address assigned by default to PC0
There were no IP addresses assigned to the switch.

PCs being on the same network means that they share the same network ID and subnet mask, which allows them to communicate directly without the need for a router. 

**Successful Ping**
<img width="489" height="217" alt="Screenshot 2026-04-30 022428" src="https://github.com/user-attachments/assets/1eac77ee-58ef-4e2e-968f-3ac76075d890" />

| MAC Address | Port |
|--|--|
| 0001.43d1.0724 | Fa0/9 |
| 000a.411b.5dda | Fa0/12 |
| 0060.2fc1.d546 | Fa0/10 |
| 0090.0c5e.dea2 | Fa0/11 |


**Network**
<img width="939" height="595" alt="Screenshot 2026-04-30 030208" src="https://github.com/user-attachments/assets/5cb52b0c-108d-400e-9d30-fe431b6018f2" />


