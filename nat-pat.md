* Router(config)#ip nat pool champ 216.93.144.10 216.93.144.10 netmask 255.255.255.0
1. it creates a nat pool named champ with the beginning and ending of ip range

* Router(config)#access-list 1 permit 192.168.0.0 0.0.255.255
1. creates a access list which identifies which address ranges can/ will use the champ pool later
2. note the backwards wild card subnet mask  
3. https://en.wikipedia.org/wiki/Wildcard_mask


* Router(config)#ip nat inside source list 1 pool champ overload

1.  this actually assigns access pool to champ
2. this link talks about overloads 
3. http://www.firewall.cx/cisco-technical-knowledgebase/cisco-routers/260-cisco-router-nat-overload.html

* Router#sh ip nat translations
1. shows the nat ip translation table
