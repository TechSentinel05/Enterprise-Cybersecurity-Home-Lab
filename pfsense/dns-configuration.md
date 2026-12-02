# DNS Configuration

## Objective

Implement an internal DNS service while minimizing
unnecessary exposure to untrusted network segments.

## Implementation

The pfSense Unbound DNS Resolver was configured
to provide internal hostname resolution.

| Parameter | Configuration |
|---|---|
| Hostname | FW01 |
| Domain | enterprise.home.arpa |
| DNS port | 53 |
| Listening interfaces | LAN, Localhost |
| DNSSEC | Enabled |
| Query forwarding | Disabled |

![DNS Interfaces](../screenshots/pfsense-dns-resolver-interfaces.png)

![DNS Settings](../screenshots/pfsense-dns-resolver-settings.png)

## Security Considerations

DNS listening interfaces were restricted to LAN
and Localhost to reduce unnecessary service exposure
to the WAN and DMZ networks.

## Validation

Internal DNS resolution was tested from Kali Linux
using the following command:

`dig @192.168.30.1 fw01.enterprise.home.arpa`

| Parameter | Result |
|---|---|
| Response status | NOERROR |
| Resolved address | 192.168.30.1 |
| Record type | A |
| TTL | 3600 seconds |
| Query time | 0 ms |
| Transport | UDP |
| Internal resolution | PASS |

![DNS Validation](../screenshots/kali-internal-dns-validation.png)

## Limitations

External DNS resolution and WAN/DMZ access
restrictions have not yet been validated.

## Lessons Learned

- Recursive DNS resolution using Unbound.
- Service exposure reduction through interface binding.
- DNS record validation using dig.
- Interpretation of DNS response codes and header flags.
