To configure

interface Ethernet101/1/13
  switchport monitor
  no shutdown


monitor session 1 
  description INC0013061
  source interface Ethernet101/1/12 both
  destination interface Ethernet101/1/13
  no shut

See http://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus5600/sw/system_management/7x/b_5600_System_Mgmt_Config_7x/configuring_span.html

To verify

BP-L08DC-SAS-04# show monitor 
Session  State        Reason                  Description
-------  -----------  ----------------------  --------------------------------
1        up           The session is up       INC0013061      


BP-L08DC-SAS-04(config-monitor)# show monitor session 1
   session 1
---------------
description       : INC0013061
type              : local
state             : up
acl-name          : acl-name not specified
source intf       : 
    rx            : Eth101/1/12   
    tx            : Eth101/1/12   
    both          : Eth101/1/12   
source VLANs      : 
    rx            : 
source VSANs      : 
    rx            : 
destination ports : Eth101/1/13   

Legend: f = forwarding enabled, l = learning enabled

