---
title: Packet Inspection with Wireshark
permalink: /home-lab/projects/wireshark-packet-inspection/
---

# Cybersecurity Home Lab Report

**Project Title:** Packet Inspection (Wireshark)  
**Project Status:** Completed  
**Primary Focus:** Network Analysis  

---

## 1. Project Objective
Capture live lab network traffic on the OpenVPN `tun0` interface using Wireshark and inspect and compare encrypted versus unencrypted traffic to establish a baseline for SOC traffic triage.

This exercise addresses the operational need for SOC analysts to distinguish between cleartext and encrypted communications when investigating network alerts, credential exposure, or anomalous traffic.

---

## 2. Lab Environment
- **Host Operating System:** Windows 11 Home 25H2 (Lenovo IdeaPad S340)
- **Virtualization Platform:** Oracle VirtualBox 7.2.20
- **Guest Operating System:** Kali Linux (Linux / Debian 64-bit) — VM Name: `Training Labs`
- **Tools and Applications:** Wireshark, OpenVPN
- **Network Configuration:** NAT network adapter with active OpenVPN (`tun0`) tunnel to TryHackMe lab targets
- **Hardware or Resource Requirements:** 4 GB RAM, 2 CPU cores, 25 GB dynamically allocated virtual disk on internal SSD

---

## 3. Implementation
1. Established an active OpenVPN connection (`tun0`) from the Kali Linux `Training Labs` VM to the TryHackMe lab environment.
2. Launched Wireshark inside the Kali Linux guest and selected the `tun0` interface to capture live lab traffic rather than the underlying NAT adapter.
3. Generated and captured lab traffic over `tun0`, then inspected packet payloads to compare encrypted transmissions against unencrypted (cleartext) traffic.

---

## 4. Evidence & Observations
- **System behavior:** Capturing on the `tun0` interface exposed the unencapsulated lab traffic flowing between the Kali VM and TryHackMe targets.
- **Observations:** Packet inspection clearly differentiated encrypted traffic (unreadable payload/ciphered data) from unencrypted traffic (human-readable protocol headers and payload data), establishing a practical baseline for traffic triage.

---

## 5. Analysis & Findings
- **Did the project work as expected?** Yes. Targeting `tun0` in Wireshark successfully captured live lab traffic for inspection.
- **What did the results demonstrate?** Selecting the correct capture interface (`tun0` vs. `eth0`) is critical in VPN-connected environments to observe actual lab communications. Comparing encrypted and unencrypted traffic demonstrates how cleartext protocols expose sensitive data while encrypted protocols limit payload visibility to metadata and handshake details.

---

## 6. Security Operations Relevance
Packet inspection is a core SOC analyst skill for validating alerts, confirming data exfiltration, and identifying insecure cleartext protocols (such as HTTP, FTP, or Telnet) on the network. Knowing how to isolate the right interface and distinguish encrypted from unencrypted payloads speeds up traffic triage during incident investigations.

---

## 7. Troubleshooting
No specific technical errors or blockers were recorded during this lab exercise; targeting `tun0` directly avoided capturing only outer encapsulated OpenVPN packets on the primary physical/NAT interface.

---

## 8. Lessons Learned
- **Technical skills developed:** Selecting VPN virtual interfaces (`tun0`) for packet capture in Wireshark, capturing live traffic, and comparing encrypted vs. unencrypted packet payloads.
- **Future improvements:** Practice applying Wireshark display filters (e.g., by protocol, IP, or port), following TCP streams, and analyzing TLS handshakes and Nmap scan signatures in captured `.pcap` files.

---

## Project Summary
Completed the *Packet Inspection (Wireshark)* lab on the `Training Labs` Kali Linux VM. Targeted the OpenVPN `tun0` interface to capture live TryHackMe lab traffic and compared encrypted versus unencrypted transmissions to build a foundational baseline for SOC traffic triage.

---

## Supporting Materials
- `Packet_Inspection_Wireshark_Completed_Lab.md`
- `VM_Lab_build_specs.md`
- `template_Cybersecurity_Home_Lab_Report.txt`
