# Attack-to-Defence Mapping

These are **study topics from the PEH course** with evidence status distinguished from proposed controls.

| PEH topic | Lab verification | Defence / detection research needed |
| --- | --- | --- |
| LLMNR/NBT-NS poisoning | Poisoned responses and SMB NTLMv2 exposure observed (2026-12-11); causal link not independently established | Disable unnecessary LLMNR/NBT-NS; restrict NTLM; enforce SMB signing to reduce relay risk; monitor anomalous responses. Controls not yet tested. |
| Offline password-strength assessment | NetNTLMv2 password recovery observed (1/1, 2026-12-11); successful login not verified | Strong unique passwords; screen common and compromised passwords; restrict legacy authentication. Controls not yet tested. |
| Authenticated shell access (PsExec) | Lab manual shows successful Meterpreter session; personal verification pending | Restrict administrative SMB access; least privilege; privileged credential management; monitor service creation and remote administration; EDR. Controls not yet tested. |
| IPv6 DNS takeover and LDAP enumeration | Reference shows successful LDAPS authentication and directory reports; personal verification pending | LDAP signing and LDAPS channel binding; restrict NTLM; monitor rogue IPv6/DHCPv6/DNS; remove exposed credentials from account descriptions; audit privileged groups. Controls not tested. |
| Kerberoasting | **Prerequisite identified; no attack yet.** `SQLService` is a direct `Domain Admins` member with registered SPN `HYDRA-DC/SQLService.MARVEL.local:60111` (deliberate PEH lab setup) | Limit service-account privileges; prefer gMSAs where applicable; review SPN ownership, service-account password strength and Kerberos authentication monitoring |
| Pass-the-hash / pass-the-ticket | Not yet recorded | Credential protection and privilege boundaries |
| Credential dumping | Not yet recorded | Endpoint controls, least privilege and logging |
| Golden ticket concepts | Not yet recorded | Domain controller / KRBTGT security and recovery planning |

Add actual detection and mitigation evidence only after verifying the exercise and researching appropriate controls.

## LLMNR/NBT-NS mitigation configuration (course reference, 2026-12-11)

- **LLMNR:** In Group Policy Editor, navigate to Computer Configuration > Administrative Templates > Network > DNS Client > Turn off multicast name resolution; set to Enabled. In a managed domain, apply through an appropriate computer GPO.
- **NBT-NS:** In the network adapter's IPv4 properties, select Advanced > WINS > Disable NetBIOS over TCP/IP. Check compatibility with legacy services before deployment.
- **Where legacy protocols remain necessary:** Require Network Access Control (NAC) and strong, unique passwords (at least 15 characters in the course recommendation); restrict commonly used passwords.
- **Additional control:** Restrict NTLM where compatible. Disabling these fallback protocols does not itself prevent direct IP-based SMB authentication exposure.

**Verification status:** Recommended configuration only; changes and effectiveness have not been demonstrated. Validate policy application and normal service functionality, and monitor for residual legacy name-resolution traffic.
