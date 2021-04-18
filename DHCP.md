DHCP is a four step process 

step 1: discover    the client broadcast to layer 2 and layer 3 to find a DHCP server

step 2: Offer       the DHCP broadcasts on layer 2 and layer 3 with a proposed IP address to assign. Its posable for more than 1 DHCP server to respond

step 3: request     the client formally asks for the offered IP address.  

step 4: Acknowledge the DHCP sever formally assigns the IP address and passes back other information such as the DNS and the default gateway.

this is a good explanation of DHCP
https://docs.oracle.com/cd/E19253-01/816-4554/dhcp-overview-3/index.html#:~:text=DHCP%20servers%20that%20receive%20the,looking%20at%20the%20following%20information%3A&text=Once%20the%20server%20knows%20the,address%20appropriate%20for%20the%20client.

**windows commands**

ipconfig/release: releases ip address

ipconfig/renew:   it asks for a new ip address

![image](https://user-images.githubusercontent.com/71094171/115161641-e4c59c00-a06c-11eb-9ac2-68cfdf7f62c4.png)


