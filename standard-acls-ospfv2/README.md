# Standard ACLs & Single-Area OSPFv2 (Cisco Packet Tracer)

A CCNA 200-301 practice lab: three routers running OSPFv2 in Area 0, with standard ACLs protecting two servers.

![Topology](images/topology.png)

## Topics
- Single-area OSPFv2 (router IDs, wildcard masks, passive interfaces)
- Standard numbered and named ACLs
- ACL placement, implicit deny and sequence-number editing

## Equipment
3x Cisco 2911, 5x Cisco 2960, 5x PCs, 2x servers

## Addressing
| Device | Interface | Address |
|---|---|---|
| R1 | G0/0, G0/1, G0/2 | 10.0.12.1/30, 192.168.10.1/24, 192.168.20.1/24 |
| R2 | G0/0, G0/1, G0/2 | 10.0.12.2/30, 10.0.23.1/30, 172.16.10.1/24 |
| R3 | G0/0, G0/1, G0/2 | 10.0.23.2/30, 10.10.1.1/24, 10.10.2.1/24 |
| R1, R2, R3 | Lo0 | 1.1.1.1/32, 2.2.2.2/32, 3.3.3.3/32 |
| PC-ADMIN, PC-HR | NIC | 192.168.10.10, 192.168.10.20 |
| PC-GUEST, PC-DEV | NIC | 192.168.20.10, 192.168.20.20 |
| MGMT-PC | NIC | 172.16.10.10 |
| FILE-SRV, WEB-SRV | NIC | 10.10.1.100, 10.10.2.100 |

## Security policy
- **File server LAN (ACL 10):** only PC-ADMIN and MGMT-PC are allowed.
- **Web server LAN (PROTECT_WEB):** 192.168.20.0/24 is blocked except PC-DEV; all other sources are allowed.

## Expected test results (ping)
| Source | Destination | Expected |
|---|---|---|
| PC-ADMIN | FILE-SRV | Pass |
| PC-HR | FILE-SRV | Fail |
| MGMT-PC | FILE-SRV | Pass |
| PC-GUEST | FILE-SRV | Fail |
| PC-GUEST | WEB-SRV | Fail |
| PC-DEV | WEB-SRV | Pass |
| PC-ADMIN | WEB-SRV | Pass |

## Verification commands
```
show ip ospf neighbor
show ip route ospf
show access-lists
show ip interface g0/1
show ip interface g0/2
```

## Files
- `acls-ospf.pkt`: Packet Tracer project
- `configs/`: router running configs
