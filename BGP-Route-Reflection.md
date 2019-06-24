# BGP Route Reflector

Reduces the complexity of having a full mesh for iBGP, only route reflector needs to know about all peers (they just need to know of the route reflector).  They can readvertise routes learnt from BGP peers to other BGP peers.

## Configuring Reflector

Configuration on routers.

```
configure
set protocols bgp group internal-peer type internal
set protocols bgp group internal-peer local-address 2.2.2.2
set protocols bgp group internal-peer peer-as 1
set protocols bgp group internal-peer neighbor 4.4.4.4
commit and-quit
```

### Setting the internal Cluster point

```
set protocols bgp group internal-peer cluster 4.4.4.4
commit and-quit
```


### Check whether it is working

```
show bgp neighbor
```