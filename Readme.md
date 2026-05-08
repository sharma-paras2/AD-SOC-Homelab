# 🔐 Active Directory SOC Homelab

A multi-machine cybersecurity homelab built to simulate enterprise Active Directory attacks and monitor them using Splunk SIEM.

This project was completed over multiple days starting from planning the network architecture, configuring the virtual lab environment, setting up Active Directory, integrating Splunk SIEM, configuring Sysmon logging, and finally executing attack simulations from Kali Linux.

---

# 🖥️ Lab Architecture

The lab consists of four virtual machines connected in an isolated network:

| Machine	| Purpose |
| Ubuntu Server	| Splunk Enterprise Server |
| Windows Server 2022 |	Active Directory Domain Controller |
| Windows 10 |	Endpoint machine with Sysmon & Splunk Universal Forwarder |
| Kali Linux |	Attacker machine |

---

# ⚙️ Technologies Used

* Windows Server 2022
* Active Directory Domain Services (AD DS)
* Windows 10
* Ubuntu Server
* Kali Linux
* Splunk Enterprise
* Splunk Universal Forwarder
* Sysmon
* Atomic Red Team
* Hydra
* Nmap
* xfreerdp
* VirtualBox

---

# 🚀 Features

* Active Directory domain setup (`paras.local`)
* Organizational Units (IT & Sales)
* Domain user creation and management
* Sysmon endpoint logging
* Splunk Universal Forwarder integration
* Splunk SIEM monitoring
* RDP attack simulation
* Hydra brute-force/password spraying
* Atomic Red Team attack emulation
* PowerShell attack detection
* Failed login monitoring
* Multi-machine SOC architecture

---

# 🌐 Network Overview

| Device                  | IP Address          |
| ----------------------- | ------------------- |
| Splunk Server           | 192.168.10.10       |
| Active Directory Server | 192.168.10.7        |
| Kali Linux              | 192.168.10.250      |
| Windows 10 Endpoint     | DHCP / 192.168.10.x |

---

# 🧠 What I Learned

* Active Directory administration
* SIEM deployment and monitoring
* Windows event logging
* Splunk log ingestion
* RDP authentication workflow
* Attack simulation techniques
* SOC-style detection engineering
* MITRE ATT&CK-based testing
* Network segmentation in virtual labs

---

# 🔍 Attack Simulations Performed

## Hydra RDP Password Spraying

Used Hydra from Kali Linux to simulate RDP brute-force attacks against Active Directory accounts.

bash
hydra -V -f -l "paras\\psharma" -P passwords.txt rdp://192.168.10.100


---

## RDP Login Validation

Verified successful remote authentication using xfreerdp.

bash
xfreerdp /u:paras\\psharma /p:Hello@123 /v:192.168.10.100 /cert:ignore


---

## Atomic Red Team Testing

Executed MITRE ATT&CK atomic tests to generate realistic endpoint telemetry.

powershell
Invoke-AtomicTest T1059.001


Technique simulated:

* PowerShell execution
* Command execution activity
* Endpoint telemetry generation

---

# 📊 Splunk Monitoring & Detection

The Windows 10 endpoint was configured with:

* Sysmon
* Splunk Universal Forwarder

Logs from the Windows endpoint were forwarded to the Splunk server hosted on Ubuntu Server.

Created Splunk searches to monitor:

* Failed RDP logins
* Successful logins
* PowerShell activity
* Sysmon process creation
* Attack simulation telemetry

Example Splunk queries:


index=* EventCode=4625
index=* EventCode=4104
index=* powershell


---

# 🛡️ Detection Workflow


Kali Linux Attack
        ↓
Windows 10 Endpoint
(Sysmon + Universal Forwarder)
        ↓
Splunk Enterprise Server
(Ubuntu)
        ↓
Detection & Analysis


---

# 📁 Project Structure


AD-SOC-Homelab/
│
├── architecture/
├── screenshots/
│   ├── active-directory/
│   ├── splunk/
│   ├── sysmon/
│   ├── attack-simulation/
│   ├── atomic-red-team/
│   └── network/
│
├── configs/
├── scripts/
└── README.md
```

---

