---
title: Independent VM Lab Build
permalink: /home-lab/projects/vm-lab-build/
---

# Cybersecurity Home Lab Report

**Project Title:** Independent VM Lab Build (Training Labs)  
**Project Status:** Completed  
**Primary Focus:** Network Analysis / Virtualization & Hybrid Lab Infrastructure  

---

## 1. Project Objective
Build a dedicated, resource-efficient virtualized cybersecurity training environment that bridges hands-on Junior SOC Analyst workflows with CompTIA Security+ exam objectives across core domains—including network infrastructure, segmentation, firewall rules, traffic analysis, IAM, and incident response.

The lab addresses the operational need for an isolated, repeatable testing environment that pairs local offensive and defensive tooling inside a Kali Linux VM with cloud-hosted target machines on TryHackMe over an encrypted OpenVPN tunnel.

---

## 2. Lab Environment
- **Host Operating System:** Windows 11 Home 25H2 (Lenovo IdeaPad S340)
- **Virtualization Platform:** Oracle VirtualBox 7.2.20 (Type-2 hypervisor)
- **Guest Operating System:** Kali Linux (Linux / Debian 64-bit) — VM Name: `Training Labs`
- **Tools and Applications:** Nmap, Wireshark, OpenVPN, VirtualBox Guest Additions
- **Network Configuration:** NAT network adapter for isolated outbound internet access, paired with an OpenVPN (`tun0`) interface connecting the local Kali VM directly to the TryHackMe lab network
- **Hardware or Resource Requirements:**
  - **Host CPU & RAM:** Intel Core i7-1065G7 @ 1.30 GHz, 20.0 GB RAM, hardware virtualization enabled in BIOS
  - **Host Storage Strategy:** 237 GB internal SSD (reserved for VM fast I/O) with host documents and desktop files offloaded to a 3.63 TB external drive (`D:`)
  - **VM Allocation:** 4,096 MB (4 GB) RAM, 2 CPU cores, 25 GB dynamically allocated virtual disk on the internal SSD

---

## 3. Implementation
1. Enabled hardware virtualization in the host BIOS on the Lenovo IdeaPad S340.
2. Offloaded host user documents and desktop files from the 237 GB internal SSD to the 3.63 TB external drive (`D:`) to preserve fast I/O and maintain a lean footprint for the VM disk.
3. Installed Oracle VirtualBox 7.2.20 and created a dedicated 64-bit Debian/Kali Linux VM named **Training Labs** with 4 GB RAM, 2 CPU cores, a 25 GB dynamically allocated virtual disk, and a NAT network adapter.
4. Installed VirtualBox Guest Additions and configured multi-display support for a three-monitor workstation setup.
5. Configured OpenVPN (`tun0`) inside the Kali Linux guest to establish an encrypted tunnel to the TryHackMe cloud lab network.

---

## 4. Evidence & Observations
- **System behavior:** The Kali Linux VM operated smoothly within the 4 GB RAM and 2 CPU core allocation without causing host bottlenecks during active lab exercises, while preserving host SSD performance.
- **Configuration & setup:** All core pre-loaded tooling (Nmap, Wireshark, OpenVPN) and multi-monitor Guest Additions integration functioned as intended across the hybrid local-to-TryHackMe setup.

---

## 5. Analysis & Findings
- **Did the project work as expected?** Yes. The hybrid architecture successfully connected local Kali Linux tooling to remote TryHackMe targets via the `tun0` VPN interface.
- **What did the results demonstrate?** Careful host storage offloading and balanced VM resource allocation (4 GB RAM / 2 cores) allow a standard consumer laptop to run a responsive, isolated security lab alongside a multi-monitor workflow.
- **Challenges occurred:** Initial setup encountered multi-monitor integration needs, VM window mouse capture lock-in, and a keyboard layout mismatch during installation password entry.

---

## 6. Security Operations Relevance
A properly isolated, reproducible lab environment is foundational to SOC readiness and security testing. Separating lab tooling into a NAT-isolated guest OS with an explicit VPN tunnel (`tun0`) mirrors real-world segmentation practices—preventing accidental exposure of the host workstation while enabling controlled packet capture, active reconnaissance, and defensive analysis.

---

## 7. Troubleshooting
- **Multi-Monitor Integration:** Installed VirtualBox Guest Additions and enabled multi-display support so the VM integrated cleanly into a three-monitor workstation setup.
- **Mouse Capture Lock-In:** Resolved cursor trapping inside the VM window using the VirtualBox Host Key (Right Control).
- **Keyboard Layout Mismatch:** Resolved an initial installation password-matching error caused by keyboard layout discrepancies by using temporary standard alphanumeric credentials during setup.

---

## 8. Lessons Learned
- **Technical skills developed:** Type-2 hypervisor provisioning, VM resource balancing, storage I/O management, Guest Additions configuration, and hybrid VPN lab networking.
- **Future improvements:** Consider taking baseline VM snapshots prior to major tooling changes or exercises to enable rapid rollback, and document standardized OpenVPN connectivity checks for future lab sessions.

---

## Project Summary
Built and verified the **Training Labs** Kali Linux virtual machine on Oracle VirtualBox 7.2.20 (Windows 11 Home 25H2 host) as the foundational platform for subsequent Security+ and SOC analyst labs. By balancing VM resource allocation (4 GB RAM, 2 CPU cores, 25 GB dynamic disk on internal SSD) and connecting to TryHackMe over an encrypted OpenVPN (`tun0`) tunnel, the environment provided a stable, isolated workspace after resolving display, mouse-capture, and keyboard-layout issues.

---

## Supporting Materials
- `VM_Lab_build_specs.md`
- `template_Cybersecurity_Home_Lab_Report.txt`
