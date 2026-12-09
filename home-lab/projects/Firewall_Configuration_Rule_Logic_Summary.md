---
title: Firewall Configuration and Rule Logic
permalink: /home-lab/projects/firewall-configuration/
---

# Cybersecurity Home Lab Report

**Project Title:** Firewall Configuration & Rule Logic (Pre Security: Firewalls)  
**Project Status:** Completed  
**Primary Focus:** Network Analysis / Perimeter Defense  

---

## 1. Project Objective
Practice configuring ingress and egress firewall filtering rules to permit or deny network traffic by IP address, port, and protocol, and map how firewall policies enforce network boundaries and affect active reconnaissance.

This exercise addresses the operational need to control inbound and outbound traffic at network perimeters and understand how rule logic shapes both defensive posture and attacker visibility.

---

## 2. Lab Environment
- **Host Operating System:** Windows 11 Home 25H2 (Lenovo IdeaPad S340)
- **Virtualization Platform:** Oracle VirtualBox 7.2.20
- **Guest Operating System:** Kali Linux (Linux / Debian 64-bit) — VM Name: `Training Labs`
- **Tools and Applications:** TryHackMe Pre Security: Firewalls interactive lab environment, OpenVPN
- **Network Configuration:** NAT network adapter with OpenVPN (`tun0`) tunnel to TryHackMe lab environment
- **Hardware or Resource Requirements:** 4 GB RAM, 2 CPU cores, 25 GB dynamically allocated virtual disk on internal SSD

---

## 3. Implementation
1. Accessed the TryHackMe *Pre Security: Firewalls* lab from the `Training Labs` VM environment.
2. Configured ingress (inbound) and egress (outbound) filtering rules specifying action (permit/deny), IP address, port, and protocol.
3. Evaluated how rule ordering and policy definitions enforce network boundaries and restrict unauthorized traffic flows.

---

## 4. Evidence & Observations
- **System behavior:** Traffic matching configured permit/deny rules was selectively allowed or blocked across the network boundary based on IP address, port, and protocol criteria.
- **Observations:** Firewall policies directly dictated which services remained reachable and altered the observable results of active reconnaissance probes.

---

## 5. Analysis & Findings
- **Did the project work as expected?** Yes. The configured ingress and egress rules enforced the intended traffic restrictions.
- **What did the results demonstrate?** Granular rule logic—filtering by IP, port, and protocol in both inbound and outbound directions—is essential for minimizing exposed services and disrupting unauthorized reconnaissance or outbound command-and-control paths.

---

## 6. Security Operations Relevance
For SOC analysts, understanding firewall rule logic is critical when triaging perimeter alerts, investigating blocked vs. allowed connections, and verifying whether an exposed port is intentionally permitted or a policy misconfiguration. Ingress rules limit initial access and reconnaissance, while egress filtering helps detect and contain unauthorized outbound data transfers or reverse shells.

---

## 7. Troubleshooting
No specific technical errors or blockers were recorded during this lab exercise.

---

## 8. Lessons Learned
- **Technical skills developed:** Configuring ingress and egress filtering rules by IP address, port, and protocol; mapping how firewall boundaries constrain active reconnaissance.
- **Future improvements:** Practice writing host-based firewall rules (such as `ufw` or `iptables`) directly inside a Linux VM and validating rule enforcement using Nmap and Wireshark captures.

---

## Project Summary
Completed the *Firewall Configuration & Rule Logic (Pre Security: Firewalls)* lab using the `Training Labs` VM environment. Practiced creating ingress and egress rules based on IP address, port, and protocol, demonstrating how well-defined firewall policies enforce network boundaries and directly impact active reconnaissance.

---

## Supporting Materials
- `Firewall_Configuration___Rule_Logic_Completed_Lab.md`
- `VM_Lab_build_specs.md`
- `template_Cybersecurity_Home_Lab_Report.txt`
