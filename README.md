 <div align="center">

# pfSense Installation and Configuration in VirtualBox

**Deploying and configuring pfSense Firewall in VirtualBox, focusing on WAN/LAN interfaces, network segmentation, and firewall administration.**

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

This project involves deploying pfSense as a virtual firewall, router, and RADIUS server in Oracle VirtualBox to establish a secure and manageable wireless network environment.

The lab uses separate WAN and LAN interfaces to provide external connectivity and an isolated internal network. The internal network is segmented into four VLANs: VLAN10 (Staff), VLAN20 (Students), VLAN30 (Guest), and VLAN99 (Management), providing logical separation of wireless network users and administrative traffic.

The project covers firewall rules for controlling network access, FreeRADIUS integration with Windows Active Directory for centralized authentication, and Captive Portal for guest access management. It also incorporates Network Address Translation (NAT) for internet connectivity and Quality of Service (QoS) to prioritize VoIP traffic.

The overall objective is to gain practical experience in securing, managing, and controlling wireless network access through firewall policies, network segmentation, centralized authentication, and traffic management.

## 🎯 Lab implementation objectives

The main objectives of this lab are to:

- Deploy pfSense as a virtual firewall, router, and RADIUS server in Oracle VirtualBox.
- Configure separate VirtualBox network adapters for WAN (NAT Network) and LAN (Internal Network) connectivity.
- Create and configure VLAN10 (Staff), VLAN20 (Students), VLAN30 (Guest), and VLAN99 (Management) for network segmentation.
- Implement firewall rules to control inter-VLAN communication and enforce network access policies.
- Install and configure FreeRADIUS and integrate it with Windows Active Directory for centralized authentication.
- Configure Captive Portal on the Guest VLAN to manage guest network access through voucher or social login authentication.
- Configure Network Address Translation (NAT) to provide internet connectivity to authorized network segments.
- Implement Quality of Service (QoS) to prioritize Voice over IP (VoIP) traffic.
- Monitor firewall activity, analyze security logs, and test network connectivity and access control.
- Configure firewall backup and recovery procedures to support system maintenance and restoration.
- Document the network architecture, firewall configurations, VLANs, authentication policies, and testing results in a technical report.

## 🛡️ Lab Purpose and Security Scope

This lab provides a controlled virtual environment for studying network security, firewall administration, and wireless network security.

It supports hands-on practice in the following areas:

- Network segmentation and traffic isolation using VLANs.
- Firewall configuration, traffic filtering, and access control.
- Stateful packet inspection and Network Address Translation (NAT).
- Network traffic management and Quality of Service (QoS).
- Centralized authentication using FreeRADIUS and Windows Active Directory.
- Wireless guest access management through Captive Portal.
- Network monitoring, traffic analysis, and security log management.
- Firewall security testing, backup, and recovery procedures.

**⚠️ Security Notice:** All configurations and security testing must remain within the authorized lab environment or be performed on systems for which explicit permission has been granted. Unauthorized access or testing of external networks is prohibited.

## Lab Infrastructure and System Specifications

| 🧩 Component | ⚙️ Configuration |
|---|---|
| 🖥️ Lab OS | Kali Linux 2026.3 |
| 🧠 Host RAM | 8 GB |
| ⚡ Processor | Intel Core i5 |
| 🧰 Virtualization Platform | Oracle VirtualBox 7.2.20 |
| 🔥 Firewall OS | pfSense |
| 🧠 Firewall VM RAM | 2096 MB |
| 🌐 WAN Network Mode | NAT Network |
| 📡 WAN Network | 10.0.0.0/24 |
| 🔄 WAN Address Assignment | DHCP |
| 🌐 LAN Network Mode | Internal Network |
| 📍 LAN IPv4 Address | 10.0.10.1/24 |
| 📡 LAN Network | 10.0.10.0/24 |
| 🖥️ Firewall Hostname | pfsense |


## ⚙️ pfSense installation and configuration steps

## Step 1: Add and Install pfSense in VirtualBox

The official pfSense AMD64 installation ISO was obtained from Netgate and mounted as virtual optical media on a newly provisioned Oracle VirtualBox virtual machine named `pfSense`. The VM was configured with a virtual hard disk and two virtual network interfaces designated for WAN and LAN connectivity before initiating the pfSense installation.

**Virtual Machine Specifications**

| Category | Specification |
|---|---|
| VM Name | `pfSense` |
| Guest Operating System | BSD |
| System Type | FreeBSD (64-bit) |
| Firewall Operating System | pfSense |
| Installation Media | AMD64 ISO |
| Virtual Disk | Virtual Hard Disk |
| Network Adapter 1 | NAT Network |
| Network Adapter 2 | Internal Network |

**⚠️ Caution:** After installation, remove the ISO image from **VirtualBox → Settings → Storage → Optical Drive → Remove Disk from Virtual Drive**. This prevents the VM from booting into the installer again and ensures it starts pfSense from the installed virtual hard disk. Reboot the VM after removing the ISO.

<img width="1416" height="789" alt="pfsense-Virtual-box-configuration" src="https://github.com/user-attachments/assets/1f6343c3-edf6-425a-a0b1-8d88dc80979e" />

## Step 2: Configure WAN and LAN Interfaces

During pfSense interface assignment, the two virtual network adapters were identified as follows:

| pfSense Interface | VirtualBox Adapter | Network Mode | Configuration |
|---|---|---|---|
| `em0` (WAN) | Adapter 1 | NAT Network | DHCP |
| `em1` (LAN) | Adapter 2 | Internal Network | `10.0.10.1/24` |

em0 is the WAN Ethernet interface, connected to the VirtualBox NAT Network for external connectivity. em1 is the LAN Ethernet interface, connected to the Internal Network for internal device communication and pfSense administration.

After assigning and configuring both interfaces, pfSense was ready for further configuration through the WebConfigurator at `https://10.0.10.1`.

<img width="925" height="613" alt="WAN_LAN-interface" src="https://github.com/user-attachments/assets/374606f8-2836-4642-95cb-35004ef13022" />

## Step 3: Access pfSense WebConfigurator

The pfSense WebConfigurator was accessed through a browser at `https://10.0.10.1` using the default administrator credentials.

- **Username:** `admin`
- **Password:** `pfsense`

The initial Setup Wizard was completed, and the default administrator password was changed to secure firewall management.

<img width="1366" height="741" alt="pfSense-webInterface" src="https://github.com/user-attachments/assets/563bd4a2-1024-4e60-8921-2e8c6dcc4fb4" />

## Step 4: Configure VLAN Segmentation and Interface Assignment

Four IEEE 802.1Q VLANs were configured on `em1` (LAN) as the parent interface to provide Layer 2 network segmentation. Each VLAN was subsequently assigned as a logical interface in pfSense through **Interfaces → Assignments → Interface Assignments** and given a descriptive name for network identification and administration.

**VLAN Configuration**

| Parent Interface | VLAN ID (Tag) | Priority | Assigned Interface | Network Segment |
|---|---:|---|---|---|
| `em1` (LAN) | 10 | Default | STAFF | Staff |
| `em1` (LAN) | 20 | Default | STUDENTS | Students |
| `em1` (LAN) | 30 | Default | GUEST | Guest |
| `em1` (LAN) | 99 | Default | MANAGEMENT | Management |

The VLAN interfaces were saved and applied, making them available for subsequent IP addressing, DHCP, and firewall rule configuration.

<img width="1368" height="624" alt="Vlan-assignment " src="https://github.com/user-attachments/assets/c0ffd96c-1b2f-4238-92ca-6cd4159c3557" />

## Step 5: Configure Static IPv4 Addresses for VLAN Interfaces

Static IPv4 addresses were assigned to the four VLAN interfaces, with each address serving as the default gateway for its respective network segment.

**VLAN IP Addressing Scheme**

| VLAN ID | Interface | Network Segment | Gateway Address | Subnet |
|---|---|---|---|---|
| 10 | STAFF | Staff | `10.0.20.1/24` | `10.0.20.0/24` |
| 20 | STUDENTS | Students | `10.0.30.1/24` | `10.0.30.0/24` |
| 30 | GUEST | Guest | `10.0.40.1/24` | `10.0.40.0/24` |
| 99 | MANAGEMENT | Management | `10.0.50.1/24` | `10.0.50.0/24` |

Each interface was enabled and configured with **Static IPv4** under its respective interface settings. The changes were saved and applied.

These gateway addresses provide routing for devices within their respective VLANs, while the separate `/24` subnets maintain network segmentation.
## Step 6: Configure DHCP Services for VLAN Interfaces

DHCP services were enabled on each VLAN interface to automatically assign IPv4 addresses to connected devices. Each VLAN was configured with an independent DHCP address pool ranging from `.100` to `.200`.

**DHCP Address Pool Configuration**

| VLAN ID | Interface | DHCP Address Pool | Default Gateway |
|---|---|---|---|
| 10 | STAFF | `10.0.20.100 – 10.0.20.200` | `10.0.20.1` |
| 20 | STUDENTS | `10.0.30.100 – 10.0.30.200` | `10.0.30.1` |
| 30 | GUEST | `10.0.40.100 – 10.0.40.200` | `10.0.40.1` |
| 99 | MANAGEMENT | `10.0.50.100 – 10.0.50.200` | `10.0.50.1` |

The DHCP configurations were saved and applied, allowing devices on each VLAN to obtain IP addresses dynamically within their designated address ranges.

<img width="1368" height="624" alt="DHCP-Config" src="https://github.com/user-attachments/assets/2c8b7557-64b9-48ae-906e-9533b3b854d9" />


