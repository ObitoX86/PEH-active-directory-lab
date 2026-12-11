# Security Assessment

[Home](../README.md) · [Mitigations](05-mitigation-mapping.md) · [Evidence](../evidence/INDEX.md)

## 01 — Name-resolution poisoning and authentication exposure

**Objective:** Evaluate legacy name-resolution and Windows authentication weaknesses.

**Tool:** Responder.

**Result:** Screenshots supplied on 11 December 2026 showed reported LLMNR, NBT-NS and mDNS poisoned responses, SMB NetNTLMv2 challenge-response records and a Windows credentials prompt with access denied.

**Impact:** Exposed authentication material may be susceptible to offline password recovery. The direct IP-based UNC connection shown does not establish that poisoning caused the capture. No relay or successful login was verified.

**Mitigation:** Disable unnecessary fallback name-resolution protocols, restrict legacy authentication and enforce SMB signing to reduce relay risk.

### Screenshot evidence

![Responder authentication exposure — sensitive fields redacted](../evidence/2026-12-11_45-responder-authentication-exposure.png)

![Windows authentication prompt — access denied](../evidence/2026-12-11_44-windows-access-denied.png)

[Responder initialisation](../evidence/2026-12-11_41-responder-initialisation.png) · [Kali interfaces](../evidence/2026-12-11_42-kali-interface-configuration.png) · [Windows network path](../evidence/2026-12-11_43-windows-network-path.png)

## 02 — Offline password-strength assessment

**Objective:** Evaluate password resistance to offline guessing.

**Tool:** Hashcat v7.1.2.

**Result:** Screenshot-supported recovery of one NetNTLMv2 response (1/1). The displayed session lasted approximately three seconds.

**Impact:** Demonstrates the risk of weak lab passwords. Successful account access, privileges and lateral movement were not verified.

**Mitigation:** Strong unique passwords, compromised-password screening and reduced NTLM reliance.

## 03 — SMB relay / shell access

Pending verified results.

## Evidence and scope

Five redacted screenshots support the name-resolution and authentication exposure observations. Raw challenge-response values and recovered passwords are not published. The offline recovery screenshot has not been published. The user confirmed authorisation and isolation for the assessment environment; these were not independently verified. The interface screenshot shows two active network adapters, so it does not itself establish containment. These observations are not attributed to the original infrastructure hosts without matching evidence.

Mitigations are recommendations, not verified remediations.

[Original chronological journal and detailed baseline record](https://github.com/ObitoX86/PEH-active-directory-lab/blob/974e2dcc3a4b9991b9322e898be95df1494ec62e/docs/03-assessment-journal.md)
