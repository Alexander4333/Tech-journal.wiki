Lab 2.1 Small Lan with xubuntu


💡In this lab we will begin to get our hands dirty leveraging a basic virtual machine configured on a small local area network.

Goals
Remote Connectivity with viewportal and vcenter01
DHCP
Configuring a static address assignment
Observing the function of a network switch
Using ping to test connectivity
Back to DHCP


Accessing your VMs
Watch the following video
Note:  If your VM is turned off, hunt down the green power button and turn it on.  The username/password is champuser/Ch@mpl@1n!21
Deliverable 1.   Provide a screenshot similar to the following

![image](https://user-images.githubusercontent.com/71094171/106691487-95112180-65a1-11eb-843f-1a632324208c.png)



Securing your Virtual Machine
Watch the following video
Deliverable 2.  Show the output of whoami and elevate to root.  Provide a screenshot similar to the one below.

 
![image](https://user-images.githubusercontent.com/71094171/106691586-c25dcf80-65a1-11eb-962a-c26804ebb5e8.png)


💡You may notice that you already have an IP Address.  This is because there is a service called DHCP that is providing this information for you.  Later we will change our IP addressing scheme to static but for now, keep it as DHCP.

Deliverable 3.  What is your IP Address? Note, the interface labeled ens160 is what you are after.  The first one (lo) is the loopback adapter or an IP address that is only used by the host itself.

10.0.17.62/24

Deliverable 4.  What is your MAC/Physical Address?  This is a six byte value.

00:50:56:b3:18:ec

Deliverable 5.  Identify an OUI tool (there is one demonstrated in the Lecture 2.2 video) and determine the manufacturer of the ens160 network adapter.  Who made this adapter?

Installing net-tools
There are two commands we are going to use that will help us better understand our network settings.  Unfortunately they are not installed.  Let's install them.



Run the ifconfig command and take careful note of the IP Address and MAC Address for the interface ens160.
The arp cache

Deliverable 6.  Type arp -a, you should see the mapping of the upstream routers IP Address(10.0.17.2) and MAC Address.  What is the upstream routers MAC Address?

00:50:56:b3:f3:a2

Find at least three other systems in the range from 10.0.17.5-250.  You would do this by just pinging sequential addresses (ping 10.0.17.5 and so on.  10.0.17.51 is a good place to start too).  You could also ask three fellow students what their IP addresses are.

Having successfully pinged 3 systems similar to the screenshot below, we will examine the arp cache.



💡Within a local area network, just like the one you are on.  A system must know the physical MAC address of the remote host it is communicating with.  We will discuss the Address Resolution Protocol a bit later, but that is the service that is making this happen!

Deliverable 7.  Provide a screenshot of your arp cache with at least 3 complete entries.  Interestingly enough, those systems we have successfully pinged will be entered into a table that maps the remote ip address (the destination of your ping) to its IP address.  The screenshot below illustrates this.


![image](https://user-images.githubusercontent.com/71094171/106691797-24b6d000-65a2-11eb-905e-87a05766322e.png)




Deliverable 8.  Provide a link to your technical journal.  Make sure you have a reflection on this exercise as well as at least three articles.  There is a good deal to document about this lab in your technical journal such as:

this exercise was painful but fun. I had a hard time logging into the VM and changing to root in terminal. I was also having a ping problem where it woulding pick up anything. But seeing all the commands work for you is satisfying. I would rate this a 6/10

https://adamtheautomator.com/ipconfig-commands/

https://edu.gcfglobal.org/en/basic-computer-skills/installing-software-on-your-windows-pc/1/

https://kb.netgear.com/989/Testing-network-connectivity-with-ping
The whoami and sudo -i commands
changing passwords
Adding an administrative user
Installing software
Getting Network information with two different commands (ip addr and ifconfig)
Pinging systems
Displaying the arp cache
