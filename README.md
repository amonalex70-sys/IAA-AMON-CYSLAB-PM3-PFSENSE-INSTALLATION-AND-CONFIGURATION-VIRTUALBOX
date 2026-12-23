 <div align="center">

# pfSense Installation and Configuration in VirtualBox

**Deploying and configuring pfSense Firewall in Oracle VirtualBox, focusing on WAN/LAN interfaces, network segmentation, and firewall administration.**

<p align="center">
  <img src="https://img.shields.io/badge/Project-pfSense%20Firewall-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/VirtualBox-v7.2.20-0070C0?style=flat-square&labelColor=000000&logo=virtualbox&logoColor=white" />
  <img src="https://img.shields.io/badge/Firewall-pfSense-C00000?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Kali%20Linux-v2026.3-E87500?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/WAN-10.0.0.0%2F24-238F89?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/LAN-10.0.10.0%2F24-238F89?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Focus-Network%20Security-C00000?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Technology-Virtualization-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Platform-GitHub-404040?style=flat-square&labelColor=0070C0&logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/Institution-IAA-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Facilitator-Abran%20David-404040?style=flat-square&labelColor=0070C0" />
  <img src="https://img.shields.io/badge/Mentor-Waqas%20Karim%20(CCIE)-C00000?style=flat-square" />
</p>

</div>

## 🛠️ pfSense deployment and configuration overview

This project deploys pfSense as a virtual firewall in Oracle VirtualBox to establish a practical network security lab.

The lab uses separate WAN and LAN interfaces to manage traffic between external and internal networks. The WAN interface connects to the upstream VirtualBox NAT Network, while the LAN interface connects to an isolated Internal Network for trusted virtual machines.

The project explores core firewall concepts, including stateful packet inspection, Network Address Translation (NAT), traffic filtering, and rule-based access control. It also provides hands-on experience in firewall configuration, network segmentation, and security administration within a controlled virtual environment.

The overall objective is to develop practical knowledge of firewall technologies and their role in protecting network infrastructure.

## 🎯 Lab implementation objectives

The main objectives of this lab are to:

- Deploy and configure pfSense as a virtual firewall using Oracle VirtualBox.
- Configure separate VirtualBox network adapters for WAN and LAN connectivity, assigning each interface to its respective virtual network.
- Configure WAN and LAN interfaces to establish network connectivity.
- Create and configure VLAN10, VLAN20, VLAN30, and VLAN99 for network segmentation.
- Configure DHCP and DNS services to support IP address allocation and internal name resolution.
- Implement firewall rules to control inter-VLAN communication and enforce network access policies.
- Integrate RADIUS authentication with Active Directory for centralized authentication.
- Configure Captive Portal to manage guest network access.
- Implement NAT and QoS to manage network traffic and prioritize VoIP communication.
- Monitor firewall activity, analyze security logs, and perform network connectivity and security testing.
- Configure firewall backups and recovery procedures to support system maintenance.

## 🛡️ Lab Purpose and Security Scope

This lab provides a controlled virtual environment for studying network security, firewall administration, and infrastructure protection.

It supports hands-on practice in the following areas:

- Network segmentation and traffic isolation.
- Firewall rule configuration and access control.
- Stateful packet inspection and traffic filtering.
- Network Address Translation (NAT) and traffic management.
- DHCP, DNS, and network service configuration.
- Centralized authentication and guest network access.
- Network traffic monitoring and security log analysis.
- Firewall testing, backup, and recovery procedures.

**⚠️ Security Notice:** All configurations and security tests must remain within the authorized lab environment or be performed on systems for which explicit permission has been granted. Unauthorized access, modification, or testing of external systems and networks is prohibited.

## ⚙️ Lab infrastructure and system specifications

| 🧩 Component | ⚙️ Configuration |
|---|---|
| 🖥️ Host Operating System | Kali Linux 2026.3 |
| 🧠 Host RAM | 8 GB |
| ⚡ Processor | Intel Core i5 |
| 🧰 Virtualization Platform | Oracle VirtualBox 7.2.20 |
| 🔥 Firewall Operating System | pfSense |
| 🌐 WAN Network Mode | NAT Network |
| 📡 WAN Network Address | 10.0.0.0/24 |
| 🔄 WAN Address Assignment | DHCP |
| 🌐 LAN Network Mode | Internal Network |
| 📍 LAN IPv4 Address | 10.0.10.1/24 |
| 📡 LAN Network Address | 10.0.10.0/24 |
| 🖥️ Firewall Hostname | pfsense |
| 🔐 Management Interface | WebConfigurator (HTTPS) |
