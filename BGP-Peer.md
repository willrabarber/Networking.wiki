# BGP Peer Customisation

## Peer Description

Peer descriptions can make it easier to identify the peer quickly to reduce troubleshooting time.

### External Peer

This allows for a description of the external BGP peer to be configured.

`set protocols bgp group external-peer neighbor 12.12.12.1 description Peer_With__Router1_AS_2`

### Internal Peer

This allows a description of the internal BGP peer to be configured.

`set protocols bgp group internal-peer neighbor 4.4.4.4 description Peer_With_Route_Reflector_Router4`

## Soft Reconfiguration

This allows for BGP routing tables to be refreshed without the clearing of the session, this is important as it reduces the impact on the network.  Hard resets clears the cache.

### Types
`all` - Soft resets all peers

`as number` - Soft resets all peers int he specified AS

`instance _instance name_` - Resets all peers in the instance specified

`logical system _logical system name_` 

`malformed route` - removes all malformed routes

`malformed route _neighbor_` - removes all malformed routes from a specified neighbour

`neighbor _ip address_` - `clear bgp neighbor 12.12.12.2` - resets a specified neighbour, uptime reset and routes refreshed.

`soft` = reapplies any 

`soft-inbound` - eg `clear bgp neighbor 12.12.12.2 soft-inbound` - Refreshes routes, but keeps uptime

`soft minimum igp` - Resets outbound when igp is reset

## Send Community

Can be used for route filtering, distribution and policies.

Check to see if there are any communities

`show route protocol bgp 1.1.1.1 detail`

### Configure a community

```
configure
set policy-options community external members 1:200
```

### Importing

```
set policy-options policy-statement bgp-import from protocol bgp neighbor 12.12.12.1
set policy-options policy-statement bgp-import then community add external
set policy-options policy-statement bgp-import then accept

set protocols bgp group external-peer import bgp-import
```


## Out Delay Timer

### Check status

`show bgp group detail` - This will show the delay timeout of the neighbors

### Configuring

`set protocols bgp group internal-peer out-delay 10` - Sets delay before advertising out routes, default timer is set to 0

### Allowing

`et policy-options policy-statement bgp-export term 2 then accept` - Sets receiving to be allowed

## Peer Default Route

Check if it is configured

`show route protocol bgp 0.0.0.0`

### Configuring Export

This sets a policy statement called `export-default` to export a defualt route

```
set policy-options policy-statement export-default from route-filter 0.0.0.0/0 exact
set policy-options policy-statement export-default then accept
```

### Assigning default route to policy

This is needed to assign a default route to the policy

```
set routing-options generate route 0.0.0.0/0 policy export-default
```

### Assigning export to neighbor

This assigns the specified peer to receive the route

```
set protocols bgp group external-peer neighbor 12.12.12.1 export export-default
```

## Neighbor Deactivate

Can be used to take a peering offline, allowing for maintenance etc.

### Deactivate

This will deactivate the external peer.

`deactivate protocols bgp group external-peer neighbor 12.12.12.1`

This does not remove any configuration, so allows for it to be readded swiftly.

Can be monitored using `show bgp summary`.

## Neighbor Activate

Activates a deactivated neighbour configuration.

### Activate

This will reverse the deactivation

`activate protocols bgp group external-peer neighbor 12.12.12.1`