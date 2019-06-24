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