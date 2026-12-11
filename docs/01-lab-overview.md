# Lab Overview

[Home](../README.md) · [Network architecture](02-network-architecture.md) · [Evidence](../evidence/INDEX.md)

## Objective

Build and assess a Windows Active Directory environment and document practical security findings and mitigations.

## Infrastructure

| Host | Role | IPv4 |
| --- | --- | --- |
| HYDRA-DC | Domain controller / Global Catalog | 192.168.158.128 |
| SPIDERMAN | Domain-joined client | 192.168.158.129 |
| THEPUNISHER | Domain-joined client | 192.168.158.130 |
| Kali | Testing workstation | 192.168.158.131 |

Domain: `MARVEL.local`. Subnet: `192.168.158.0/24`.

The original lab moved from NAT to a private VMware LAN segment. Baseline snapshots and the four-VM adapter audit were user-confirmed.

![VMware inventory](../evidence/2026-11-20_01-vmware-inventory.png)

## Scope and limitations

Only authorised virtual training systems are in scope. Domain membership and connectivity do not establish successful authentication. SPIDERMAN has an unresolved [secure-channel issue](https://github.com/ObitoX86/PEH-active-directory-lab/issues/1). Later attack observations are recorded separately from the original infrastructure inventory.

[Detailed historical setup record](https://github.com/ObitoX86/PEH-active-directory-lab/blob/974e2dcc3a4b9991b9322e898be95df1494ec62e/docs/01-lab-overview.md)
