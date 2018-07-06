To configure a port channel find available ports:

Eth101/1/38   --                 disabled  1         auto    auto    1G/10G    

In this case we will assume that this is available on both ports in the VPC pair, you will have a choice of how you want to configure the channel:

BP-L08DC-SAS-05(config)# conf t
BP-L08DC-SAS-05(config)# int et 101/1/38
BP-L08DC-SAS-05(config-if)# channel-group 666 mode ?
  active   Set channeling mode to ACTIVE
  on       Set channeling mode to ON
  passive  Set channeling mode to PASSIVE

BP-L08DC-SAS-05(config-if)# channel-group 666 mode 

Channel Mode 	Description 
passive 	LACP mode that places a port into a passive negotiating state, in which the port responds to LACP packets that it receives but does not initiate LACP negotiation.
active 	LACP mode that places a port into an active negotiating state, in which the port initiates negotiations with other ports by sending LACP packets.
on 	All static port channels, that is, that are not running LACP, remain in this mode. If you attempt to change the channel mode to active or passive before enabling LACP, the device returns an error message.
	You enable LACP on each channel by configuring the interface in that channel for the channel mode as either active or passive. When an LACP attempts to negotiate with an interface in the on state, it does not receive any LACP packets and becomes an individual link with that interface; it does not join the LACP channel group.

We normally use on or active.

To configure ports as them to the port-channel, then configure the port channel.

BP-L08DC-SAS-05(config-if)# channel-group 666 mode ?
  active   Set channeling mode to ACTIVE
  on       Set channeling mode to ON
  passive  Set channeling mode to PASSIVE

BP-L08DC-SAS-05(config-if)# channel-group 666 mode active
BP-L08DC-SAS-05(config-if)#int po 666

BP-L08DC-SAS-05(config-if)#interface port-channel506
BP-L08DC-SAS-05(config-if)#switchport mode trunk
BP-L08DC-SAS-05(config-if)#switchport trunk native vlan 509
BP-L08DC-SAS-05(config-if)#switchport trunk allowed vlan 500-509

This configuration turns it into a trunk, gives a native vlan of 509 and allows 500-509 along the trunk.  They can also be configured as access ports.

If you are using them on a VPC with the port pair on the other switch also add the following command to allow them to use the VPC link, with the number being the port-channel number.

BP-L08DC-SAS-05(config-if)#vpc 666

To check the Port-Channel status use the following command:

BP-L08DC-SAS-05# sh port-channel summary 
Flags:  D - Down        P - Up in port-channel (members)
        I - Individual  H - Hot-standby (LACP only)
        s - Suspended   r - Module-removed
        S - Switched    R - Routed
        U - Up (port-channel)
        M - Not in use. Min-links not met
--------------------------------------------------------------------------------
Group Port-       Type     Protocol  Member Ports
      Channel
--------------------------------------------------------------------------------
606   Po606(SU)   Eth      NONE      Eth101/1/38    Eth101/1/38    

