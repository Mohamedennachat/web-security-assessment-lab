# Web Security Assessment Lab: Metasploitable 2

A practice security assessment that I built and ran on my own laptop. I scanned an intentionally vulnerable Linux server, tested its web applications, and wrote a report with the findings and fixes.

**Author:** Mohamed Ennachat
**Period:** December 2026
**Full report:** [reports/Web-Security-Project-Report.pdf](reports/Web-Security-Project-Report.pdf)

> This project was done only on a virtual lab that I built and control. The target is a deliberately insecure machine, and its IP address (192.168.56.129) is on a private network that is not connected to the internet or my home network. Do not run these tests against systems you do not own or have written permission to test.

## What this project covers

- Building an isolated lab in VMware Workstation Pro with a Kali Linux attacker and a Metasploitable 2 target
- Network discovery and port scanning with Nmap, including service detection and vulnerability scripts
- Web application testing with Burp Suite Community (proxy, HTTP history, Repeater and Intruder)
- Testing for SQL injection, reflected cross-site scripting, weak passwords, and login problems
- Checking a database login with the MySQL client
- Documenting results with an evidence log, screenshots, and a written report with severity ratings and fixes

## Results at a glance

The assessment recorded **13 findings**: 1 Critical, 6 High, 4 Medium, 1 Low, and 1 Informational.

| ID | Finding | Severity |
|----|---------|----------|
| F1 | vsFTPd 2.3.4 backdoor (CVE-2011-2523) | Critical |
| F2 | distccd command execution (CVE-2004-2687) | High |
| F3 | SSLv2 enabled, DROWN (CVE-2016-0800) | Medium |
| F4 | Anonymous FTP login allowed | Medium |
| F5 | SQL injection on DVWA user lookup | High |
| F6 | Reflected XSS on DVWA | High |
| F7 | Weak password on DVWA admin account | High |
| F8 | SQL injection on Mutillidae login form (error-based) | High |
| F9 | Telnet service running | Medium |
| F10 | SMB message signing disabled | Medium |
| F11 | HTTP TRACE method enabled | Low |
| F12 | Possible CSRF forms (not confirmed) | Informational |
| F13 | MySQL root account accepts login without a password | High |

The severity ratings are my own judgement for this lab, except where a script reported a CVSS score. The report lists what I could not confirm, including the Mutillidae login bypass and account lockout on DVWA.

## Repository structure

| Folder or file | Contents |
|----------------|----------|
| `reports/` | The final PDF report and the Markdown source |
| `scans/` | Nmap output (host discovery, all ports, services, vulnerability scripts) and the MySQL check |
| `screenshots/` | Evidence screenshots from Firefox and Burp Suite, named by phase and test |
| `notes/` | Lab setup summary, evidence log, and notes on the blocked login bypass |

Start with `reports/Web-Security-Project-Report.pdf`. The `notes/evidence-log.md` file links each finding to the scan file or screenshot that supports it.

## Lab setup

| Machine | Network adapter | Address |
|---------|-----------------|---------|
| Kali Linux | NAT (internet access for updates and GitHub) | 192.168.162.128 |
| Kali Linux | Host-only (lab network) | 192.168.56.128 |
| Metasploitable 2 | Host-only (lab network) | 192.168.56.129 |

Scanning and web testing used only the Host-only address of the target.

## Tools used

- VMware Workstation Pro (virtual machines and networks)
- Kali Linux 2026.4 (attacking machine)
- Metasploitable 2 (target)
- Nmap 7.991
- Burp Suite Community 2026.11.2
- Firefox (through the Burp proxy)
- DVWA 1.0.7 and Mutillidae 2.1.19 (practice web applications)
- MySQL command-line client
- Git and GitHub
- Pandoc (for the Word and PDF documents)

## What I learned

Most of the time went into building the lab network, not into testing. Small mistakes, such as one wrong digit in an IP address, caused confusing errors. The report is the part I'm proudest of, because I checked each statement against my notes and screenshots and removed claims I could not back up.

## Next steps

- Retry the Mutillidae login bypass with a clean copy of the target
- Test DVWA account lockout with a larger, controlled number of attempts
- Repeat the process on another practice target, such as OWASP Juice Shop
