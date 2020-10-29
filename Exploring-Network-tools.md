nslookup
1. Click on the magnifying glass in the Windows taskbar and type ‘cmd’. Open the Command Prompt application that pops up.

2. The command nslookup is used to find the IP address of a host and the hostname for an IP address.

3. Type into the command prompt window

nslookup champlain.edu

The IP address shown in the ‘Non-authoritative answer’ portion is Champlain’s web server next to “Addresses”

Copy the output to your GitHub submission and put asterisks next to the IP Address(es). 
<pre>
C:\Users\sasha>nslookup champlain.edu
Server:  ns.champlain.edu
Address:  216.93.145.253

Name:    champlain.edu
****Address:  208.115.107.132



</pre>
**Ping**

3. Type

ping x.x.x.x

into your command prompt, replacing x.x.x.x with the Champlain.edu IP address you found in Part 1. Let the program run to completion.

Copy the output to your GitHub submission and put asterisks next to the IP Address(es).
NOTE: By default, ping will send four packets (ICMP packets) and stop. If you need to run ping continuously on Windows, then run:

<pre>
C:\Users\sasha>ping 208.115.107.132

Pinging 208.115.107.132 with 32 bytes of data:
Reply from 208.115.107.132: bytes=32 time=73ms TTL=49
Reply from 208.115.107.132: bytes=32 time=70ms TTL=49
Reply from 208.115.107.132: bytes=32 time=69ms TTL=49
Reply from 208.115.107.132: bytes=32 time=71ms TTL=49

****Ping statistics for 208.115.107.132:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 69ms, Maximum = 73ms, Average = 70ms


</pre>

ping -t x.x.x.x

The -t will continuously run until you type Ctrl+c.

Part 3: Tracert (Where in the world in Champlain’s web server?)

Now, type

tracert -d www.champlain.edu

in your command prompt. The switch -d will not resolve hostnames so it runs faster. Let the program run to completion, and copy the output into your GitHub lab submission

 mentioned in class today Tracert shows you the path your network traffic takes from your machine to champlain.edu. Analyze the path that tracert returned (take note of the names/IPs returned from each hop in the route!)
<pre>
C:\Users\sasha>tracert -d www.champlain.edu

Tracing route to www.champlain.edu [208.115.107.132]
over a maximum of 30 hops:

  1     3 ms     5 ms     3 ms  184.171.149.252
  2     1 ms     1 ms     1 ms  10.0.0.111
  3     2 ms     1 ms     2 ms  10.0.2.2
  4     4 ms     2 ms     2 ms  204.13.40.101
  5     3 ms     2 ms     1 ms  10.10.129.85
  6     2 ms     4 ms     3 ms  10.10.129.77
  7    13 ms    15 ms    12 ms  216.66.24.137
  8    10 ms    10 ms    10 ms  184.105.213.217
  9    28 ms    28 ms    28 ms  184.104.193.173
 10    34 ms    36 ms    35 ms  184.105.223.178
 11    67 ms    68 ms    67 ms  184.104.194.21
 12    71 ms    70 ms    69 ms  206.81.80.37
 13    69 ms    67 ms    70 ms  216.244.88.166
 14    68 ms    68 ms    68 ms  216.244.88.10
 15    71 ms    70 ms   175 ms  216.176.176.116
 16    70 ms    76 ms    70 ms  208.115.107.132

Trace complete.


</pre>
How many hops did it take to get to the web server hosting www.champlain.edu?
**16**
