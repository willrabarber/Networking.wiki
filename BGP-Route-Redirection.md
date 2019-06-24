# BGP Route Redirection

This can only be configured on multi-hop BGP Peers.

Do not use for a route reflector if using route-reflector clients.

## Configure Export

Configure a policy to export BGP Routes

```
configure
set policy-options policy-statement bgp-export term 1 from protocol bgp
set policy-options policy-statement bgp-export term 1 then accept
```

## Set next-hop self

This then adds itself as the next-hop on exported routes it advertises.

```
set protocol bgp group internal-peer export bgp-export	
set policy-options policy-statement bgp-export term 1 then next-hop self
```