---
title: Active Network Reconnaissance with Nmap
permalink: /home-lab/projects/network-reconnaissance-nmap/
---

# Cybersecurity Home Lab Report

**Project Title:** Active Network Reconnaissance (Nmap)  
**Project Status:** Completed  
**Primary Focus:** Network Analysis  

---

## 1. Project Objective
Perform active port and service enumeration against TryHackMe lab targets using Nmap from the Kali Linux VM to identify open ports, running services, and active protocols.

This exercise addresses the operational need to accurately map a target's exposed attack surface and troubleshoot false-negative scan results caused by host firewalls or VPN routing behavior.

---

## 2. Lab Environment
- **Host Operating System:** Windows 11 Home 25H2 (Lenovo IdeaPad S340)
- **Virtualization Platform:** Oracle VirtualBox 7.2.20
- **Guest Operating System:** Kali Linux (Linux / Debian 64-bit) — VM Name: `Training Labs`
- **Tools and Applications:** Nmap, OpenVPN
- **Network Configuration:** NAT network adapter with OpenVPN (`tun0`) tunnel to TryHackMe lab targets
- **Hardware or Resource Requirements:** 4 GB RAM, 2 CPU cores, 25 GB dynamically allocated virtual disk on internal SSD

---

## 3. Implementation
1. Connected the Kali Linux `Training Labs` VM to the TryHackMe lab network via the OpenVPN (`tun0`) interface.
2. Executed initial default Nmap port and service enumeration scans against the target machines.
3. Observed 100% packet loss during default host-discovery scans.
4. Re-ran Nmap scans with the `-Pn` flag to skip ICMP host discovery and probe target ports directly.

---

## 4. Evidence & Observations
- **Commands executed:** Default Nmap scan followed by Nmap scan using the `-Pn` flag (`nmap -Pn <target>`).
- **System behavior:** Initial default scans returned 100% packet loss, indicating targets were not responding to standard ICMP host-discovery probes. Applying `-Pn` bypassed the discovery check and enabled port and service enumeration.

---

## 5. Analysis & Findings
- **Did the project work as expected?** Yes, once the `-Pn` flag was applied.
- **What did the results demonstrate?** Default reconnaissance scans that rely on ICMP echo requests can falsely report targets as down when target-side ICMP blocking or VPN routing behavior drops discovery packets.
- **Security issues identified:** Demonstrated how relying solely on ICMP-based reachability checks can obscure exposed ports and services; direct port probing (`-Pn`) revealed the active attack surface behind ICMP-filtered perimeters.
- **Challenges occurred:** 100% packet loss on initial default scans due to target-side ICMP blocking and VPN routing behavior.

---

## 6. Security Operations Relevance
In real-world SOC operations and vulnerability assessments, analysts must understand how reconnaissance tools interact with perimeter controls. Recognizing that ICMP blocking does not equal host unavailability helps defenders avoid blind spots during asset discovery, while also helping SOC analysts recognize the signature of `-Pn` port probes in firewall and IDS/IPS logs when attackers bypass ping sweeps.

---

## 7. Troubleshooting
- **100% Packet Loss on Default Scans:** Diagnosed that target-side ICMP blocking and VPN routing behavior prevented standard host discovery from succeeding. Resolved by adding the `-Pn` flag to skip ICMP host discovery and probe ports directly.

---

## 8. Lessons Learned
- **Technical skills developed:** Port and service enumeration with Nmap, diagnosing packet loss across VPN tunnels, and applying host-discovery bypass flags (`-Pn`) appropriately.
- **Future improvements:** Practice combining `-Pn` with targeted timing templates, service version detection (`-sV`), and packet-level verification in Wireshark to observe how different Nmap scan types appear on the wire.

---

## Project Summary
Completed active network reconnaissance exercises against TryHackMe lab targets from the Kali Linux `Training Labs` VM over OpenVPN. Initial default Nmap scans experienced 100% packet loss due to target-side ICMP blocking and VPN routing behavior; applying the `-Pn` flag bypassed host discovery and successfully enumerated open ports, running services, and active protocols.

---

## Supporting Materials
- `Active_Network_Reconnaissance_Nmap_Completed_Lab.md`
- `VM_Lab_build_specs.md`
- `template_Cybersecurity_Home_Lab_Report.txt`
