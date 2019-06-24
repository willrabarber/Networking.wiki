# BGP Route Reflector

Reduces the complexity of having a full mesh for iBGP, only route reflector needs to know about all peers (they just need to know of the route reflector).  They can readvertise routes learnt from BGP peers to other BGP peers.

## Configuring Reflector

Configuration on routers.

On most routers there is a normal configuration to tell the router about the peering with the reflector (in this case 4.4.4.4).

```
configure
set protocols bgp group internal-peer type internal
set protocols bgp group internal-peer local-address 2.2.2.2
set protocols bgp group internal-peer peer-as 1
set protocols bgp group internal-peer neighbor 4.4.4.4
commit and-quit
```

### Setting the internal Cluster point

The configuration of the route reflector starts normally, but has a peering with all the members of the AS.

```
configure
set protocols bgp group internal-peer type internal
set protocols bgp group internal-peer local-address 4.4.4.4
set protocols bgp group internal-peer peer-as 1
set protocols bgp group internal-peer neighbor 2.2.2.2
set protocols bgp group internal-peer neighbor 3.3.3.3
set protocols bgp group internal-peer neighbor 5.5.5.5
set protocols bgp group internal-peer neighbor 6.6.6.6
```

The router than needs to be set up as the reflector using the `` cluster `` command.

```
set protocols bgp group internal-peer cluster 4.4.4.4
commit and-quit
```


### Check whether it is working

```
show bgp neighbor
```