# pfSense Interface Configuration

## Objective

Configure pfSense as the central firewall and router responsible for controlling communication between three isolated network segments.

## Proposed Interface Assignments

| Interface | VirtualBox Network | IP Address | Subnet Mask |
|---|---|---|---|
| WAN | EXTERNAL | 192.168.10.1 | 255.255.255.0 |
| LAN | INTERNAL | 192.168.30.1 | 255.255.255.0 |
| OPT1 | DMZ | 192.168.20.1 | 255.255.255.0 |

## Configuration Objectives

- Establish three independent network segments.
- Configure static interface addresses.
- Implement routing between authorized networks.
- Restrict unauthorized inter-network communication.
- Enable firewall logging.

## Implementation

pfSense CE 2.9.2 was successfully installed in Oracle VirtualBox.

Three dedicated network interfaces were assigned and configured with static IPv4 addresses.

| Interface | Adapter | IPv4 Address |
|---|---|---|
| WAN | em0 | 192.168.10.1/24 |
| LAN | em1 | 192.168.30.1/24 |
| OPT1 (DMZ) | em2 | 192.168.20.1/24 |

VLAN tagging was not required because network segmentation is designed around separate VirtualBox internal networks.

### Configuration Evidence

![pfSense Interface Configuration](../screenshots/pfsense-interface-configuration.png)

*Figure 1: pfSense console displaying the three configured network interfaces and their static IPv4 addresses.*

### Temporary Management Configuration

During initial deployment, Kali Linux was temporarily
assigned to the INTERNAL network (192.168.30.0/24)
to facilitate pfSense administration, configuration,
and connectivity validation.

Once an internal management host is established,
Kali Linux will be migrated to the EXTERNAL network
(192.168.10.0/24) to serve as a simulated external
penetration-testing workstation.

All pfSense interface addresses will remain unchanged
throughout this transition. This temporary placement
represents the initial deployment phase rather than
the intended final network architecture.

### DMZ Interface Configuration

The OPT1 interface was renamed to DMZ to establish
a clearly identified security zone for vulnerable
systems and simulated externally accessible services.

The existing static IPv4 address of 192.168.20.1/24
was preserved to maintain consistency with the
original network architecture.

Firewall policy enforcement and DMZ connectivity
validation will be performed following endpoint
deployment.

![DMZ Configuration](../screenshots/pfsense-dmz-interface-configuration.png)


## Connectivity Testing

Connectivity between Kali Linux and the pfSense LAN
interface was successfully established.

| Parameter | Result |
|---|---|
| Source IP | 192.168.30.10 |
| Destination IP | 192.168.30.1 |
| Protocol | ICMP |
| Packets transmitted | 4 |
| Packets received | 4 |
| Packet loss | 0% |
| Average latency | 1.112 ms |
| ARP resolution | Successful |

![LAN Connectivity](../screenshots/kali-lan-connectivity-success.png)

*Figure 2: Successful ICMP connectivity between Kali Linux and pfSense.*

![ARP Capture](../screenshots/pfsense-arp-capture-success.png)

*Figure 3: Successful ARP request and reply exchange captured using tcpdump on pfSense.*

## Troubleshooting

During installation, pfSense rebooted into the installation media instead of the installed operating system.

This issue was resolved by removing the installation ISO from the virtual optical drive and prioritizing the virtual hard disk in the boot order.

### NetworkManager Configuration Conflict

During connectivity testing, Kali Linux failed to
communicate with the pfSense LAN interface.

Diagnostic commands revealed incomplete ARP resolution
and an IPv4 configuration that reverted to its
previous address.

The issue was resolved by modifying the persistent
NetworkManager connection profile using nmcli and
reactivating the connection.

Subsequent testing confirmed successful ARP resolution
and ICMP connectivity with zero packet loss.

## Lessons Learned

To be documented upon completion.
