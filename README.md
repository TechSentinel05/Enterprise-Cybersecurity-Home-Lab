# Enterprise-Cybersecurity-Home-Lab
Simulated enterprise network focused on network engineering, firewall administration, Linux hardening, vulnerability assessment, and security monitoring.

## Project Status

**In progress.** I'm building a segmented cybersecurity home lab in VirtualBox using pfSense to manage three isolated networks: a simulated external network, a DMZ, and an internal LAN.

### Configured and Verified

- Configured static IPv4 addresses on the pfSense WAN, LAN, and DMZ interfaces.
- Verified LAN connectivity from Kali Linux to pfSense using ICMP and captured the ARP exchange with `tcpdump`.
- Configured the pfSense DNS Resolver and verified internal hostname resolution from Kali Linux with `dig`.
- Created an encrypted pfSense configuration backup and verified its SHA-256 checksum matched after transferring it from Linux to Windows.

### Next Steps

- Configure Ubuntu Server on the internal LAN and move Kali Linux to the simulated external network.
- Implement and test firewall rules between network segments.
- Test backup and snapshot recovery.

## Network Architecture

The proposed laboratory architecture consists of three isolated network segments managed by a centralized pfSense firewall.

<p align="center">
  <img src="network-architecture/topology.png" width="500" alt="Enterprise Network Topology">
</p>

## Project Documentation

1. [Network Architecture](network-architecture/)
2. [pfSense Configuration](pfsense/)
3. [Ubuntu Server](ubuntu-server/)
4. [Penetration Testing](penetration-testing/)
5. [Security Monitoring](security-monitoring/)
6. [Screenshots](screenshots/)
7. [Scripts](scripts/)
8. [Security Reports](reports/)
