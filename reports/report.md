# Web Application and Network Security Assessment: Metasploitable 2 Lab

Prepared by: Mohamed Ennachat
Testing dates: December 2026
Target: Metasploitable 2, 192.168.56.129
Context: Intentionally vulnerable lab system. All testing was performed on an isolated virtual network that the author built and controls.

## 1. Executive summary

This assessment tested Metasploitable 2, a deliberately vulnerable Linux server, at 192.168.56.129. The server was connected only to an isolated VMware Host-only network and was reachable from the attacking Kali Linux virtual machine. The aim was to identify, verify where possible, and document common weaknesses in network services and web applications, and to practise the reporting process.

The assessment recorded 13 issues. One is rated Critical, six are rated High, four are rated Medium, one is rated Low, and one is rated Informational. The Critical issue is a backdoor in the vsFTPd 2.3.4 FTP service. The High issues are a command execution flaw in the distcc service, SQL injection in the DVWA and Mutillidae web applications, reflected cross-site scripting in DVWA, a weak password on the DVWA administrator account, and a MySQL root account that accepts connections without a password. The Medium issues are an outdated SSL protocol on the mail service, anonymous FTP access, an exposed Telnet service, and disabled SMB message signing. The Low issue is the HTTP TRACE method. The Informational item is a possible cross-site request forgery weakness that was flagged by a script but not confirmed.

Severity ratings were assigned by the author based on the impact observed in this lab. They are not official CVSS scores, except where a scanning script reported a CVSS value. Section 3.3 explains the rating method.

The most important fixes are to remove the vsFTPd 2.3.4 and distcc services, set a password on the MySQL root account and restrict its network access, use parameterised database queries in the web applications, encode user input in page output, and enforce strong passwords with lockout controls. Section 7 gives the full priority order.

An attempt to bypass a login through SQL injection on Mutillidae was not confirmed. It is recorded as an open item in Section 6.

## 2. Scope and rules of engagement

The scope was a single target: the Metasploitable 2 virtual machine at 192.168.56.129. The machine has one network adapter, attached to a VMware Host-only network (VMnet1, subnet 192.168.56.0/24). No other address was scanned or tested.

The Kali Linux machine used for testing has two network adapters. The Host-only adapter, at 192.168.56.128, was the only one used for scanning and web testing. The NAT adapter provided internet access for software updates and for pushing project files to GitHub. It was not used as a source for any test against the target.

The following rules applied. Port and service scans used Nmap, including its default scripts and its vulnerability detection scripts. Some of these scripts confirm a weakness by running a harmless verification command, such as id, and reporting its output. The tester did not write or deploy exploit code and did not exploit any service manually. The commands run on the target's operating system were the verification commands built into the Nmap scripts, plus setup and connectivity checks made from the target's own console: logging in with the default administrator account documented for this system, checking its network address and testing connectivity. The target was also shut down, from the console or from VMware, to change its network adapter. No attack was carried out from those console sessions. Web and database access was limited to the testing described in Section 5.

Web testing was limited to the DVWA and Mutillidae applications on the target. The applications were set to their intentionally insecure levels: DVWA at Low security and Mutillidae at Security Level 0. Before testing, the DVWA and Mutillidae databases were reset to their default state. These resets changed application data on the target but did not change its operating system or services.

Password guessing was limited to six common passwords tried against one account, the DVWA admin account. The test shows that a weak password was accepted. It does not measure account lockout or rate limiting, because those were not tested.

Testing took place over several sessions in December 2026.

## 3. Lab environment and methodology

### 3.1 Lab environment

| Component | Details |
|---|---|
| Host system | Windows 11 Pro running VMware Workstation Pro |
| Attacking machine | Kali Linux 2026.4 (kernel 7.2.15). Two adapters: NAT for internet access, Host-only for the lab |
| Target machine | Metasploitable 2, one Host-only adapter, address 192.168.56.129 |
| Target operating system | Ubuntu-based Linux, kernel 2.6.24-16-server (from the login banner) |
| Web server | Apache 2.2.8 with PHP 5.2.4 (from the X-Powered-By response header) |
| Database server | MySQL 5.0.51a |
| Web applications | DVWA v1.0.7 (Low security), Mutillidae 2.1.19 (Security Level 0). TWiki and TikiWiki paths were also found but not tested. |
| Tools | Nmap 7.991, Burp Suite Community 2026.11.2, Firefox 153.0, MySQL command-line client, Git |

### 3.2 Methodology

The assessment followed seven phases in order.

| Phase | Activity | Command or tool |
|---|---|---|
| 1 | Host discovery | nmap -sn against 192.168.56.129 |
| 2 | Full TCP port scan | nmap -Pn -p- -T4 |
| 3 | Service and version detection | nmap -Pn -sV -sC on the 14 open ports |
| 4 | Vulnerability scripts | nmap -Pn -sV --script vuln on the same 14 ports |
| 5 | Web application testing | Firefox through the Burp Suite proxy (127.0.0.1:8080), with scope limited to 192.168.56.129 |
| 6 | Verification and targeted testing | Burp Repeater, Burp Intruder (Sniper attack, six passwords), and the MySQL client for a root account check |
| 7 | Documentation | Scan files, screenshots, and notes, committed to a Git repository |

Host discovery found the target online with a VMware network address. The full port scan found 14 open TCP ports: 21, 22, 23, 25, 53, 80, 111, 139, 445, 514, 2121, 3306, 3632, and 5900. UDP ports were not scanned (see Section 6).

### 3.3 Rating method

Severity ratings reflect the author's judgement of the impact observed in this lab. The levels are as follows. Critical means a weakness that allows root-level command execution, or full control of the system, without valid credentials. High means a weakness that gives unauthorised access to data, command execution as a limited user, or access to a protected function. Medium means a weakness that exposes data or traffic to interception, or relies on an obsolete protocol, under specific conditions. Low means a weakness with limited direct impact. Informational means an observation that needs further review. The same issue on a production system could be rated differently.

## 4. Findings summary

| ID | Finding | Severity | Location |
|---|---|---|---|
| F1 | vsFTPd 2.3.4 backdoor (CVE-2011-2523) | Critical | Port 21/tcp |
| F2 | distccd command execution (CVE-2004-2687) | High | Port 3632/tcp |
| F3 | SSLv2 enabled, with DROWN exposure (CVE-2016-0800) | Medium | Port 25/tcp |
| F4 | Anonymous FTP login allowed | Medium | Port 21/tcp |
| F5 | SQL injection in the DVWA user lookup | High | Port 80/tcp, /dvwa/vulnerabilities/sqli/ |
| F6 | Reflected cross-site scripting in DVWA | High | Port 80/tcp, /dvwa/vulnerabilities/xss_r/ |
| F7 | Weak password on the DVWA admin account | High | Port 80/tcp, /dvwa/vulnerabilities/brute/ |
| F8 | SQL injection in the Mutillidae login form (error-based) | High | Port 80/tcp, /mutillidae/index.php?page=login.php |
| F9 | Telnet service exposed | Medium | Port 23/tcp |
| F10 | SMB message signing disabled | Medium | Ports 139/tcp and 445/tcp |
| F11 | HTTP TRACE method enabled | Low | Port 80/tcp |
| F12 | Possible CSRF forms (not confirmed) | Informational | Port 80/tcp |
| F13 | MySQL root account accepts connections without a password | High | Port 3306/tcp |

## 5. Detailed findings

### F1: vsFTPd 2.3.4 backdoor (CVE-2011-2523)

Severity: Critical. Location: port 21/tcp. Evidence: scans/03-services.nmap (version), scans/04-vuln.nmap (script result).

The FTP service identified itself as vsFTPd 2.3.4. This release is publicly documented to contain a backdoor in the distributed package. The Nmap vulnerability script reported the service as VULNERABLE (Exploitable). The script's verification command returned uid=0(root) gid=0(root), which means commands run through the backdoor executed with root privileges. The tester did not run commands on this service manually.

Impact: As publicly documented for CVE-2011-2523, the backdoor is triggered by a crafted login and does not require a valid password. This was not tested. An attacker with network access to port 21 could therefore run commands as root. The script's result indicates this, and no further testing was performed.

Recommendation: Remove vsFTPd 2.3.4. Replace it with a maintained FTP server that supports encryption, or remove FTP entirely. Before the host is reused, check it for signs of compromise, because root-level access may have been possible.

### F2: distccd command execution (CVE-2004-2687)

Severity: High. Location: port 3632/tcp. Evidence: scans/03-services.nmap (version), scans/04-vuln.nmap (script result).

The service identified as distccd v1 (GNU 4.2.4). The vulnerability script reported it as VULNERABLE, with the CVE identifier and a CVSS score of 9.3 as reported by the script. The script's verification command returned uid=1(daemon) gid=1(daemon). The service was reachable from the lab network.

Impact: An attacker with network access to the service could run arbitrary commands as the daemon user. The script's result indicates this. The tester did not test what a further step could reach from that account.

Recommendation: Disable distccd if it is not needed. If it is needed, restrict it to trusted addresses (for example with the --allow option), and upgrade it to a supported version.

### F3: SSLv2 enabled, with DROWN exposure (CVE-2016-0800)

Severity: Medium. Location: port 25/tcp (Postfix smtpd). Evidence: scans/03-services.nmap (protocol and cipher list), scans/04-vuln.nmap (sslv2-drown script).

The mail service accepted SSLv2 connections and listed SSLv2 ciphers, including export-grade and RC4 and DES ciphers. The sslv2-drown script reported CVE-2016-0800 (DROWN) as VULNERABLE.

Impact: SSLv2 is obsolete. If a server's RSA key is also used by an SSLv2-capable service, an attacker who can capture encrypted traffic may be able to decrypt TLS sessions. No traffic was captured or decrypted during this assessment.

Recommendation: Disable SSLv2 and export-grade ciphers in Postfix. Disable RC4 and DES, and require TLS 1.2 or later. Do not reuse a certificate key on any service that still supports SSLv2.

### F4: Anonymous FTP login allowed

Severity: Medium. Location: port 21/tcp (same service as F1). Evidence: scans/03-services.nmap.

The ftp-anon script reported that anonymous login is allowed and returned FTP code 230, which indicates a successful login. The ftp-syst output reported that the control connection and the data connections are sent as plain text.

Impact: Anyone on the network can log in without a password and see whatever the anonymous account can access. Because the connection is unencrypted, any credentials sent over the service could be intercepted by someone observing the network. What the anonymous account could read or write was not tested.

Recommendation: Disable anonymous access. Use SFTP or FTPS for file transfer, and remove the plaintext FTP service.

### F5: SQL injection in the DVWA user lookup

Severity: High. Location: /dvwa/vulnerabilities/sqli/ on port 80/tcp, DVWA at Low security. Evidence: screenshots 07-sqli-error.png, 07-sqli-dump.png, 07-burp-sqli-history.png, 07-burp-repeater-sqli.png.

The User ID field is placed directly into a SQL query. Entering a single quote caused a MySQL syntax error to be shown on the page. Entering a condition that is always true returned five user records instead of one. Burp Suite recorded the requests. Burp Repeater resent the same request, and its response was 5,008 bytes, the same length recorded for that request in the Burp HTTP history.

Impact: An attacker can read database records that the application is meant to protect. The tester did not test whether data can be changed or deleted, and did not extract data beyond the user records shown.

Recommendation: Use parameterised queries (prepared statements) for all database access. Replace detailed database error messages with generic ones. Give the application's database account only the permissions it needs.

### F6: Reflected cross-site scripting in DVWA

Severity: High. Location: /dvwa/vulnerabilities/xss_r/ on port 80/tcp, DVWA at Low security. Evidence: screenshots 07-xss-popup.png, 07-burp-xss-history.png.

The name value submitted through the form is returned in the page without encoding. A script tag containing an alert call was reflected into the page and executed in the browser. An alert window appeared, showing the text XSS and the site address 192.168.56.129. Burp Suite recorded the request.

Impact: A malicious link could make a victim's browser run attacker-chosen script in the context of this site. Depending on the application, this can allow session theft, actions performed as the user, or a fake login form. Only the alert was tested.

Recommendation: Encode output for the HTML context where it is displayed. Validate input on the server. Set a Content Security Policy that restricts inline script. Mark session cookies as HttpOnly so script cannot read them.

### F7: Weak password on the DVWA admin account

Severity: High. Location: /dvwa/vulnerabilities/brute/ on port 80/tcp. Evidence: screenshots 07-burp-intruder-results.png, 07-brute-force-success.png.

The admin account accepts the password password, which is the documented default for DVWA. Burp Intruder, using a Sniper attack, tried six common passwords: 123456, admin, letmein, password1, password, and qwerty. Every response had HTTP status 200. The response for password was 4,986 bytes, while the other five were 4,920 bytes. The 4,986-byte response displayed the authenticated welcome message.

Impact: An attacker who guesses common passwords can take over this account, which is the administrator account of the DVWA application.

Recommendation: Change default credentials before any system is deployed. Enforce strong, unique passwords. Add account lockout or rate limiting, monitor failed logins, and require multi-factor authentication for administrator accounts.

Limitation: Lockout and rate limiting were not tested, because only six attempts were sent.

### F8: SQL injection in the Mutillidae login form

Severity: High. Location: /mutillidae/index.php?page=login.php on port 80/tcp, Security Level 0. Evidence: screenshot 07-mutillidae-sqli-error.png, notes/mutillidae-login-bypass.md.

Entering a single quote in the Name field caused a database error. The page displayed the full SQL statement, including the submitted username, the PHP file path, and a stack trace. A comment marker placed after the username was accepted by the database. This removed the password condition from the query, as shown by the change from a syntax error to a missing-table error. The database then failed because the accounts table does not exist in the metasploit database, even after a reset. A login bypass could therefore not be confirmed.

Impact: The login query is built from unfiltered user input, and detailed error messages show the query structure, file paths, and server details to any visitor. The injection point is confirmed. Its effect on authentication is not confirmed, and data access through this form was not tested.

Recommendation: Use parameterised queries for authentication. Turn off detailed error output on the web server and show generic error pages instead. Store passwords as salted hashes, not as values that can be matched through a query.

### F9: Telnet service exposed

Severity: Medium. Location: port 23/tcp. Evidence: scans/03-services.nmap (service detection).

Service detection identified Linux telnetd on port 23. No login was attempted.

Impact: Telnet sends all data, including passwords, without encryption. Anyone able to observe traffic between hosts on the network could read it. Only the exposure of the service was observed.

Recommendation: Disable Telnet. Use SSH with key-based authentication for remote administration.

### F10: SMB message signing disabled

Severity: Medium. Location: ports 139/tcp and 445/tcp. Evidence: scans/03-services.nmap (smb-security-mode script).

The smb-security-mode script reported that message signing is disabled. The same script connected using the guest account, which suggests that guest access is enabled. This was not investigated further.

Impact: Without message signing, SMB traffic can be altered in transit by someone on the same network. Whether this is possible in practice was not tested.

Recommendation: Require SMB signing on the server. Disable guest access, and limit each share to the users who need it.

### F11: HTTP TRACE method enabled

Severity: Low. Location: port 80/tcp, Apache. Evidence: scans/04-vuln.nmap (http-trace script).

The http-trace script reported that the TRACE method is enabled.

Impact: TRACE returns the headers of a request to the sender. On its own the impact is limited, but it can assist attacks that combine with other browser weaknesses.

Recommendation: Turn the method off in the Apache configuration (TraceEnable Off).

### F12: Possible CSRF forms (not confirmed)

Severity: Informational. Location: port 80/tcp. Evidence: scans/04-vuln.nmap (http-csrf script).

The http-csrf script flagged forms on TWiki and Mutillidae pages as possible cross-site request forgery weaknesses. The check is automated and was not confirmed by the tester.

Impact: If confirmed, a malicious page could cause a logged-in user's browser to submit these forms without the user's intent. This is not confirmed.

Recommendation: Review the flagged forms manually. Where a form changes state, add anti-CSRF tokens and check the Origin or Referer header on the server.

### F13: MySQL root account accepts connections without a password

Severity: High. Location: port 3306/tcp, MySQL 5.0.51a. Evidence: scans/05-mysql-auth-check.txt.

From the Kali host on the lab network, the MySQL command-line client connected as the root user without a password and listed seven databases: information_schema, dvwa, metasploit, mysql, owasp10, tikiwiki, and tikiwiki195. The client's default TLS negotiation failed against this server, so the connection was made with --skip-ssl.

Impact: Anyone who can reach port 3306 can log in as root without a password. This check listed the database names only. Reading table contents, including the DVWA and Mutillidae data, and changing data were not tested, although a root account normally has those privileges.

Recommendation: Set a strong password for the root account. Restrict remote root access, for example by binding MySQL to localhost or by using a firewall rule. Create a separate database account for each application with only the permissions it needs. Upgrade MySQL to a supported version that supports encrypted connections.

## 6. Limitations and unconfirmed items

The Mutillidae login bypass through SQL injection (F8) was not confirmed. After resets, the metasploit database still had no tables, so the accounts table that the login query needs was never available. The attempt and its results are recorded in notes/mutillidae-login-bypass.md.

Account lockout on the DVWA login (F7) was not tested, because only six attempts were sent.

Several services were identified only by version, and no script confirmed a weakness in them. These are OpenSSH 4.7p1 (port 22), ISC BIND 9.4.2 (port 53), Apache 2.2.8 (port 80), PHP 5.2.4, ProFTPD 1.3.1 (port 2121), VNC protocol 3.3 (port 5900), the Netkit rsh daemon (port 514), and Samba (ports 139 and 445). Older versions can have publicly documented weaknesses, but this assessment does not claim any CVE for them. For Samba, two SMB script checks did not confirm an issue: smb-vuln-ms10-054 returned false, and smb-vuln-ms10-061 returned an error and was inconclusive.

Two automated web checks, http-sql-injection and http-vuln-cve2017-1001000, failed to run. Automated web coverage is therefore incomplete, and the web findings rely on manual testing in Sections 5 (F5 to F8).

Vulnerability lookups against online CVE databases failed, because the scanning machine's internet access is intentionally limited. The vulnerability scan used only the scripts installed locally, so it may have missed issues and may have reported some that do not apply.

Only the TCP ports were scanned. Services that also use UDP, such as RPC and NFS on port 111 and 2049, may have UDP exposure that was not tested.

The F1 and F2 results come from the Nmap verification scripts. The tester did not reproduce either one manually.

Telnet (F9), SMB signing (F10), and HTTP TRACE (F11) were identified from scan output only. Their impact was not tested.

The isolation of the target was set up by configuration, with a single Host-only adapter. The isolation was not tested separately.

The TWiki and TikiWiki paths found by the scans were not tested.

Results describe one snapshot of an intentionally vulnerable system, after database resets. Ratings on a production system would differ.

## 7. Remediation priorities

| Priority | Action | Findings |
|---|---|---|
| 1 | Remove vsFTPd 2.3.4 and check the host for signs of compromise | F1 |
| 2 | Disable distccd, or restrict it to trusted hosts and upgrade it | F2 |
| 3 | Set a password for the MySQL root account, restrict its remote access, and create per-application accounts with minimum permissions | F13 |
| 4 | Use parameterised queries and generic error messages in both web applications | F5, F8 |
| 5 | Encode output in pages and add a Content Security Policy | F6 |
| 6 | Replace default passwords, enforce strong passwords, and add lockout and multi-factor authentication for administrators | F7 |
| 7 | Disable SSLv2 and weak ciphers in Postfix, and require TLS 1.2 or later | F3 |
| 8 | Disable anonymous FTP, and replace plaintext FTP and Telnet with SFTP and SSH | F4, F9 |
| 9 | Require SMB signing and disable guest access | F10 |
| 10 | Disable the TRACE method, and review and protect the flagged forms against CSRF | F11, F12 |
| 11 | Upgrade the outdated software listed in Section 6, and remove any services that are not needed | Section 6 |

## 8. Conclusion

The assessment found 13 issues on the target. The most serious are a backdoored FTP service that gives root-level access according to its verification output, a remote command execution flaw in distcc, and several SQL injection and authentication weaknesses that expose data and accounts. Most of these weaknesses are typical of an intentionally vulnerable system, but the same patterns appear in real systems: outdated software, default or weak credentials, unfiltered user input, detailed error messages, and services that are left running without need.

The project shows the full cycle of a security assessment: scoping, discovery, verification, documentation, and remediation advice. Where a result could not be confirmed, the report says so, and the open items are listed in Section 6.

## Appendix A: Scan and note files

| File | Contents |
|---|---|
| scans/01-host-discovery (.nmap, .gnmap, .xml) | Host discovery. Target online at 192.168.56.129 |
| scans/02-all-ports (.nmap, .gnmap, .xml) | Full TCP port scan. 14 open ports |
| scans/03-services (.nmap, .gnmap, .xml) | Service and version detection with default scripts |
| scans/04-vuln (.nmap, .gnmap, .xml) | Vulnerability scripts |
| scans/05-mysql-auth-check.txt | MySQL root connection check without a password (F13) |
| notes/evidence-log.md | Table linking each finding to its evidence |
| notes/mutillidae-login-bypass.md | Record of the blocked Mutillidae login bypass attempt |
| notes/lab-setup.md | Lab setup summary |

## Appendix B: Screenshot index

| File | Shows | Finding |
|---|---|---|
| screenshots/07-sqli-error.png | DVWA SQL injection: MySQL syntax error after a single quote | F5 |
| screenshots/07-sqli-dump.png | DVWA SQL injection: five user records returned | F5 |
| screenshots/07-burp-sqli-history.png | Burp HTTP history of the SQL injection requests | F5 |
| screenshots/07-burp-repeater-sqli.png | Burp Repeater response for the SQL injection request | F5 |
| screenshots/07-xss-popup.png | DVWA reflected XSS: alert window displayed | F6 |
| screenshots/07-burp-xss-history.png | Burp HTTP history of the XSS requests | F6 |
| screenshots/07-burp-intruder-results.png | Burp Intruder results with response lengths | F7 |
| screenshots/07-brute-force-success.png | Authenticated welcome response for the matching password | F7 |
| screenshots/07-mutillidae-sqli-error.png | Mutillidae login error showing the SQL statement | F8 |
EOF
