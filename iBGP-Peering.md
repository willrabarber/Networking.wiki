# iBGP Peering

```configure
set protocols bgp group internal-peer type internal
set protocols bgp group internal-peer local-address 2.2.2.2
set protocols bgp group internal-peer peer-as 1
set protocols bgp group internal-peer neighbor 3.3.3.3
set protocols bgp group internal-peer local-as 1
commit and-quit
```