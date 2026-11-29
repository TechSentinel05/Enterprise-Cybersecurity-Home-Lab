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

Pending configuration.

## Connectivity Testing

Pending testing.

## Troubleshooting

To be documented during implementation.

## Lessons Learned

To be documented upon completion.
