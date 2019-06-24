# BGP Monitoring & Maintaining

## Baseline Show Commands

`show bgp summary` - Shows summary

`show bgp neighbor` - Shows information for all neighbours.

`show bgp neighbor 4.4.4.4` - Shows specific neighbour

`show route protocol bgp` - Shows BGP Routes

`show route protocol bgp 1.1.1.1` - Shows route from specific neighbour

## Monitoring and Debugging

This flags changes of state and outputs them to a debug file

```
set protocols bgp traceoptions flag state
set protocols bgp traceoptions file bgp-debug.txt
```

`monitor file bgp-debug.txt` allows you to see changes in the file, which in this case are state changes in BGP.

## Redistributing Static Routes

### Configuring Route

Set a route for 44.44.44.0/24 to go to 24.24.24.4

`set routing-options static route 44.44.44.0/24 next-hop 24.24.24.4` 

Check that static routes exist

`show route protocol static`

### Redistribution Policy

This creates a policy statement to redistribute a static route from the static routing table, then accept the route to be redistributed

```
set policy-options policy-statement redistribute-static term static from protocol static
set policy-options policy-statement redistribute-static term static then accept
```

To redistribute the route to external peers, export the policy statement defined above

`set protocols bgp group external-peer export redistribute-static`

## Conditional Aggregate Route

Confirm current routes `show route protocol bgp`

### Source

```
set routing-options static route 4.4.4.0/24 next-hop 34.34.34.3

set policy-options policy-statement bgp-export term 1 then accept
set protocols bgp group internal-peer export bgp-export 
```

### Receiver

```
set policy-options policy-statement bgp-export term 1 from route-filter 4.4.4.0/24 orlonger
set policy-options policy-statement bgp-export term 1 then accept
```