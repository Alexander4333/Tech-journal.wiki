

Creating VLANs on a switch

 

                https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960/software/release/12-2_40_se/configuration/guide/scg/swvlan.pdf

 

                Creating VLANs is a two step process. Create the VLAN database and then configure each port

 

               ** step 1:** Add VLANs to switch database

                                IOS commands

                                               

                                                Switch# vlan database  *** this is being deprecated

                                                Switch(vlan)

                                                vlan 10 ENG

                                                vlan 20 MKT

                                               

                **Step 2:**  Configure each port for the proper VLAN

                                                Switch#config t

                                                Switch(config)# interface FastEthernet 0/1  (or whichever port)

                                                Switch(config)# Switchport mode access   

                                                Switch(config-if)# switchport access vlan 10

 

                                Configure the trunk

                                                Switch(config)# interface FastEthernet 0/2

                                                Switch(config-if)# switchport trunk allowed vlan 10

                                                Switch(config-if)# switchport trunk allowed vlan 20

 

                **Step 3:**  Check work

                                Switch#  show vlan