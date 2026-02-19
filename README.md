# Cybersecurity Home Lab Project

## Overview
This project documents the design and implementation of a virtualized cybersecurity lab environment used to simulate both offensive and defensive security operations in a controlled setting.

The lab was built to strengthen practical skills in vulnerability assessment, system hardening, log analysis, and incident response.

---

## Lab Architecture

**Environment Components:**
- Kali Linux (Attacker Machine)
- Ubuntu Server (Hardened Target)
- Metasploitable 2 (Intentionally Vulnerable System)
- Isolated Internal Virtual Network

All systems were deployed using VirtualBox/VMware and configured on an isolated network to ensure safe testing.

---

## Objectives

- Perform vulnerability scanning and service enumeration
- Exploit known vulnerabilities in a controlled lab environment
- Monitor authentication logs for suspicious activity
- Implement defensive controls against brute-force attacks
- Document findings and remediation steps

---

## Tools & Technologies Used

- Nmap
- Metasploit
- Wireshark
- Fail2Ban
- UFW (Uncomplicated Firewall)
- Linux CLI
- VirtualBox / VMware

---

## Offensive Security Activities

- Conducted service detection using Nmap
- Identified exposed services and outdated software versions
- Exploited known vulnerabilities using Metasploit modules
- Documented impact and remediation strategies

See: `offensive-security.md`

---

## Defensive Security Activities

- Generated simulated brute-force login attempts
- Monitored `/var/log/auth.log` for failed authentication patterns
- Identified indicators of compromise (IOCs)
- Implemented Fail2Ban to mitigate credential attacks
- Documented incident response workflow

See: `defensive-security.md`

---

## Skills Demonstrated

- Vulnerability assessment
- Exploit research and execution (controlled lab environment)
- Log analysis and authentication monitoring
- Credential hardening
- Firewall configuration
- Incident documentation
- Virtual network isolation

---

## Lessons Learned

This project reinforced the importance of:
- Proper service configuration
- Continuous monitoring of authentication logs
- Layered defensive strategies
- Documentation during incident response

---

## Disclaimer

All activities were conducted in a controlled, isolated virtual lab environment for educational purposes only.
No unauthorized systems were accessed.
