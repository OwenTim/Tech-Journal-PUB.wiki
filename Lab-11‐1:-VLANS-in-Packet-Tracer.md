## Owen Roma
# Week 11

In this lab, I configured VLANS on three switches in Packet Tracer and observed how those devices on the same VLAN can communicate while others cannot. 

**Deliverable 1, 2, & 3**
<img width="666" height="642" alt="Screenshot 2026-04-30 045921" src="https://github.com/user-attachments/assets/e39885c7-23f5-471f-91cd-10b13873bdbf" />
<img width="670" height="652" alt="Screenshot 2026-04-30 050007" src="https://github.com/user-attachments/assets/2bc574fc-7541-49b9-a972-bcdc4fe06bae" />
<img width="674" height="623" alt="Screenshot 2026-04-30 050050" src="https://github.com/user-attachments/assets/57be7e99-b092-411b-b372-f0ee120704bc" />

**Why can't PCs on different VLANS ping one another?**
PCs on seperate VLANs cannot ping one another due to the VLANS creating different broadcast domains. 

**Creating VLANS on a switch**
Enter the switch, go to the config tab, and into the VLAN database. Then enter the VLAN number and name and click add. 

**Configuring Access Port**
Enter the switch, go to the config tab, select the correct interface, change port mode to access, and set the VLAN to the specific VLAN

**Configuring a trunk port**
Enter the switch, go to the config tab, select the correct interface, change the port mode to trunk, make sure all the VLANs are checked, and use crossover cables to connect trunk ports between the correct switches. 
