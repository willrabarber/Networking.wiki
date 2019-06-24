## Set Router ID

```
configure 
set routing-options
router-id 22.22.22.22
commit and-quit
```

##  Show Commands

```show route protocol bgp``` - Shows route prefixes received

```show route``` - shows routes known

```show bgp summary``` - Shows BGP Peers

```show route receive-protocol bgp 6.6.6.6``` - shows reoutes learnt from peer specified

`show route receive-protocol bgp 6.6.6.6` - Show routes received through BGP from specified peer

## Resetting connections

### Specific Peering

To clear a specific peering, use the following command.  The IP address is that of the peer.  This resets the connection to Idle state.

With peers already within a neighbor relationship this will cause the peering to drop and then reform.

```
clear bgp neighbor 12.12.12.2
```

### Clear ALL Peerings

To reset BGP connections (BEWARE !!!  DANGEROUS !!!)

```
clear bgp neighbor
```

### Soft reset

Using the key word `soft` reset the import and export settings, without resetting the status to idle.


## BGP Prefixes

### Export the loopback address or other specified address

```set policy-options policy-statement bgp-export term 1 from route-filter x.x.x.x/32 exact```
```set policy-options policy-statement bgp-export term 1 then accept```

```set protocols bgp group external-peer export bgp-export```

### Export all routes in routing table

set policy-options policy-statement bgp-export term 1 then accept

## Debugging options

set protocols bgp traceoptions file *.txt - sends output to text file