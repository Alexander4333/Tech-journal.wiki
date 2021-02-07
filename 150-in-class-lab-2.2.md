Lab 2.2 - Observing Network Activity
💡In this lab, students will observe ARP and ICMP traffic within a simple LAN
Goals
•	Understand the role of MAC addresses in LAN communication
•	Observe ARP communication
•	Introduce basic features of Wireshark and traffic analysis
Installing Wireshark on xubuntu
•	Watch the following video and install wireshark on your xubuntu system.

Pinging the Default Gateway
•	Our virtual class gateway is 10.0.17.2
•	Use arp -a to show the list of IP addresses and MAC addresses your system has recently communicated with and has cached the mapping between layer 2 and layer 3 addressing schemes.
•	Watch the following video to see how to capture traffic

1. Capture a "ping" to the default gateway
•	Open up a terminal window on xubuntu
•	In Wireshark, start a capture of the Ethernet interface (ens160)
•	Back in the command prompt, determine your default gateway through arp -a.  Ping the Default Gateway IP address three times.
o	ping -c3 ip_address_of_gateway
•	When ping ends, go to Wireshark and stop the capture
2. Inspect the results in Wireshark
•	Click on the ICMP Ping Request packet
o	Deliverable 1: What are the source and destination MAC addresses? (Not IP Addresses)
o	Vmware_b3:18;ec (00;50:56:b3:18:ec), dst WMare_b3:f3:a2 (00:50:56:b3:f3:a2)
•	Click on one of the ICMP Ping Response packet
o	Deliverable 2: What are the source and destination MAC addresses?
o	VMare_b3:f3:a2 (00:50:56:b3:f3:a2), dst VMware_b3:18:ec (00:50:56:b3:18:ec)
Observe a simple capture - Ping your other LAN  IP addresses for the first time
1.	Repeat the Wireshark capture of a ping - but this time use an IP Address of one of your neighbors that you have not yet pinged (verify with arp -a).  Watch this video and answer the associated deliverables.  Run a test similar to the one in the video
2.	Inspect the results in Wireshark
o	Deliverable 3.  Take a screenshot showing the ARP request and ARP response from the new destination system.

![image](https://user-images.githubusercontent.com/71094171/107161584-9e1c3d00-696b-11eb-9d03-55ac54a2fdf5.png)

o	 
o	Deliverable 4.  What is the MAC address for the destination system? 00:50:56:b3:e2:6a
Journaling
Deliverable 5.  A link to your tech journal.  This is arguably a short lab but we did cover some interesting technical things that should be documented.  Remember to add a reflective component and at least 3 articles.  some of these might include:


•	You installed wireshark on linux.  What does that -y in the installation command actually do? It says yes before it asks you the question.
•	You added your named user to an existing group in linux.  Did you catch what happened before and after Hermione logged off? Nope
•	 When do you think group permissions take effect in Ubuntu?when you ping eachother
•	You likely invoked a display filter 
•	You learned how to clear your arp cache in linux.  Can you do the same in Windows?  How? 
•	Yes its arp -d
•	You watched how ARP communications were necessary before communicating over layer 3 with a new neighbor.  This is a key concept.  A few remarks in your own words would be great. Its great to findout whos on the same network
•	You saw how wireshark details are organized by Frame, Ethernet, IP and arguably transport layers.

