Apply the following configuration to the EFW: 

! Which context is this - admin or system?

#Enable Management on External FW 
! 
interface Management0/1 
no shutdown 
! 
context external 
allocate-interface Management0/1 visable 
! 
external 
! 
ip local pool mgmt 10.56.0.141-10.56.0.145 mask 255.255.255.0 
! 
interface Management0/1 
management-only 
nameif oob-mgt 
security-level 100 
ip address 10.56.0.140 255.255.255.0 cluster-pool mgmt 
! 
snmp-server group GRP_SNMPV3 v3 priv 
snmp-server host inside 10.27.255.13 community <SNIP> version 2c 
snmp-server host inside 10.34.255.13 community <SNIP>version 2c 
snmp-server host inside 10.24.128.25 poll community <SNIP>version 2c 
snmp-server host oob-mgt 10.24.128.10 community <SNIP>version 2c 
snmp-server host inside 10.27.244.62 community <SNIP>version 2c 
snmp-server location L08DC/LB2M2 
snmp-server contact Network Services 
! 
