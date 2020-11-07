SUBMISSION: Open a command prompt and run the command
ipconfig /all

and put the output for **ONLY** your LAN IP address in your GitHub submission and put two asterisks next to your IP address, Physical Address, Subnet Mask, and Default Gateway.
Wireless LAN adapter Wi-Fi:

   Connection-specific DNS Suffix  . : champlain.edu
   Description . . . . . . . . . . . : Intel(R) Wireless-AC 9560 160MHz
   Physical Address. . . . . . . . . : 7A-33-2C-13-0D-**
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::69f2:6b4c:552c:89bc%12(Preferred)
  ** IPv4 Address. . . . . . . . . . . : 184.171.149.25(Preferred) ***
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Lease Obtained. . . . . . . . . . : Wednesday, November 4, 2020 6:06:36 PM
   Lease Expires . . . . . . . . . . : Thursday, November 5, 2020 10:17:03 PM
   Default Gateway . . . . . . . . . : 184.171.149.250
   DHCP Server . . . . . . . . . . . : 216.93.150.162
   DHCPv6 IAID . . . . . . . . . . . : 209335084
   DHCPv6 Client DUID. . . . . . . . : 00-03-00-01-7A-33-2C-13-0D-12
   DNS Servers . . . . . . . . . . . : 216.93.145.253
                                       216.93.145.247
   NetBIOS over Tcpip. . . . . . . . : Enabled

Nmap allows the usage of a range of IP address, where a range is specified with a hyphen between the lower number and the upper number in the range. These ranges can be used in any of the dotted quad numbers that make up the IPv4 address. Here are two examples for a Class C (/24) range and a Class B (/16) range.

SUBMISSION: If you were told the "SCOPE" of your scan is all hosts within the subnet: 192.168.1.32/27, what is the "Host Address Range" you are allowed to scan? Use http://www.subnet-calculator.com/ and enter the IP address and the "27" as the "Mask Bits."  List the range of IP addresses you can scan.

**184.171.149.1 - 184.171.149.30**

SUBMISSION: If you were told the "SCOPE" of your scan is all hosts within the subnet: 192.168.4.0/255.255.255.0, what is the "Host Address Range" you are allowed to scan? Use http://www.subnet-calculator.com/ and enter the IP address and the "255.255.255.0" as the "Subnet Mask." List the range of IP addresses you can scan. 

**192.168.4.1 - 192.168.4.254**

SUBMISSION: What is the nmap command displayed in the Command window?
**nmap -T4 -F 184.171.149.25/24**

SUBMISSION: Look at the Nmap Options Summary Page. What does the option –sn specify? 
**-sn: Ping Scan - disable port scan**

Click Scan and wait for your scan to complete. Provide a synopsis of your results including:

1) the number of hosts scanned
256 addresses

2) the number that are up
256 IP addresses (23 hosts up

3) how long the scan took.
25.37

**Quick Scan**

Change the Profile to Quick Scan.

SUBMISSION:What is the nmap command displayed in the Command window?
nmap -T4 -F 184.171.149.25/24

SUBMISSION: Look at the Nmap Options Summary Page. What do the options –T4 and -F mean?
 -F: Fast mode - Scan fewer ports than the default scan
  -T<0-5>: Set timing template (higher is faster)

SUBMISSION: Click Scan and wait for your scan to complete. Provide a synopsis of your results 
(use the table below) including:

1) the number of hosts scanned
256 ip addresses
2) the number that are up
10 hosts
3) how long the scan took
26.98
4) explain what is different about these results versus the ping scan.  Provide details in your response.  What specifically is different?
shorter amount of time and same amount of people to scan. the ping on gave me if there was a device there and type of device on the MAC addresses. the quick scan looked for open ports
100 ports scan

**Regular Scan**
Click the Scan menu and open a new Window. Set your target to the same range used above and set the Profile to Regular Scan.

SUBMISSION: What is the nmap command displayed in the Command window? 
nmap 184.171.149.25/24

SUBMISSION: Click Scan and wait for your scan to complete. Provide a synopsis of your results including:

1) the number of hosts scanned
256 ip addresses
2) the number that are up
19 hosts
3) how long the scan took
83.27 seconds
4) The synopsis for this section must compare the results with the results from above and emphasize any differences. (What differences are there between this scan and the “Quick Scan.”) 

a lot more detail on how many people are on and services. same amount of people to scan. 
1000 ports scan


SUBMISSION: Choose each of these profiles and record the nmap commands. Use the Options Summary Page to compare the options used by each.
Intense Scan
Command
nmap -T4 -A -v

-A option
 -A: Enable OS detection, version detection, script scanning, and traceroute

-v option
 -v: Increase verbosity level (use -vv or more for greater effect)



Quick Scan Plus 
Command
nmap -sV -T4 -O -F --version-light

-sV option
  -sV: Probe open ports to determine service/version info

-O option
-O: Enable OS detection

--version-light
 --version-light: Limit to most likely probes (intensity 2)


Click the Scan menu and open a new Window. Set your target to the same range used above and set the Profile to Quick Scan Plus

Click Scan and wait for your scan to complete.

Which host on your network has the most network ports open?  (You may see more on your own hosts because you are scanning from it so exclude your system).
184.171.149.7 has 3 ports open  it appears to be someone wireless card AzureWave Technology

Why did we start this assignment with a ping scan first?
to limit the longer scans to interesting hosts



