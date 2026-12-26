# Sonelgaz Enterprise Network Lab (CCNA 200-301)

A two-site network built in Cisco Packet Tracer, connecting an Algiers HQ to an Oran branch. It is a review lab covering Days 1–29 of Jeremy's IT Lab, with OSPF as the only routing protocol. This is a practice scenario and does not describe Sonelgaz’s real network.

## Topology

- **Algiers HQ:** 2 × 2911 routers (ALG-R1, ALG-R2), 2 × 2960 switches (ALG-SW1, ALG-SW2), 3 PCs, 1 server
- **Oran branch:** 1 × 3560 multilayer switch (ORN-MLS1), 2 PCs

## Technologies

- VLSM addressing
- VLANs, 802.1Q trunks, router-on-a-stick and SVIs
- LACP EtherChannel
- DTP disabled, VTP transparent mode
- HSRP (ALG-R1 active, ALG-R2 standby)
- Single-area OSPF (area 0)

## VLANs and subnets

| VLAN | Name | Subnet | Gateway |
|---|---|---|---|
| 10 | FIN | 10.16.10.0/25 | 10.16.10.1 |
| 20 | IT-OPS | 10.16.20.0/26 | 10.16.20.1 |
| 30 | SERVERS | 10.16.30.0/27 | 10.16.30.1 |
| 40 | SALES | 10.16.40.0/26 | 10.16.40.1 |
| 50 | OPS | 10.16.50.0/27 | 10.16.50.1 |
| 99 | NATIVE-MGMT | 10.16.99.0/28 | none |

## Transit links

| Link | Subnet |
|---|---|
| ALG-R1 to ALG-R2 | 10.16.255.0/30 |
| ALG-R1 to ORN-MLS1 | 10.16.255.4/30 |
| ALG-R2 to ORN-MLS1 | 10.16.255.8/30 |

## How to use

Open `sonelgaz-ccna-lab.pkt` in Cisco Packet Tracer.

Passwords and login banners are not configured.

## Useful verification commands

```
show vlan brief
show etherchannel summary
show interfaces trunk
show ip ospf neighbor
show ip route ospf
show standby brief
```
