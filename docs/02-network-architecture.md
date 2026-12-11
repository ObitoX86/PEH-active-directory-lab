# Network Architecture

[Home](../README.md) · [Lab overview](01-lab-overview.md) · [Evidence](../evidence/INDEX.md)

## Final baseline configuration

```mermaid
flowchart TD
  LAN["PEH-AD-Isolated · 192.168.158.0/24"]
  LAN --- DC["HYDRA-DC · .128 · DNS / AD"]
  LAN --- S["SPIDERMAN · .129"]
  LAN --- P["THEPUNISHER · .130"]
  LAN --- K["Kali · .131"]
```

All four adapters were user-confirmed on the private LAN segment. Windows client DNS points to the domain controller. Static IPv4 configuration has no default gateway; the domain controller uses loopback DNS.

## Validation

| Check | Observed result |
| --- | --- |
| Domain membership | Both Windows clients report membership |
| Kali to DC | ICMP 4/4 successful |
| Both clients to DC | TCP 389 reachable |
| DNS A / LDAP SRV | Resolution successful |
| Windows DC Locator | Successful |
| Kali IPv4 / IPv6 routes | Local routes only; no default route |
| External IPv4 route lookup | Network unreachable |
| SPIDERMAN secure channel | False; unresolved |

![AD DNS service discovery](../evidence/2026-11-20_37-spiderman-isolated-dns-srv.png)

![Kali external route check](../evidence/2026-11-20_40-kali-no-external-ipv4-route.png)

These checks support local containment but do not prove every hypervisor boundary or authenticated AD operation. See [issue #1](https://github.com/ObitoX86/PEH-active-directory-lab/issues/1) for the secure-channel diagnostic.

[Detailed configuration, commands and historical migration record](https://github.com/ObitoX86/PEH-active-directory-lab/blob/974e2dcc3a4b9991b9322e898be95df1494ec62e/docs/02-network-architecture.md)
