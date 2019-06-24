```
configure
set policy-options policy-statement bgp-export term 1 from protocol bgp
set policy-options policy-statement bgp-export term 1 then accept

set protocol bgp group internal-peer export bgp-export	
set policy-options policy-statement bgp-export term 1 then next-hop self
```