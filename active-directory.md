Steps to set up a network
 Main steps
	Need internet gateway and firewall
	Domain controller with DNS
	DHCP server (do before workstations if possible)
	Workstations joined to the domain

***

1. 	 Set up fw-01 as the firewall/default gateway

a.	Set network adapters in pfSense firewall (lab 1)

b.	The following are screens where you need to change the default.

i.	System Wizard: General Information

ii.	Hostname: fw1-yourfirstname

iii.	Domain: yourfirstname.local

iv.	Primary DNS: 8.8.8.8

c.	System Wizard:  Configure WAN Interface

i.	RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"

d.	System / User Manager:  Set Root Password

i.	Up to you. If you set it, then you need to remember it!

2.	Set up linux dhcp server (do early so you can set up dhcp when you set up the workstations (lab 3)

a.	Set IP address and hostname via nmtui (lab 4)

i.	Gateway is the address of fw01

ii.	Dns is the address of ad01

b.	Edit /etc/dhcp/dhcpd.conf

i.	Subnet 10.0.5.0 netmask 255.255.255.0 {  # lab 4)
````
option routers 10.0.5.2;                           # fw or default gateway
option subnet-mask 255.255.255.0;
option domain-name “alex.local”
option domain-name-server 10.0.5.5      # or ad01 IP
range 10.0.5.100 10.0.5.150                    #or whatever range you want to issue
````
}
````
c.	Install ssh
i.	sudo yum –y install openssh-server openssh-clients
ii.	sudo systemctl start sshd
iii.	systemctl status sshd    # make sure it worked
iv.	systemctl enable sshd     #make sure it starts on reboot
d.	Start dhcp services
i.	systemctl start dhcpd
ii.	systemctl enable dhcpd  # enable it to start at boot – IMPORTANT
iii.	firewall-cmd –add-service=dhcp –permanent     #allow dhcp port in bound
iv.	firewall-cmd –reload
v.	firewall-cmd –list-all    #see if it worked
3.	Set up a domain controller (lab 2)
a.	Create server if necessary
i.	Adjust network adapters
b.	Go to server manager, local servers
c.	Set static ip address, net mask, dns server (yourself) and gateway which should be fw01s IP
d.	Set to discoverable for systems on your LAN
e.	Set time zone
f.	Set workstation name ad01-alex
g.	Reboot
h.	Install domain controller role from server manager
i.	Manage => Add Roles => check domain services
ii.	Promote the system to the master
iii.	In the wizard, create your forest alex.local
iv.	Set recovery password and WRITE IT DOWN
i.	Go to DNS Manager and point to fw01
j.	Set up reverse DNS PTR record (lab 2)
k.	Add domain admin account alex-adm, add to domain admin group
l.	Add local user account alex
m.	
4.	Set up a workstation
a.	Create workstation
b.	Change host name
c.	Create user account alex
d.	Create admin account alex-loc (run lusrmgr.msc)
e.	At networks set up for dhcp or static IP
f.	join to domain (end of lab2)
i.	set dns to ad01 address
5.	
````