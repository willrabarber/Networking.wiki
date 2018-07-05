http://www.cisco.com/c/en/us/td/docs/switches/datacenter/nexus5000/sw/system_management/502_n1_1/b_Cisco_n5k_system_mgmt_cg_rel_502_n1_1/Cisco_n5k_system_mgmt_cg_rel_502_n1_1_chapter4.html#concept_FFC76A2BAB984563AE2E362A9BA17390


This to add the first FEX to SAS 5

feature fex

fex 101
  pinning max-links 1
  description "BP-L08DC-SAS-101-05"

interface Ethernet1/4
  fex associate 101

interface Ethernet2/4
  fex associate 101


interface port-channel101
  description BP-L08DC-SAS-101-05 (FEX)
  switchport mode fex-fabric
  fex associate 101

fex 102
  pinning max-links 1
  description "BP-L08DC-SAS-102-05"
 


interface Ethernet1/5
 description BP-L08DC-SAS-102-05 (FEX)
  channel-group 102

interface Ethernet2/5
 description BP-L08DC-SAS-102-05 (FEX)
   channel-group 102

interface port-channel102
  description BP-L08DC-SAS-102-05 (FEX)
  switchport mode fex-fabric
  fex associate 102
 no shut