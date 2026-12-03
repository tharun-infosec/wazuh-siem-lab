# Wazuh SIEM "Attack and Detect" Home Lab

An end-to-end security monitoring and threat detection project demonstrating log ingestion, rule triggering, and adversary simulation within a self-hosted Wazuh SIEM environment.

## 🚀 Project Overview
This lab simulates a real-world Security Operations Center (SOC) scenario by launching an automated SSH brute-force attack from an attacker node against a target Linux endpoint, verifying that the SIEM successfully detects, parses, and maps the attack to industry threat frameworks.

## 🏛️ Lab Architecture
* **Attacker Node (Kali Linux / 172.17.0.1):** Executes credential attacks and network scans using `Hydra` and `Nmap`.
* **Target Endpoint (`target-ubuntu` Docker Container / `9e4f0743b4ab`):** Runs an isolated Ubuntu container configured with an active Wazuh agent and `rsyslogd` log forwarding.
* **SIEM Management Server (Wazuh Single-Node Stack):** Collects endpoint telemetry via logcollector, correlates events against security rules, and indexes data for dashboard visualization.

## 🛠️ Execution Steps & Simulation
1. **Agent Enrollment & Health Check:** Verified container connectivity and active Wazuh agent status (`agent_control -l`).
2. **Adversary Simulation:** Executed controlled SSH password guessing against the target container using `Hydra`:
   ```bash
   hydra -l root -P test_passwords.txt ssh://172.17.0.2 -t 1 -w 2
3.**Telemetry Validation:** Inspected /var/log/auth.log inside the container to confirm successful recording of failed authentication attempts (Failed password for root).

🔍Detection & Threat Intelligence

   •Rule Match: Wazuh Rule ID 5760 (sshd: authentication failed).

    •MITRE ATT&CK Mapping:

       •Tactics: Credential Access, Lateral Movement

        •Technique: T1110 (Password Guessing / Brute Force)

   •Regulatory Compliance: Mapped directly to PCI DSS 10.2.4, NIST 800-53 (AU.14, AC.7), and GDPR (IV_32.2) for audit logging requirements.

## 📸 Lab Evidence & Screenshots

| Component | Evidence Preview |
| :--- | :--- |
| **Agent Enrollment** | ![Agent Status](screenshots/1_agent_status.png) |
| **Attack Simulation** | ![Attack Telemetry](screenshots/2_attack_telemetry.png) |
| **Dashboard Events** | ![Wazuh Events](screenshots/3_wazuh_events.png) |
| **Rule 5760 & MITRE** | ![Rule Mapping](screenshots/4_rule_5760_mitre.png) |                   
