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


## Connectivity Testing

Pending testing.

## Troubleshooting

During installation, pfSense rebooted into the installation media instead of the installed operating system.

This issue was resolved by removing the installation ISO from the virtual optical drive and prioritizing the virtual hard disk in the boot order.


## Lessons Learned

To be documented upon completion.
