# Active Directory Penetration Testing Lab

A practical cybersecurity portfolio project exploring Windows Active Directory configuration, common attack vectors and defensive controls, inspired by TCM Security's Practical Ethical Hacking (PEH) course.

**Focus:** Active Directory security • Network assessment • Evidence-based reporting

## Lab environment

| Component | Role |
| --- | --- |
| Windows Server 2022 | Active Directory domain controller and DNS |
| Two Windows clients | Domain-joined workstations |
| Kali Linux | Security testing |
| VMware Workstation | Isolated virtual lab |

[Lab overview](docs/01-lab-overview.md) · [Network architecture](docs/02-network-architecture.md) · [AD structure](docs/06-active-directory-structure.md)

## Security assessment

| Exercise | Result | Status |
| --- | --- | --- |
| Name-resolution poisoning | Poisoned responses and SMB authentication exposure observed; causal link unconfirmed | Observed |
| Offline password assessment | One lab password recovered | Verified |
| Authenticated shell access (PsExec) | Meterpreter session shown in supplied lab manual | Reference documented; personal verification pending |
| Kerberoasting | Intentional service-account weakness documented | Setup only |
| IPv6 DNS takeover and LDAP enumeration | Reference shows successful LDAPS authentication and directory reports | Reference documented; personal verification pending |
| Post-compromise enumeration and attacks | Not yet verified | Planned |

[Assessment write-ups](docs/03-assessment-journal.md) · [Mitigations](docs/05-mitigation-mapping.md) · [Roadmap](ROADMAP.md)

## Lab architecture

```mermaid
flowchart TD
  LAN["Isolated VMware LAN"]
  LAN --- DC["HYDRA-DC · AD / DNS"]
  LAN --- C1["SPIDERMAN"]
  LAN --- C2["THEPUNISHER"]
  LAN --- K["Kali Linux"]
```

The diagram represents the original infrastructure lab. Later assessment observations are not attributed to these hosts without matching evidence.

## Evidence

[Browse the screenshot index](evidence/INDEX.md) for 40 baseline screenshots, eight original assessment screenshots and 19 lab-manual reference screenshots.

![Domain controller verification](evidence/2026-11-20_03-hydra-dc-ad-identity.png)

## Scope

Testing is limited to authorised virtual training environments. The assessment evidence includes intentionally published lab authentication captures. Mitigation recommendations are not presented as tested controls.

**Project status:** In progress.
