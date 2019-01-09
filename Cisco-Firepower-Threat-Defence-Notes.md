# These are some notes on useful commands and troubleshooting steps.
## CLI Commands

| Task | Shell | Command |
|------|-------|---------|
| Change to ASA/console shell from 'Firepower-module' shell | Linux | connect ftd |
| Change to bash/root shell | Linux | expert |
| Change to lina shell | FTD | system support diagnostic-cli |
| Show configured IP addresses | FTD | show ip |
| Show configured managers | FTD | show managers |
| Show configured configured cccess control plicy | FTD | show access-control-config |
| Packet tracer - simulates packet processing | FTD | packet-tracer input [interface] icmp [src] [dst] |
| Show VPN summary | FTD | show vpn-sessiondb |
| Show IKE SAa | FTD | show crypto [isakmp|ikev1|ikev2] sa
| Show IPsec SAs | FTD | show crypto ipsec sa |
| Change the hostname | FTD | configure network hostname [hostname] |
| Change the management IP address, requires reboot | FTD | configure network ipv4 manual [ip_address] [mask] [gateway] |
| Show connections for a host | FTD | show conn address [ip_address] |
| View configuration | Lina | show running-config |
| Save the configuration | Lina | write |
| Clear connections for a VPN peer | Lina | clear crypto sa peer [ip_address] |

## Advanced Troubleshooting in FMC

There are several useful features available in FMC for troubleshooting on a FTD device. They are all accessed through Devices

Go to Devices > Device Management > Select FTD Troubleshoot for FTD > Select Advanced Troubleshooting

Threat Defence CLI - Can be used to run CLI commands from FMC, limited to 'ping', 'show' and 'traceroute'. Only the FTD shell commands are available.

Packet Tracer - simulates packet processing, available in CLI too but the GUI allows you to use the tree view

Capture w/Trace - Used to capture packets. Captured packets can been reviewed in the FMC or downloaded for use in other applications such as WireShark