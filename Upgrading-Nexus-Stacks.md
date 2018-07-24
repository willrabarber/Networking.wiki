Download relevant NXOS system and kickstart files from Cisco, in this case we will use 7.3.3.N1.1.

Download and install TFTP server to run on your PC, TFTPD64 is a lightweight bit of suitable software.

Then copy files to the switch.

 copy tftp://10.1.35.147/n6000-uk9-kickstart.7.3.3.N1.1.bin bootflash: <vrf management>

 copy tftp://10.1.35.147/n6000-uk9.7.3.3.N1.1.bin bootflash: <vrf management>

Then check the VPC status of the switches, assuming that they are running in VPC configuration.  Install the update on the Master initially, then the secondary once the master is back up.

server-sw-s140-b02-01# sh vpc brief
Legend:
                (*) - local vPC is down, forwarding via vPC peer-link

vPC domain id                     : 1
Peer status                       : peer adjacency formed ok
vPC keep-alive status             : peer is alive
Configuration consistency status  : success
Per-vlan consistency status       : success
Type-2 consistency status         : success
vPC role                          : primary
Number of vPCs configured         : 1
Peer Gateway                      : Disabled
Dual-active excluded VLANs        : -
Graceful Consistency Check        : Enabled
Auto-recovery status              : Enabled (timeout = 240 seconds)

vPC Peer-link status
---------------------------------------------------------------------
id   Port   Status Active vlans
--   ----   ------ --------------------------------------------------
1    Po123  up     1,101-107,111,113,115,320,700-708,711,713,1000-100
                   1,1003-1007,3904


Check VPC status is fully up before running the upgrade on the secondary switch.

install all kickstart bootflash:n6000-uk9-kickstart.7.3.3.N1.1.bin system bootflash:n6000-uk9.7.3.3.N1.1.bin


