# Mr Robot CTF | TryHackMe - Technical Security Assessment

> Mr. Robot CTF is a Capture The Flag room on TryHackMe inspired by the TV series Mr. Robot. The Challange simulates a full end-to-end penetration test where our goal is to gain root access on a vulnerable Linux machine and capture three hidden keys.

---

## 1. Executive Summary

**Platform:** TryHackMe

**Lab Name:** Mr Robot CTF

**Difficulty:** Medium

**Category:** Web, WordPress, Linux, Privilege Escalation

**Date:** 14-12-2026

**Status:** Completed

### Overview
In this Lab our main focus is to recon and gather as much data we can get. then try to exploit and find all the Flags/Keys.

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
- Environment: Kali Linux inside VirtualBox,  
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

**Objective:** Identify the target's exposed attack surface, Identify open ports, services and versions.

**Commands:** 

```bash
nmap -sC -sV -O -oN Nmap-Scan.txt <Target_IP>
```
**Command Breakdown:**
- -sC : Default Script Scan to detect vulnerabilities
- -sV : Service and Version Detection
- -O  : Overating system Detection
- -oN : Save output as .TXT file

**Observations:**

```bash
PORT    STATE SERVICE
22/tcp  open  ssh
80/tcp  open  http
443/tcp open  https
```

**Analysis:**
We got 3 Ports open. here we can see the port 80 is open that means this port serves http website

**Evidence:**
```bash
PORT    STATE SERVICE
22/tcp  open  ssh
80/tcp  open  http
443/tcp open  https
```

### 3.2 Enumeration

**Objective:** Now let's try to Gather more information about exposed services, applications, endpoints, and technologies by using `ffuf` , This is a fuzzing and directory enumeration tool.

**Process:**
So we will manually check the website and try some hidden endpoints  like /robots /sitemap.xml and so on, then we will automate this using `ffuf`. 

**Command**:

```bash
ffuf -w /usr/share/wordlists/seclists/Discovery/Web-Content/raft-medium-directories.txt:FUZZ -u http://<Target_IP>/FUZZ -c 


```

```bash
http://<Target_IP>/robots
http://<Target_IP>/license
http://<Target_IP>/wp-login.php

wget http://10.48.141.242/fsocity.dic
```

```bash
echo -n "ZWxsaW90OkVSMjgtMDY1Mgo=" | base64 -d
```
elliot:ER28-0652

appearance --> editor --> 404.php edit --> Pentest monkey php


http://10.49.129.143/wp-admin/404.php

cd robot

got key 2 but permission denied accept this one we got a hash file used crackstation to crack got this : abcdefghijklmnopqrstuvwxyz

use python to smap tty : python3 -c 'import pty; pty.spawn("/bin/bash")'

then su robot 
password is : cracked md5 file
now cat key-2 now got this 
key 2 : 822c73956184f694993bede3eb39f959

find / -perm -u=s -type f 2>/dev/null


/usr/local/bin/nmap


whoami
root

cd ../../root

ls

cat key-3-of-3.txt
04787ddef27c3dee1ee161b21670b4e4

**Findings:**
- Open ports: 22,80,443
- Services: WordPress
- Technologies: WordPress
- Directories / Endpoints: /robots, /license, /wp-login
- Other observations:

**Analysis:**
[Explain what the findings suggest.] After runnig `ffuf` i got multiple hidden directories which really very helpful. first i got */robots* as i go though this endpoint i got the first *key* and a dictionary file then downloaded both files (Key1 and Dictionary) using `wget` tool, then after this i check for diffirent endpoint which is */license* i go through this and got something intersting , i got base 64 string. after decoding i got Username and password (elliot:ER28-0652) after that i go to the */wp-login* directory and used that credential to login and finnaly got logged-in.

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

1. Never store hidden directory or files in `/robots` endpoint
2. Use Strong Username and password to login in WordPress
3. Always look for the task and and tools running in the background 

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

## 8. Resources used to solve this Challange

- [Mr Robot CTF Room](https://tryhackme.com/room/mrrobot)
- [PHP Payload](https://github.com/pentestmonkey/php-reverse-shell/blob/master/php-reverse-shell.php)
- [Crack Station](https://crackstation.net/)
- [GTFOBins Nmap Script](https://gtfobins.org/gtfobins/nmap/#shell)
- [CyberChef](https://gchq.github.io/CyberChef/)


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