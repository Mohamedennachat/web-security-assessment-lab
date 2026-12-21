# Web Application and Network Security Assessment: Metasploitable 2 Lab

## 1. Executive summary

This assessment tested a deliberately vulnerable server, Metasploitable 2 at 192.168.56.129, on an isolated VMware Host-only network. The target has no real users or business data and no route to the internet. The goal was to practise identifying, verifying, and documenting common security weaknesses in network services and web applications.

The assessment recorded 12 issues. One is rated Critical and five are rated High: a backdoored FTP service, a remote command execution flaw in the distcc service, SQL injection in the DVWA web application, reflected cross-site scripting, a weak administrator password accepted by a web login, and SQL injection in the Mutillidae login form. The remaining issues are rated Medium, Low, or Informational and include an outdated SSL protocol, anonymous FTP access, disabled SMB message signing, and an HTTP TRACE method. Severity ratings are assigned by this project based on the potential impact in this lab, not an official scoring standard.

The highest-priority fixes are to remove or replace the vulnerable FTP and distcc services, parameterise all database queries, encode user input in web output, and enforce strong passwords. A login bypass through SQL injection on Mutillidae was attempted but not confirmed, and it is documented separately as an open i

## 2. Scope and rules of engagement

This assessment was limited to one target: the Metasploitable 2 virtual machine at 192.168.56.129, attached to a VMware Host-only network (VMnet1, subnet 192.168.56.0/24). The tester built and controls this machine, and all testing took place inside a private lab with no route to external networks. The tester's home network and the internet were out of scope. Kali's NAT interface was used only for software updates and for pushing project files to GitHub, and it was never used as a scan source.

Testing followed a set of rules. Only the single target address was scanned. Nmap was run from the Kali host against that address, and no other hosts were probed. Vulnerability detection used Nmap's built-in scripts, which verify a weakness by running a harmless command such as id and reading the output. No interactive shells were opened, no exploit payloads were deployed, and no files on the target were modified or deleted. Web testing was limited to the DVWA and Mutillidae applications on the target. Password guessing was limited to a short list of six common passwords against one account, so the test shows that a weak password was accepted but does not measure lockout or rate-limiting behaviour. Testing was performed during a single session, with the target reset to its default database state where noted.

## 3. Lab environment and methodology

## 4. Findings summary

## 5. Detailed findings

## 6. Limitations and unconfirmed items

## 7. Remediation priorities

## 8. Conclusion

## Appendix A: Scan files

## Appendix B: Screenshot index
