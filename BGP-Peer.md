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

## Send Community

## Out Delay Timer

## Neighbor Deactivate

## Neighbor Activate
