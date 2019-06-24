# iBGP Peering
## Check BGP before starting

```sh bgp summary```

## Configuring an iBGP Peer

```configure
set protocols bgp group internal-peer type internal
set protocols bgp group internal-peer local-address 2.2.2.2
set protocols bgp group internal-peer peer-as 1
set protocols bgp group internal-peer neighbor 3.3.3.3
set protocols bgp group internal-peer local-as 1
commit and-quit
```

Local and neighbour addresses set at loopback address, but can be set as any address on the router.

## Full Mesh

'''configure
set routing-options autonomous-system 1
set protocols bgp group internal-peer type internal
set protocols bgp group internal-peer local-address 2.2.2.2
set protocols bgp group internal-peer neighbor 3.3.3.3
set protocols bgp group internal-peer neighbor 4.4.4.4
set protocols bgp group internal-peer neighbor 5.5.5.5
set protocols bgp group internal-peer neighbor 6.6.6.6
commit and-quit
'''
