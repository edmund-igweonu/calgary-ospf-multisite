# Calgary Multi-Site OSPF Enterprise Network Lab
**Platform:** Cisco Packet Tracer 8.2+
**Date:** June 2026

---

## Overview
A production-grade multi-site enterprise WAN built and verified in Cisco Packet Tracer.
Four locations connected via OSPF multi-area routing — a downtown Calgary HQ, two branch
offices, and a dedicated data centre. Designed to demonstrate enterprise and service provider
networking skills relevant to Calgary employers across Oil & Gas, Telecom, MSP, and
Enterprise IT sectors.

---

## Topology
internet (simulated)
|
WAN-R1 (Area 0 backbone)
/    |    
HQ   BR1   BR2
Area1 Area2 Area3
|
DC (Area 4) --- direct link --- HQ

| Site | Router | Core Switch | Access Switches |
|------|--------|-------------|-----------------|
| HQ Downtown | HQ-CORE-R1 | HQ-SW-CORE | ACC-SW1, SW2, SW3 |
| Branch 1 South | BRANCH1-R1 | BR1-SW-CORE | BR1-ACC-SW1 |
| Branch 2 North | BRANCH2-R1 | BR2-SW-CORE | BR2-ACC-SW1 |
| Data Centre | DATACENTER-R1 | DC-SW-CORE | DC-ACC-SW |

---

## Skills Demonstrated
- OSPF multi-area design with proper ABR and backbone configuration
- Stub areas at both branches reducing LSA overhead
- Serial HDLC WAN links simulating oil and gas remote site connectivity
- Ethernet WAN link to Branch 2
- Direct dedicated gigabit link between HQ and DC for low-cost path
- Inter-VLAN routing via Layer 3 SVIs across 11 VLANs
- Centralised DHCP server in DC with ip helper-address relay across all sites
- Wireless LAN with WPA2-PSK authentication
- SSH management on all devices
- PortFast and BPDU Guard on all access ports
- Rapid PVST spanning tree

---

## OSPF Area Design

| Area | Role | Devices |
|------|------|---------|
| Area 0 | Backbone | HQ-CORE-R1, WAN-R1, DATACENTER-R1 |
| Area 1 | HQ Internal | HQ-SW-CORE |
| Area 2 | Branch 1 (Stub) | BRANCH1-R1, BR1-SW-CORE |
| Area 3 | Branch 2 (Stub) | BRANCH2-R1, BR2-SW-CORE |
| Area 4 | Data Centre | DATACENTER-R1, DC-SW-CORE |

---

## VLAN Design

| VLAN | Name | Subnet | Site |
|------|------|--------|------|
| 10 | HQ-Finance | 10.10.10.0/24 | HQ |
| 20 | HQ-IT-Operations | 10.10.20.0/24 | HQ |
| 30 | HQ-HR-Admin | 10.10.30.0/24 | HQ |
| 40 | HQ-Executive | 10.10.40.0/24 | HQ |
| 50 | HQ-Corp-Wireless | 10.10.50.0/24 | HQ |
| 60 | HQ-Guest-Wireless | 192.168.60.0/24 | HQ |
| 70 | BR1-General-Staff | 10.20.10.0/24 | Branch 1 |
| 80 | BR1-Management | 10.20.20.0/24 | Branch 1 |
| 90 | BR2-General-Staff | 10.30.10.0/24 | Branch 2 |
| 91 | BR2-Ops | 10.30.20.0/24 | Branch 2 |
| 100 | OOB-Management | 10.10.100.0/24 | All sites |
| 110 | DC-Servers | 10.40.10.0/24 | Data Centre |
| 120 | DC-Storage | 10.40.20.0/24 | Data Centre |
| 130 | DC-Backup | 10.40.30.0/24 | Data Centre |

---

## IP Addressing Summary

| Link | Device A | IP | Device B | IP |
|------|----------|----|----------|----|
| HQ WAN | HQ-CORE-R1 Se0/0/0 | 172.16.0.1 | WAN-R1 Se0/0/0 | 172.16.0.2 |
| BR1 WAN | WAN-R1 Se0/0/1 | 172.16.1.1 | BRANCH1-R1 Se0/0/0 | 172.16.1.2 |
| BR2 WAN | WAN-R1 Gi0/0 | 172.16.2.1 | BRANCH2-R1 Gi0/0 | 172.16.2.2 |
| HQ-DC | HQ-CORE-R1 Gi0/2 | 10.0.1.1 | DATACENTER-R1 Gi0/0 | 10.0.1.2 |
| HQ LAN | HQ-CORE-R1 Gi0/0 | 10.0.0.1 | HQ-SW-CORE Gi0/1 | 10.0.0.2 |
| BR1 LAN | BRANCH1-R1 Gi0/0 | 10.20.0.1 | BR1-SW-CORE Gi0/1 | 10.20.0.2 |
| BR2 LAN | BRANCH2-R1 Gi0/1 | 10.30.0.1 | BR2-SW-CORE Gi0/1 | 10.30.0.2 |
| DC LAN | DATACENTER-R1 Gi0/1 | 10.40.0.1 | DC-SW-CORE Gi0/1 | 10.40.0.2 |

---

## Packet Tracer Requirements
- Cisco Packet Tracer 8.2 or higher
- HWIC-2T module required on HQ-CORE-R1, WAN-R1, and BRANCH1-R1 for serial ports
- All routers: Cisco 2911
- All Layer 3 switches: Cisco 3560-24PS
- All Layer 2 switches: Cisco 2960-24TT

---

## Verification Results

| Test | Command | Result |
|------|---------|--------|
| OSPF neighbors WAN-R1 | show ip ospf neighbor | PASS |
| OSPF neighbors HQ-CORE-R1 | show ip ospf neighbor | PASS |
| OSPF routing table | show ip route ospf | PASS |
| Stub area default route | show ip route on BRANCH1-R1 | PASS |
| VLAN verification | show vlan brief | PASS |
| Trunk verification | show interfaces trunk | PASS |
| HQ DHCP | PC Desktop IP Configuration | PASS |
| Branch DHCP | PC Desktop IP Configuration | PASS |
| Wireless DHCP | Laptop Desktop IP Configuration | PASS |
| Cross-site pings | ping across all 4 sites | PASS |