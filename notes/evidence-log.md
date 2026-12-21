# Evidence log

Target: Metasploitable 2 at 192.168.56.129 (isolated VMnet1 Host-only network)
Tools: Nmap 7.991, Burp Suite Community 2026.11.2, Firefox
Scope: only 192.168.56.129 was tested.

| ID | Finding | Severity | Location | Evidence |
|----|---------|----------|----------|----------|
| F1 | vsFTPd 2.3.4 backdoor (CVE-2011-2523) | Critical | Port 21/tcp | scans/04-vuln.nmap (script reports VULNERABLE) |
| F2 | distccd command execution (CVE-2004-2687) | High | Port 3632/tcp | scans/04-vuln.nmap (script reports VULNERABLE) |
| F3 | SSLv2 enabled, DROWN (CVE-2016-0800) | Medium | Port 25/tcp | scans/04-vuln.nmap |
| F4 | Anonymous FTP login allowed | Medium | Port 21/tcp | scans/03-services.nmap |
| F5 | SQL injection, data extraction | High | DVWA /vulnerabilities/sqli/ | screenshots/07-sqli-error.png, 07-sqli-dump.png, 07-burp-sqli-history.png, 07-burp-repeater-sqli.png |
| F6 | Reflected XSS | High | DVWA /vulnerabilities/xss_r/ | screenshots/07-xss-popup.png, 07-burp-xss-history.png |
| F7 | Weak credential admin / password | High | DVWA /vulnerabilities/brute/ | screenshots/07-burp-intruder-results.png, 07-brute-force-success.png |
| F8 | SQL injection in login form (error-based) | High | Mutillidae login.php | screenshots/07-mutillidae-sqli-error.png |
| F9 | Telnet service observed (unencrypted protocol) | Medium | Port 23/tcp | scans/03-services.nmap (service detection) |
| F10 | SMB message signing disabled | Medium | Ports 139, 445 | scans/03-services.nmap |
| F11 | HTTP TRACE method enabled | Low | Port 80/tcp | scans/04-vuln.nmap |
| F12 | Possible CSRF forms (not confirmed) | Informational | Port 80/tcp | scans/04-vuln.nmap (needs manual check) |
| F13 | MySQL root account accepts connections without a password | High | Port 3306/tcp | scans/05-mysql-auth-check.txt |

Not confirmed:
- Login bypass via SQL injection on Mutillidae (see notes/mutillidae-login-bypass.md)
- Account lockout on DVWA brute force (not tested; only six attempts sent)
- Samba 3.0.20 weakness (version-based only, not confirmed by scan)

Scan files:
- scans/01-host-discovery: host confirmed up at 192.168.56.129
- scans/02-all-ports: 14 open TCP ports
- scans/03-services: service and version detection
- scans/04-vuln: vulnerability scripts (local only; no internet CVE lookup)
