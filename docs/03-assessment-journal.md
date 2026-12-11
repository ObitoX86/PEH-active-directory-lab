# Security Assessment

[Home](../README.md) · [Mitigations](05-mitigation-mapping.md) · [Evidence](../evidence/INDEX.md)

## 01 — LLMNR poisoning and NTLMv2 capture

**Objective:** Demonstrate the exposure of Windows authentication material in an authorised lab.

**Tool:** Responder

### 1. Lab network configuration

The Kali interface configuration identifies the network used for the demonstration.

![Kali network interfaces](../evidence/2026-12-11_42-kali-interface-configuration.webp)

### 2. Responder initialisation

Responder is running with legacy name-resolution listeners enabled.

![Responder initialisation](../evidence/2026-12-11_41-responder-initialisation.webp)

### 3. Windows authentication attempt

Windows File Explorer shows a direct network path to the testing machine.

![Windows network path](../evidence/2026-12-11_43-windows-network-path.webp)

Windows displays a network credentials prompt and reports access denied.

![Windows credentials prompt](../evidence/2026-12-11_44-windows-access-denied.webp)

### 4. Captured authentication material

Responder reports poisoned LLMNR, mDNS and NBT-NS responses alongside SMB NetNTLMv2 challenge-response records.

![Poisoning and NTLMv2 capture results](../evidence/2026-12-11_45-responder-authentication-exposure.webp)

### Result and mitigation

**Impact:** Authentication material was exposed, creating a risk of offline password recovery. The direct network path does not establish that poisoning caused the capture. Successful login and relay were not demonstrated.

**Mitigation:** Disable unnecessary LLMNR and NBT-NS, restrict NTLM where feasible, enforce SMB signing to reduce relay risk and use strong, unique passwords.

[Defensive controls](05-mitigation-mapping.md)

## 02 — Offline password-strength assessment

**Objective:** Demonstrate the risk of weak passwords following authentication exposure.

**Tool:** Hashcat v7.1.2.

### 1. Captured authentication record

The captured lab authentication record is saved in a local text file.

![Saved authentication record](../evidence/2026-12-11_46-hash-file.webp)

### 2. Password-strength assessment

The terminal shows the offline password assessment prepared in Hashcat.

![Hashcat assessment](../evidence/2026-12-11_47-hashcat-assessment.webp)

### 3. Password recovery result

![Hashcat recovery result](../evidence/2026-12-11_48-hashcat-recovery-result.webp)

| Metric | Observed result |
| --- | --- |
| Status | Cracked |
| Recovered | 1/1 (100%) |
| Wordlist progress | 0.03% |
| Displayed session duration | Approximately 3 seconds |

**Impact:** The lab password was recovered. Successful account access, privileges and lateral movement were not verified.

**Mitigation:** Strong unique passwords, compromised-password screening and reduced NTLM reliance.

## 03 — Gaining shell access using recovered credentials

**Objective:** Demonstrate the impact of compromised credentials through authenticated remote access to a domain-joined Windows workstation.

**Tool:** Metasploit — Windows SMB PsExec module, with a Meterpreter payload.

**Evidence status:** The following seven screenshots are extracted unchanged from pages 8–10 of the supplied Cyber Defence lab manual, *Gaining Shell Access Using Recovered Credentials*. They document the reference demonstration, not an independently verified personal execution.

### 1. Metasploit and module selection

![Metasploit startup — lab manual example](../evidence/shell-access_49-metasploit-startup.png)

![Module search — lab manual example](../evidence/shell-access_50-psexec-search.png)

![PsExec module selection — lab manual example](../evidence/shell-access_51-psexec-module.png)

### 2. Session configuration

The reference demonstration configures the remote-access payload, target workstation, recovered domain credentials and callback listener.

![Meterpreter payload selection — lab manual example](../evidence/shell-access_52-meterpreter-payload.png)

![Workstation and domain configuration — lab manual example](../evidence/shell-access_53-target-configuration.png)

![Authentication and listener configuration — lab manual example](../evidence/shell-access_54-authentication-configuration.png)

### 3. Shell access result

![Meterpreter session and directory listing — lab manual example](../evidence/shell-access_55-meterpreter-session.png)

| Observation | Reference result |
| --- | --- |
| Authentication | Recovered domain credentials accepted |
| Remote execution | Temporary service created and subsequently removed |
| Session | Meterpreter session opened |
| Access verification | Directory listing of `C:\Windows\system32` |

**Impact:** Compromised credentials can enable remote code execution where the account has sufficient administrative access. This is authenticated remote execution rather than SMB relay or evidence of exploiting a software vulnerability. The supplied example does not establish domain-wide compromise.

**Mitigation:** Restrict remote administrative SMB access, apply least privilege, manage privileged credentials, enforce strong password policies, monitor service creation and remote administration, and use endpoint detection and response.

## 04 — IPv6 DNS takeover and LDAP enumeration

**Objective:** Assess the risk of insecure IPv6 configuration and NTLM authentication in Active Directory.

**Tools:** MITM6 and Impacket NTLMRelayX.

**Evidence status:** Twelve original embedded images extracted from pages 8–13 of the supplied Cyber Defence manual, *IPv6 Attacks using MITM6 and NTLMRelayX*. This is reference evidence, not independently verified personal execution.

### 1. Lab configuration

The reference screenshots show the lab network route and initialisation of the assessment tools.

![Lab network route — lab manual example](../evidence/ipv6_56-route-verification.png)

![NTLMRelayX initialisation — lab manual example](../evidence/ipv6_57-relay-listener.png)

![MITM6 initialisation — lab manual example](../evidence/ipv6_58-mitm6-initialisation.png)

### 2. Authentication exposure

The reference documents a workstation restart, IPv6 DNS activity and successful relayed machine-account authentication to LDAPS.

![Windows workstation restart — lab manual example](../evidence/ipv6_59-workstation-restart.jpeg)

![IPv6 and DNS response activity — lab manual example](../evidence/ipv6_60-ipv6-dns-activity.png)

![Successful relayed LDAPS authentication — lab manual example](../evidence/ipv6_61-ldaps-authentication.png)

### 3. Directory enumeration

The generated reports show domain computers, operating systems, groups, users and group membership.

![Generated directory reports — lab manual example](../evidence/ipv6_62-directory-reports.png)

![Domain computer inventory — lab manual example](../evidence/ipv6_63-domain-computers.png)

![Computers grouped by operating system — lab manual example](../evidence/ipv6_64-computers-by-os.png)

![Domain groups — lab manual example](../evidence/ipv6_65-domain-groups.png)

![Domain users and account descriptions — lab manual example](../evidence/ipv6_66-domain-users.png)

![Users grouped by membership — lab manual example](../evidence/ipv6_67-users-by-group.png)

### Result and mitigation

| Observation | Reference result |
| --- | --- |
| LDAPS authentication | Reported successful |
| Directory reconnaissance | Computer, user, group and policy report files listed |
| Credential hygiene | Service-account description contains a plaintext lab password |
| Privilege escalation | Not demonstrated |

**Impact:** Directory disclosure can reveal sensitive account information and privilege relationships. The example does not establish administrative access or domain compromise.

**Mitigation:** Enforce LDAP signing and appropriate LDAPS channel-binding protections; use SMB signing where applicable; restrict unnecessary NTLM; monitor rogue IPv6/DHCPv6 and DNS activity; review account descriptions and remove exposed secrets; audit privileged groups. Avoid indiscriminately disabling IPv6; validate changes against service requirements. Controls have not been tested here.

## Evidence and scope

Eight original screenshots support the authentication exposure and offline password recovery observations; 19 separately identified reference screenshots illustrate authenticated shell access and IPv6/LDAP enumeration. Lab authentication material is visible as supplied. The user confirmed authorisation and isolation for the assessment environment; these were not independently verified. The interface screenshot shows two active network adapters, so it does not itself establish containment. These observations are not attributed to the original infrastructure hosts without matching evidence.

Mitigations are recommendations, not verified remediations.

[Original chronological journal and detailed baseline record](https://github.com/ObitoX86/PEH-active-directory-lab/blob/974e2dcc3a4b9991b9322e898be95df1494ec62e/docs/03-assessment-journal.md)
