# Active Directory Structure

[Home](../README.md) · [Evidence](../evidence/INDEX.md)

## Directory inventory

| Observation | Result |
| --- | --- |
| Domain | MARVEL.local |
| Organisational units | Domain Controllers, Groups |
| Direct objects in Groups OU | 20 group objects |
| Direct Domain Admins members | Administrator, Tony Stark, SQL Service |
| Service account | SQLService; registered SPN |

![Domain Admins membership](../evidence/2026-11-20_17-domain-admins-members.png)

## Intentional lab weakness

SQLService was deliberately configured with a registered SPN and Domain Admins membership for training. Compromise could have significant domain impact, but Kerberoasting and service-account compromise have not been demonstrated.

**Mitigation:** Apply least privilege, review SPN ownership and use managed service accounts where supported.

The inventory is not a complete directory or permissions audit.

[Detailed directory queries and evidence](https://github.com/ObitoX86/PEH-active-directory-lab/blob/974e2dcc3a4b9991b9322e898be95df1494ec62e/docs/06-active-directory-structure.md)
