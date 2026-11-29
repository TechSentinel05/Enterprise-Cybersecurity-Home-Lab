# Network IP Addressing

## Objective

Design a segmented enterprise network using pfSense and VirtualBox.

## Proposed Network Segments

| Network | Subnet | Purpose |
|---|---|---|
| WAN | 192.168.10.0/24 | External testing network |
| DMZ | 192.168.20.0/24 | Vulnerable server environment |
| LAN | 192.168.30.0/24 | Protected internal infrastructure |

## Proposed Device Assignments

| Device | IP Address |
|---|---|
| Kali Linux | 192.168.10.10 |
| pfSense WAN | 192.168.10.1 |
| pfSense OPT1 | 192.168.20.1 |
| pfSense LAN | 192.168.30.1 |
| Metasploitable 2 | 192.168.20.10 |
| Ubuntu Server | 192.168.30.10 |

## Design Rationale

Network segmentation separates devices into different security zones and allows pfSense to control communication between them.

## Implementation Status

Pending configuration and connectivity verification.
