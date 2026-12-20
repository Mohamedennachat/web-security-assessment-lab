# Lab Setup

- Attacker: Kali Linux 2026.4 in VMware Workstation Pro on Windows 11
- Attacker network: eth0 on NAT (internet), eth1 on Host-only (lab)
- Target: Metasploitable 2 (intentionally vulnerable), 192.168.56.129
- Lab network: VMnet1 Host-only, 192.168.56.0/24, isolated from home network
- Rule: scans only target 192.168.56.129
