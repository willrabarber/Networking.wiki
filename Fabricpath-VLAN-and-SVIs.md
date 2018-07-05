SVIs need to be created on the DSWs and HSRP created.

VLANs need to be created on DSWs and SASs.

Following example taken from creating VLANs for Melchett

Assign an unused VLAN to be used and configure it on both DSWs:

BP-L08DC-DSW-01# conf t
Enter configuration commands, one per line.  End with CNTL/Z.
BP-L08DC-DSW-01(config)# vlan 325 
BP-L08DC-DSW-01(config-vlan)# name L08DC_STO_325
BP-L08DC-DSW-01(config-vlan)# mode fabricpath 

Commands:
Vlan 325
Name L08DC_STO_325
Mode Fabricpath

On SAS switches you want the VLAN on:

BP-L08DC-SAS-02# conf t
Enter configuration commands, one per line.  End with CNTL/Z.
BP-L08DC-SAS-02(config)# Vlan 325
BP-L08DC-SAS-02(config-vlan)# Name L08DC_STO_325
BP-L08DC-SAS-02(config-vlan)# Mode Fabricpath

Which is the same vlan creation commands.

The SVIs are creates as follows.  Obviously renumber the Subnets accordingly to the IP rage assigned.


DSW-01

interface Vlan325
  description L08DC_STO_325
  no shutdown
  mtu 9216
  no ip redirects
  ip address 10.27.233.2/24
  no ipv6 redirects
  ip ospf passive-interface
  ip router ospf 1 area 0.0.0.1
  ip pim sparse-mode
hsrp bfd
  hsrp version 2
  hsrp 325 
    authentication md5 key-string 06CZ068625SJ9Gh
    preempt delay minimum 30 
    priority 110
    timers  1  3
    ip 10.27.233.1


DSW-02

interface Vlan325
  description L08DC_STO_325
  no shutdown
  mtu 9216
  no ip redirects
  ip address 10.27.233.3/24
  no ipv6 redirects
  ip ospf passive-interface
  ip router ospf 1 area 0.0.0.1
  ip pim sparse-mode
hsrp bfd
  hsrp version 2
  hsrp 325 
    authentication md5 key-string 06CZ068625SJ9Gh
    preempt delay minimum 30 
    priority 105
    timers  1  3
    ip 10.27.233.1


