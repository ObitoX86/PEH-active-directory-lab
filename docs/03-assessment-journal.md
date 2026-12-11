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

## 03 — SMB relay / shell access

Pending verified results.

## Evidence and scope

Eight original screenshots support the authentication exposure and offline password recovery observations. Lab authentication material is visible as supplied. The user confirmed authorisation and isolation for the assessment environment; these were not independently verified. The interface screenshot shows two active network adapters, so it does not itself establish containment. These observations are not attributed to the original infrastructure hosts without matching evidence.

Mitigations are recommendations, not verified remediations.

[Original chronological journal and detailed baseline record](https://github.com/ObitoX86/PEH-active-directory-lab/blob/974e2dcc3a4b9991b9322e898be95df1494ec62e/docs/03-assessment-journal.md)
