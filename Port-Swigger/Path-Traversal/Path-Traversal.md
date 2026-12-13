# Path Traversal | PortSwigger Web Security Academy Lab

## 1. Overview

**Vulnerability**: Path Traversal (Directory Traversal)

**Platform**: PortSwigger Web Security Academy

**Category**: File Path Manipulation

**OWASP Category**: A01 - Broken Access Control

**Difficulty**: `Medium`

**Lab Status**: `Solved`

***Objective***

## 2. vulnerability Exploitation

***Example***

***Potential Impact:***

## 3. lab Invironment

**Target**: 

**Testing Tool**: `Burp Suite` `ffuf` `FoxyProxy`

**Browser**: `Firefox`

**Testing Invironment**: `Kali Linux` `Virtual Box`

## 4. Reconnaissance & Initial Analysis

Open the Challange by clicking on Access th Lab button then connected the FoxyProxy and Fire up Burp Suite, then trying to investigate in website b clicking in burp suite intercepted the Request where i got a suspicious request which is moe likely to vulnerable , then i sent that request to repeater and looked for the request an response in file name parameter as we change the image with other one then it simply display other image so lets check this parameter is this vulneaable or not?

then i change filename parameter 52.jpg to ../../../etc/passwd and check response ! yes we solved 
Let's now use Automated Tool to solve this we will use `ffuf` 


## Lab 1 : File path traversal, simple case



## Lab 2 : File path traversal, traversal sequences blocked with absolute path bypass

## Lab 3 : File path traversal, traversal sequences stripped non-recursively

## Lab 4 : File path traversal, traversal sequences stripped with superfluous URL-decode

## Lab 5 : File path traversal, validation of start of path

## Lab 6 : File path traversal, validation of file extension with null byte bypass


### Automate using `ffuf`

```bash
ffuf -w wordlist.txt:FUZZ -u https://0a210004040556758103fd2500c60016.web-security-academy.net/image?filename=FUZZ -c
```

### 4.1 Application Investigation

***Observations***:

### 4.2 Request Interception

***Original Request***:

**Observation**

## 5. Vulnerability Identification

## 6. Exploitation

### 6.1 Testing Directory Traversal

***Test Payload***

***Modified Request***:

### 6.2 Response Analysis

***Observation***:

### 6.3 Lab Completion

***Result:***

## 7. Root Cause Analysis

## 8. Security Impact

## 9. Remediation & Mitigation

## 10. Key Learning

## 11. References

***Author***: Faijan Ansari

***GitHub***: https://github.com/thc-faijan

***LinkedIn***: http://www.linkedin.com/in/thc-faijan

***Disclaimer***: 
