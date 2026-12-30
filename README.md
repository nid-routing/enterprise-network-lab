# Enterprise Network Lab

Cisco Packet Tracer lab designed, configured and verified end to end.

![Enterprise Network Lab topology](topology.png)

## Topology
- 3-router OSPF Area 0 core
- 4 switches in a line
- 8 PCs, 2 per VLAN
- Server network: `192.168.1.0/24`

## Configured
- VLANs: 10 HR, 20 IT, 30 Marketing, 40 Guest
- 802.1Q trunking with native VLAN 99
- Router-on-a-stick inter-VLAN routing
- DHCP pools per VLAN
- OSPF Area 0 with `/30` router-to-router links
- ACLs:
  - Guest isolated from HR, IT and Marketing
  - Marketing blocked from IT

## Verification
Ping tests confirmed:
- Allowed inter-VLAN traffic passes
- Guest to HR fails, Guest to server passes
- Marketing to IT fails, Marketing to HR passes
- HR to IT passes

## Skills shown
VLANs, trunking, ROAS, DHCP, OSPF, ACLs, IP addressing, troubleshooting and verification.
