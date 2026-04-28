# Secure Infrastructure Design & Hardening Workflow (TechSecure Project)

<br>
<br>

## 🚀 Project Overview

This project demonstrates the design and implementation of a secure corporate network for **TechSecure Lda.** The core focus is a high-security workflow: building a robust foundation via manual GPO engineering and leveraging the **CIS-CAT (Center for Internet Security Configuration Assessment Tool)** to audit the environment, generate compliance reports, and ensure industry-standard hardening.

<br>
<br>

---

<br>
<br>

## 🗺️ 1. Network Architecture & Topology

The infrastructure is built on a **Hub-and-Spoke** topology, interconnecting a main headquarters (**Lisbon - Sede**) with two branch offices (**Faro** and **Porto**) through secure **Site-to-Site OpenVPN tunnels** managed by **pfSense** firewalls.

<br>

### 🛠️ Technical Specifications:

* **Secure Tunneling:**
    * Lisbon-Faro: `52.52.52.0/30` (Local port: 1199)
    * Lisbon-Porto: `51.51.51.0/30` (Local port: 1198)
    * Porto-Faro: `53.53.53.0/30` (Local port: 1196)

<br>

* **Network Segmentation (VLANs):**
    * **VLAN10 (ADMIN):** `192.168.10.0/24` - Dedicated to management tools (Wazuh, Nessus, Zenmap).
    * **VLAN20 (USERS):** `192.168.20.0/24` - Authenticated users via Active Directory (AD-DS).
    * **VLAN30 (GUESTS):** `192.168.30.0/24` - Isolated internet access, strictly blocked from internal VLANs.

<br>

* **Data Resilience (3-2-1 Backup Rule):**
    * Implementation of daily incremental backups and quarterly restoration tests to ensure zero-error integrity.

<br>
<br>

![Network Topology](./screenshots/network_topology.jpg)

<br>
<br>

---

<br>
<br>

## 🔐 2. GPO Engineering (The Security Foundation)

The Windows environment is orchestrated through a **Windows Server 2022** Domain Controller. I engineered granular Group Policy Objects (GPOs) tailored to specific Organizational Units (OUs): **Admin, IT, RH (HR), and Comercial**.

<br>

### 🛡️ Hardening Policies Implemented:

* **Security_Base:** Enforces 14-character password complexity and account lockout thresholds.
* **USB_Block:** Total restriction of removable storage to prevent data exfiltration.
* **PowerShell Hardening:** Activation of **PowerShell Transcription** and **Script Block Logging** for deep endpoint visibility.
* **Least Privilege:** Strict file share permissions (RH, COM, GERAL) ensuring users only access relevant data.

<br>
<br>

![GPO Implementations](./screenshots/gpo_implementations.jpg)

<br>
<br>

---

<br>
<br>

## 📊 3. Compliance Audit (CIS-CAT)

To validate the manual hardening process, the **CIS-CAT** tool is used to bridge the gap between configuration and certified security standards.

<br>

### 🔄 The Continuous Improvement Cycle:

1.  **Audit:** Running automated scans against the **CIS Microsoft Windows 11 Enterprise Benchmark**.
2.  **Gap Analysis:** Identifying remaining security deviations using technical reports.
3.  **Remediation:** Refining GPOs based on the "Pass/Fail" scoring to achieve maximum compliance.

<br>
<br>

![CIS-CAT Auditing](./screenshots/cis_cat_report.jpg)

<br>
<br>

---

<br>
<br>

## 🧰 Tools & Technologies

* **Network:** pfSense (Firewall/NAT/VPN), OpenVPN.
* **Identity:** Active Directory (AD-DS), Windows Server 2022.
* **Compliance:** CIS-CAT.
* **Monitoring:** Wazuh SIEM, Nessus, Zenmap.
* **Web:** SquidNT (Proxy/Cache).
