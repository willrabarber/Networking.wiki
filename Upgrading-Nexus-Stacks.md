Download relevant NXOS system and kickstart files from Cisco, in this case we will use 7.3.3.N1.1.

Download and install TFTP server to run on your PC, TFTPD64 is a lightweight bit of suitable software.

Then copy files to the switch.

 copy tftp://10.1.35.147/n6000-uk9-kickstart.7.3.3.N1.1.bin bootflash: <vrf management>

 copy tftp://10.1.35.147/n6000-uk9.7.3.3.N1.1.bin bootflash: <vrf management>

Then check the VPC status of the switches, assuming that they are running in VPC configuration.  Install the update on the Master initially, then the secondary once the master is back up.

Check VPC status is fully up before running the upgrade on the secondary switch.