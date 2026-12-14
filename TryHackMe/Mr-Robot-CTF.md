# Mr Robot CTF | TryHackMe - Technical Security Assessment

> A technical writeup documenting the methodology, security analysis, exploitation process, findings, and remediation of an authorized cybersecurity lab.

---

## 1. Executive Summary

**Platform:** TryHackMe

**Lab Name:** Mr Robot CTF

**Difficulty:** Medium

**Category:** Web, WordPress Linux, PrivilegeEscalation

**Date:** 14-12-2026

**Status:** Completed

### Overview
[Briefly explain the lab, its objectives, and the security concepts investigated.]

### Key Skills Demonstrated
- Recon
- Enumeration
- Content Discovery
- Brute Forcing
- Privilege Escaletion

---

## 2. Scope & Lab Environment

### Scope
- Target: After pressing Start you will get An target IP
- Environment: [Lab environment]
- Testing scope: [Permitted systems and functionality]

### Tools & Technologies

| Tool | Purpose |
|---|---|
| Nmap | Network enumeration |
| FFUF | Directory Fuzzing |
| Burp Suite | WordPress Web application testing |


---

## 3. Methodology

### 3.1 Reconnaissance

**Objective:** Identify the target's exposed attack surface.

**Commands:**

nmap <target>

**Observations:**

PORT    STATE SERVICE
22/tcp  open  ssh
80/tcp  open  http
443/tcp open  https

**Analysis:**
[Why are these findings relevant?]

**Evidence:**
[Screenshot or output]

### 3.2 Enumeration

**Objective:** Gather detailed information about exposed services, applications, endpoints, and technologies.

**Process:**
[Explain enumeration steps]

**Findings:**
- Open ports: 22,80,443
- Services:
- Technologies:
- Directories / Endpoints: /robots, /license, /wp-login
- Other observations:

**Analysis:**
[Explain what the findings suggest.]

### 3.3 Vulnerability Identification

| Finding | Evidence | Potential Impact |
|---|---|---|
| [Vulnerability] | [Evidence] | [Impact] |

**Root Cause:**
[Explain the underlying security weakness.]

### 3.4 Exploitation & Validation

**Vulnerability:** [Name]

**Objective:** [What are you trying to validate?]

**Attack Methodology:**
[Explain the process step by step.]

**Request / Command:**
[Relevant sanitized request or command]

**Response / Output:**
[Relevant evidence]

**Technical Analysis:**
- Why did it work?
- Which security control failed?
- What access or impact was achieved?
- What limitations were observed?

### 3.5 Post-Exploitation / Privilege Escalation

[Include only if relevant and within the lab scope.]

**Initial Access:**
[Details]

**Enumeration:**
[Details]

**Identified Weakness:**
[Details]

**Validation:**
[Evidence]

**Impact:**
[What could an attacker achieve?]

---

## 4. Security Findings & Risk Assessment

### Finding 01: [Vulnerability Name]

| Attribute | Details |
|---|---|
| Severity | [Critical / High / Medium / Low / Informational] |
| CWE | [CWE ID, if applicable] |
| CVSS | [Score and version, if assessed] |
| Affected Component | [Component / Endpoint] |
| Attack Vector | [Attack vector] |

**Description:**
[Describe the vulnerability.]

**Root Cause:**
[Explain why it exists.]

**Proof of Concept:**
[Sanitized technical evidence.]

**Security Impact:**
[Explain confidentiality, integrity, and availability impact as applicable.]

**Remediation:**
[Provide practical security recommendations.]

**Retest Recommendation:**
[Explain how to verify that the issue has been fixed.]

---

## 5. Attack Chain / Methodology Summary

[Summarize the relationship between reconnaissance, enumeration, vulnerability identification, exploitation, and impact.]

---

## 6. Recommendations & Security Best Practices

1. [Recommendation 1]
2. [Recommendation 2]
3. [Recommendation 3]

---

## 7. Lessons Learned

### Technical Learnings
- [What new concepts did you learn?]
- [Which tools and techniques did you practise?]

### Challenges
- [What was difficult?]
- [How did you troubleshoot it?]

### Real-World Relevance
[Explain where these techniques may apply in a real security assessment.]

---

## 8. References & Further Reading

- [Official documentation]
- [OWASP resource]
- [CWE / CVE reference]
- [Relevant technical documentation]

- https://tryhackme.com/room/mrrobot
- https://github.com/pentestmonkey/php-reverse-shell/blob/master/php-reverse-shell.php
- https://crackstation.net/
- https://gtfobins.org/gtfobins/nmap/#shell
- https://gchq.github.io/CyberChef/


---

## 9. Conclusion

[Summarize the assessment, the main security lessons, and the importance of the findings.]


## Flags: 

```text
Key 1 : 073403c8a58a1f80d943455fb30724b9
Key 2 : 822c73956184f694993bede3eb39f959
Key 3 : 04787ddef27c3dee1ee161b21670b4e4
```

---

## Disclaimer

This document is intended for educational and professional portfolio purposes. Testing was performed only within authorized lab environments. No unauthorized systems were accessed.

---

**Author:** Faijan Ansari
**GitHub:** https://github.com/thc-faijan
**LinkedIn:** https://www.limkedin.com/in/thc-faijan 
**TryHackMe:** https://tryhackme.com/p/ThcFaijan
**Writeup Type:** Technical Security Assessment