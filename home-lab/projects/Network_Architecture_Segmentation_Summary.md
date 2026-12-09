---
title: Network Architecture and Segmentation
permalink: /home-lab/projects/network-segmentation/
---

# Cybersecurity Home Lab Report

**Project Title:** Network Architecture & Segmentation (Pre Security: Intro to LAN)  
**Project Status:** Completed  
**Primary Focus:** Network Analysis / Network Architecture  

---

## 1. Project Objective
Analyze Local Area Network (LAN) topologies, switching and routing behavior, and interactive network diagrams while practicing conceptual VLAN segmentation and isolated network design.

This exercise addresses the operational need to separate network zones so that a compromise in one segment cannot easily spread across the entire infrastructure (limiting lateral movement).

---

## 2. Lab Environment
- **Host Operating System:** Windows 11 Home 25H2 (Lenovo IdeaPad S340)
- **Virtualization Platform:** Oracle VirtualBox 7.2.20
- **Guest Operating System:** Kali Linux (Linux / Debian 64-bit) — VM Name: `Training Labs`
- **Tools and Applications:** TryHackMe Pre Security: Intro to LAN interactive lab environment, OpenVPN
- **Network Configuration:** NAT network adapter with OpenVPN (`tun0`) tunnel to TryHackMe lab environment
- **Hardware or Resource Requirements:** 4 GB RAM, 2 CPU cores, 25 GB dynamically allocated virtual disk on internal SSD

---

## 3. Implementation
1. Accessed the TryHackMe *Pre Security: Intro to LAN* lab from the `Training Labs` VM environment.
2. Reviewed and analyzed LAN topologies and interactive network diagrams to trace how switches and routers forward traffic within and between networks.
3. Practiced designing conceptual VLAN segmentation and isolated network zones to separate systems by function and trust level.

---

## 4. Evidence & Observations
- **System behavior:** Interactive network diagrams illustrated how switching operates within a local broadcast domain while routing governs communication across separate network segments.
- **Observations:** Dividing a physical network into logical VLANs isolates traffic paths and prevents unrestricted host-to-host communication across zones.

---

## 5. Analysis & Findings
- **Did the project work as expected?** Yes. The topology analysis and segmentation exercises demonstrated the mechanics of LAN communication and logical isolation.
- **What did the results demonstrate?** Without segmentation, hosts on a flat LAN can communicate directly, increasing blast radius during an incident. Conceptual VLAN segmentation and isolated network design restrict traffic paths and limit lateral movement.

---

## 6. Security Operations Relevance
Network architecture and segmentation knowledge is essential for SOC L1/L2 analysts during alert triage and incident response. When reviewing network diagrams or investigating an alert, analysts rely on VLAN boundaries and routing paths to determine whether a compromised host can reach critical assets, identify exposed services, and recommend containment actions such as network isolation.

---

## 7. Troubleshooting
No specific technical errors or blockers were recorded during this lab exercise.

---

## 8. Lessons Learned
- **Technical skills developed:** Interpreting LAN topologies and network diagrams, distinguishing switching vs. routing roles, and applying conceptual VLAN segmentation to reduce lateral movement risk.
- **Future improvements:** Build a multi-VM internal network segment in VirtualBox to test inter-VLAN routing and access control lists in a live packet-capture environment.

---

## Project Summary
Completed the *Network Architecture & Segmentation (Pre Security: Intro to LAN)* lab from the `Training Labs` VM environment. Analyzed LAN topologies, switching/routing behavior, and interactive network diagrams, and practiced conceptual VLAN segmentation and isolated network design to limit lateral movement.

---

## Supporting Materials
- `Network_Architecture___Segmentation_Completed_Lab.md`
- `VM_Lab_build_specs.md`
- `template_Cybersecurity_Home_Lab_Report.txt`
