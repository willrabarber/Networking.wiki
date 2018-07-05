https://edennington.wordpress.com/2013/08/13/debugging-on-cisco-nexus/


To enable debugging on a Nexus you need to specify an output filename before beginning collection.


For example:

 debug logfile ospf_debug

Then run a debug command to activate.

To confirm it's running do the following and confirm output location:

BP-LB2M2-MNC-01# sh debug
Output forwarded to file ospf_debug (size: 4194304 bytes)

IP QOS MGR Debug Level:
Set to Minor(1) 

L2RIB Enabled Debugs:
 default for new sessions logging level: 0

debug ip ospf adjacency
debug ip ospf all
debug ip ospf hello
debug ip ospf packets
debug ipv6 nd Vlan7


To view the output:

BP-LB2M2-MNC-01# sh debug logfile ospf_debug | last 50


