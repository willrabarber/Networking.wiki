## Set Router ID

```configure 
set routing-options
router-id 22.22.22.22
commit and-quit
```

##  Show Commands

```show route protocol bgp``` - Shows route prefixes received

```show route``` - shows routes known
```show bgp summary``` - Shows BGP Peers

## BGP Prefixes

### Export the loopback address or other specified address

```set policy-options policy-statement bgp-export term 1 from route-filter x.x.x.x/32 exact```
```set policy-options policy-statement bgp-export term 1 then accept```

```set protocols bgp group external-peer export bgp-export```

### Export all roues in routing table

set policy-options policy-statement bgp-export term 1 then accept

## Debugging options

set protocols bgp traceoptions file *.txt - sends output to text file