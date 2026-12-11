# Screenshot Evidence

[Home](../README.md) · [Evidence standards](README.md)

40 baseline screenshots recorded on 20 November 2026. Select an image to view the original evidence. Eight additional assessment screenshots are provided unchanged, alongside 19 separately identified reference screenshots covering shell access and IPv6/LDAP enumeration.

## Infrastructure and initial checks

| Screenshot | Observation |
| --- | --- |
| [Screenshot 01](2026-11-20_01-vmware-inventory.png) | Three VMware lab machines |
| [Screenshot 02](2026-11-20_02-hydra-dc-ipconfig.png) | HYDRA-DC IPv4, subnet and DNS configuration |
| [Screenshot 03](2026-11-20_03-hydra-dc-ad-identity.png) | Domain controller / Global Catalog PowerShell lookup |
| [Screenshot 04](2026-11-20_04-thepunisher-ipconfig.png) | THEPUNISHER IP and DNS configuration |
| [Screenshot 05](2026-11-20_05-thepunisher-domain-membership.png) | THEPUNISHER configured domain membership |
| [Screenshot 06](2026-11-20_06-spiderman-ipconfig.png) | SPIDERMAN IP and DNS configuration |
| [Screenshot 07](2026-11-20_07-spiderman-domain-membership.png) | SPIDERMAN configured domain membership |
| [Screenshot 08](2026-11-20_08-hydra-dc-vmware-nat.png) | HYDRA-DC VMware NAT adapter selection |
| [Screenshot 09](2026-11-20_09-thepunisher-dns-lookup.png) | HYDRA-DC A-record resolution from THEPUNISHER |
| [Screenshot 10](2026-11-20_10-thepunisher-ldap-tcp389.png) | THEPUNISHER TCP port 389 connectivity |
| [Screenshot 11](2026-11-20_11-spiderman-ldap-tcp389.png) | SPIDERMAN TCP port 389 connectivity |
| [Screenshot 12](2026-11-20_12-spiderman-dc-discovery.png) | SPIDERMAN `nltest /dsgetdc` result |
| [Screenshot 13](2026-11-20_13-spiderman-secure-channel-failure.png) | SPIDERMAN initial `Test-ComputerSecureChannel=False` |
| [Screenshot 14](2026-11-20_14-spiderman-netlogon-sc-query.png) | SPIDERMAN `nltest /sc_query` last-used Netlogon success status |

## Active Directory inventory

| Screenshot | Observation |
| --- | --- |
| [Screenshot 15](2026-11-20_15-ad-organizational-units.png) | AD organisational unit inventory |
| [Screenshot 16](2026-11-20_16-ad-group-inventory.png) | 20 groups in the Groups OU |
| [Screenshot 17](2026-11-20_17-domain-admins-members.png) | Domain Admins direct members |
| [Screenshot 18](2026-11-20_18-sqlservice-spn.png) | SQL Service account SPN |

## Kali and network migration

| Screenshot | Observation |
| --- | --- |
| [Screenshot 19](2026-11-20_19-kali-initial-ip.png) | Kali initial IP configuration |
| [Screenshot 20](2026-11-20_20-kali-nat-adapter.png) | Kali VMware NAT adapter settings |
| [Screenshot 21](2026-11-20_21-vmware-virtual-network-editor.png) | VMware virtual network editor |
| [Screenshot 22](2026-11-20_22-hydra-dc-isolated-ipconfig.png) | HYDRA-DC post-isolation IPv4 configuration |
| [Screenshot 23](2026-11-20_23-kali-nmcli-active-profile.png) | Kali active NetworkManager profile |
| [Screenshot 24](2026-11-20_24-kali-nmcli-static-profile.png) | Kali saved static IPv4 NetworkManager profile |
| [Screenshot 25](2026-11-20_25-kali-isolated-vmware-adapter.png) | Kali isolated LAN segment adapter |
| [Screenshot 26](2026-11-20_26-kali-isolated-ip-and-route.png) | Kali post-migration IP and route |
| [Screenshot 27](2026-11-20_27-kali-to-hydra-dc-ping.png) | Kali to HYDRA-DC ICMP connectivity |

## Windows client and isolation validation

| Screenshot | Observation |
| --- | --- |
| [Screenshot 28](2026-11-20_28-thepunisher-adapter-name.png) | THEPUNISHER adapter identification |
| [Screenshot 29](2026-11-20_29-thepunisher-static-ip-before-move.png) | THEPUNISHER pre-migration static IPv4 |
| [Screenshot 30](2026-11-20_30-thepunisher-isolated-ipconfig.png) | THEPUNISHER post-migration IPv4 |
| [Screenshot 31](2026-11-20_31-thepunisher-isolated-tcp389.png) | THEPUNISHER post-migration TCP 389 |
| [Screenshot 32](2026-11-20_32-spiderman-adapter-name.png) | SPIDERMAN adapter identification |
| [Screenshot 33](2026-11-20_33-spiderman-static-ip-before-move.png) | SPIDERMAN pre-migration static IPv4 |
| [Screenshot 34](2026-11-20_34-spiderman-isolated-ipconfig.png) | SPIDERMAN post-migration IPv4 |
| [Screenshot 35](2026-11-20_35-spiderman-isolated-tcp389.png) | SPIDERMAN post-migration TCP 389 |
| [Screenshot 36](2026-11-20_36-spiderman-isolated-dns-a.png) | SPIDERMAN AD host DNS A record |
| [Screenshot 37](2026-11-20_37-spiderman-isolated-dns-srv.png) | SPIDERMAN AD LDAP DNS SRV record |
| [Screenshot 38](2026-11-20_38-spiderman-isolated-dc-locator.png) | SPIDERMAN forced DC Locator |
| [Screenshot 39](2026-11-20_39-kali-isolated-ipv4-ipv6-routes.png) | Kali post-migration IPv4/IPv6 routes |
| [Screenshot 40](2026-11-20_40-kali-no-external-ipv4-route.png) | Kali unreachable external IPv4 route |

## Name-resolution and authentication exposure — 11 December 2026

[View the illustrated assessment write-up](../docs/03-assessment-journal.md#01--llmnr-poisoning-and-ntlmv2-capture). Evidence below follows the presentation sequence.

| Screenshot | Observation |
| --- | --- |
| [Screenshot 42](2026-12-11_42-kali-interface-configuration.webp) | Kali interface configuration |
| [Screenshot 41](2026-12-11_41-responder-initialisation.webp) | Responder initialisation |
| [Screenshot 43](2026-12-11_43-windows-network-path.webp) | Windows network path |
| [Screenshot 44](2026-12-11_44-windows-access-denied.webp) | Windows credentials prompt and access denied |
| [Screenshot 45](2026-12-11_45-responder-authentication-exposure.webp) | Poisoned responses and NetNTLMv2 records |

## Offline password-strength assessment — 11 December 2026

[View the illustrated password recovery assessment](../docs/03-assessment-journal.md#02--offline-password-strength-assessment).

| Screenshot | Observation |
| --- | --- |
| [Screenshot 46](2026-12-11_46-hash-file.webp) | Captured authentication record saved to file |
| [Screenshot 47](2026-12-11_47-hashcat-assessment.webp) | Hashcat password-strength assessment |
| [Screenshot 48](2026-12-11_48-hashcat-recovery-result.webp) | Successful offline password recovery |

## Authenticated shell access — lab manual reference

Extracted from pages 8–10 of the supplied lab manual. These are reference screenshots, not independently verified personal results.

| Screenshot | Observation |
| --- | --- |
| [Screenshot 49](shell-access_49-metasploit-startup.png) | Metasploit startup |
| [Screenshot 50](shell-access_50-psexec-search.png) | Module search |
| [Screenshot 51](shell-access_51-psexec-module.png) | PsExec module selection |
| [Screenshot 52](shell-access_52-meterpreter-payload.png) | Meterpreter payload selection |
| [Screenshot 53](shell-access_53-target-configuration.png) | Workstation and domain configuration |
| [Screenshot 54](shell-access_54-authentication-configuration.png) | Authentication and listener configuration |
| [Screenshot 55](shell-access_55-meterpreter-session.png) | Meterpreter session and directory listing |

## IPv6 DNS takeover and LDAP enumeration — lab manual reference

Extracted from pages 8–13 of the supplied lab manual.

[View the illustrated reference assessment](../docs/03-assessment-journal.md#04--ipv6-dns-takeover-and-ldap-enumeration).

| Screenshot | Observation |
| --- | --- |
| [Screenshot 56](ipv6_56-route-verification.png) | Lab network route |
| [Screenshot 57](ipv6_57-relay-listener.png) | NTLMRelayX initialisation |
| [Screenshot 58](ipv6_58-mitm6-initialisation.png) | MITM6 initialisation |
| [Screenshot 59](ipv6_59-workstation-restart.jpeg) | Windows workstation restart |
| [Screenshot 60](ipv6_60-ipv6-dns-activity.png) | IPv6 and DNS response activity |
| [Screenshot 61](ipv6_61-ldaps-authentication.png) | Successful relayed LDAPS authentication |
| [Screenshot 62](ipv6_62-directory-reports.png) | Generated directory reports |
| [Screenshot 63](ipv6_63-domain-computers.png) | Domain computer inventory |
| [Screenshot 64](ipv6_64-computers-by-os.png) | Computers grouped by operating system |
| [Screenshot 65](ipv6_65-domain-groups.png) | Domain groups |
| [Screenshot 66](ipv6_66-domain-users.png) | Domain users and account descriptions |
| [Screenshot 67](ipv6_67-users-by-group.png) | Users grouped by membership |

[Original inline gallery](https://github.com/ObitoX86/PEH-active-directory-lab/blob/974e2dcc3a4b9991b9322e898be95df1494ec62e/evidence/INDEX.md)
