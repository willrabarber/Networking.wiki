When changing the port from a 40GB to 4x10GB ports need to be configured in 3s.  The module will then need to be power cycled.

Showing the interfaces shows whether they are configured as 40GB or 4x10GB

BP-L08DC-SAS-15# sh int statu

--------------------------------------------------------------------------------
Port          Name               Status    Vlan      Duplex  Speed   Type
--------------------------------------------------------------------------------
Eth1/1        BP-L08DC-SAS-16    connected f-path    full    40G     QSFP-40G-SR
Eth1/2        BP-L08DC-DSW-01    connected f-path    full    40G     QSFP-40G-SR
Eth1/3        BP-L08DC-DSW-02    connected f-path    full    40G     QSFP-40G-SR
Eth1/4        BP-L08DC-SAS-101-1 connected 1         full    40G     QSFP-40G-SR
Eth1/5        --                 sfpAbsent 1         half    40G     --         
Eth1/6        --                 sfpAbsent 1         half    40G     --         
Eth1/7        --                 sfpAbsent 1         half    40G     --         
Eth1/8        --                 sfpAbsent 1         half    40G     --         
Eth1/9        --                 sfpAbsent 1         half    40G     --         
Eth1/10/1     lif-txstore-01-SAN connected 290       full    10G     QSFP-40G-SR
Eth1/10/2     lif-txstore-02-SAN connected 290       full    10G     QSFP-40G-SR
Eth1/10/3     lif-txstore-03-SAN connected 290       full    10G     QSFP-40G-SR
Eth1/10/4     lif-txstore-04-SAN connected 290       full    10G     QSFP-40G-SR
Eth1/11/1     --                 sfpAbsent 1         full    10G     --         
Eth1/11/2     --                 sfpAbsent 1         full    10G     --         
Eth1/11/3     --                 sfpAbsent 1         full    10G     --         
Eth1/11/4     --                 sfpAbsent 1         full    10G     --         
Eth1/12/1     --                 sfpAbsent 1         full    10G     --         
Eth1/12/2     --                 sfpAbsent 1         full    10G     --         
Eth1/12/3     --                 sfpAbsent 1         full    10G     --         
Eth1/12/4     --                 sfpAbsent 1         full    10G     --         

As can be seen port 10-12 have been confi



Steps below:

	Command 	Purpose 
Step 1	configure terminal	Enters global configuration mode.
	  Example: SAS-XX# config t
	 SAS-XX(config)# 
Step 2	interface breakout slot slot-number port port-range map 10g-4x	Enables you to configure the linecard expansion module in 10g mode.
	Example: 
	SAS-XX(config)# interface breakout slot 2 port 1-3 map 10g-4x 
Step 3	power off module module	Enables you to power off the module.
	Example: 
	SAS-XX(config)# poweroff module 2 
Step 4	no power off module module	Enables you to return power to the module.
	Example:
	SAS-XX(config)# no poweroff module 2 
Step 5	(Optional) Show interface brief	(Optional) Displays brief information about the interface.
	Example: 
	SAS-XX# show interface brief | incl Eth2   

From <http://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus5000/sw/operations/interfaces/602_n1_1/N5K_Interfaces_Ops_Guide/n5k_qsfp-_portsoperations.html> 
