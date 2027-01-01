<div align="center">

# SOC Analyst Portfolio---Wazuh

### Praharsh Kumar

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=900&color=38BDF8&center=true&vCenter=true&width=850&lines=SOC+Operations+%7C+SIEM+Monitoring;Threat+Detection+%7C+Incident+Response;Windows+Security+%7C+Active+Directory)](https://github.com/DenverCoder1/readme-typing-svg)

[![Main Portfolio](https://img.shields.io/badge/Main_Portfolio-Praharsh_SOC-0A66C2?style=for-the-badge&logo=github)](https://github.com/praharshkumar23/Praharsh-Kumar-Yadav-)
[![Splunk Lab](https://img.shields.io/badge/Splunk-SOC_Lab-000000?style=for-the-badge&logo=splunk&logoColor=white)](https://github.com/praharshkumar23/SOC-Analyst-Portfolio---Splunk)
![Wazuh](https://img.shields.io/badge/Wazuh-4.14.11-3B82F6?style=for-the-badge)
![Suricata](https://img.shields.io/badge/Suricata-7.0.3-EF4444?style=for-the-badge)
![Lab](https://img.shields.io/badge/Environment-Personal_Home_Lab-16A34A?style=for-the-badge)

[Unified SOC Portfolio Hub](https://github.com/praharshkumar23/Praharsh-Kumar-Yadav-) · [Splunk SIEM Portfolio](https://github.com/praharshkumar23/SOC-Analyst-Portfolio---Splunk) · [GitHub Profile](https://github.com/praharshkumar23) · [Explore the 12 Wazuh Projects](#project-directory)

</div>

---

## 👋 About this portfolio

This Wazuh project collection is the endpoint, identity and network-monitoring area of my unified SOC Analyst portfolio. It documents 11 controlled home-lab investigations and CloudLog, an offline log triage application, and connects with my Splunk investigations, SOC playbooks, cloud-security work and AI security research.

For the Wazuh lab projects, I generate controlled security events, validate telemetry, review alerts, correlate evidence, and document investigation findings. CloudLog extends the same workflow with multi-format log parsing, explainable detections, event correlation, and optional analyst-configurable rules and IOC lists. The Splunk and Wazuh work uses a common evidence-first investigation method while retaining each platform's native rules, fields and query language.

> [!IMPORTANT]
> **Portfolio scope:** Projects 01–11 document controlled lab investigations and detection exercises; Project 12 documents CloudLog, a local-first security log triage tool. These are personal lab and software projects, not claims of production incident-response experience. CloudLog's GuardDuty validation used sample findings, not a live AWS deployment. Each lab project documents its own environment and evidence; IP addresses and network interfaces may differ between investigations as the virtual network configuration changed.

> **Unified portfolio:** This repository is the Wazuh-focused project area of my [SOC Analyst Portfolio](https://github.com/praharshkumar23/SOC-Analyst-Portfolio---Splunk). Splunk dashboards and hunts, Wazuh endpoint investigations, CloudLog, SOC playbooks, cloud projects and AI security research are connected through one project catalogue and investigation workflow.


## Splunk SIEM portfolio

My Splunk work is documented in a dedicated project repository:

**[Open SOC Analyst Portfolio — Splunk](https://github.com/praharshkumar23/SOC-Analyst-Portfolio---Splunk)**

This is the Splunk detection, search and investigation side of my SOC portfolio. It covers authentication, web, DNS, network, Windows, endpoint, email and cloud-security telemetry through dashboards, SPL searches, sample datasets, hunting queries and investigation documentation.

| Included | What the Splunk lab contains |
|---|---|
| **21 dashboards** | Classic Simple XML dashboards covering SSH, web, DNS, FTP, SMTP, DHCP, tunnels, GuardDuty, Windows, firewall, Sysmon, Active Directory, PowerShell, VPN, endpoint activity, Microsoft 365, CloudTrail, Suricata, DLP, executive overview and ATT&CK coverage |
| **19 synthetic datasets** | 107,700 sample records for controlled SIEM ingestion and investigation exercises |
| **166 dashboard panel searches** | SPL searches used by dashboard panels and visualisations |
| **33 saved searches** | 5 foundation searches and 28 additional feed-specific searches; packaged schedules are disabled by default |
| **51 threat hunts** | Read-only SPL hunt queries organised by source and investigation question |
| **7 investigation reports** | Incident scenarios with timelines, evidence indexes, analyst findings and documented limitations |
| **10 response playbooks** | Tabletop guidance for triage, identity, endpoint, network, cloud, email and data-loss scenarios |
| **Splunk app package** | Installable `.spl` app, source files, replay scripts and offline validation tests |

### What I practise in Splunk

- Writing SPL searches to filter, group, compare and investigate security events.
- Validating indexes, sources, sourcetypes, timestamps and extracted fields before trusting a search result.
- Reviewing authentication, DNS, HTTP, firewall, Windows, Sysmon and cloud-related telemetry.
- Building dashboards that summarise event patterns and help an analyst pivot into supporting evidence.
- Developing and reviewing saved searches, thresholds, detection logic and MITRE ATT&CK mappings.
- Hunting for suspicious activity, checking benign explanations and documenting false-positive considerations.
- Reconstructing event timelines and preparing incident reports and response recommendations.

### Splunk project entry points

| Area | Repository link |
|---|---|
| Main Splunk lab and dashboard overview | [Splunk SOC Lab README](https://github.com/praharshkumar23/SOC-Analyst-Portfolio---Splunk/tree/main/projects/splunk-soc-lab) |
| Dashboard and project catalogue | [Project Catalogue](https://github.com/praharshkumar23/SOC-Analyst-Portfolio---Splunk/blob/main/docs/PROJECT-CATALOG.md) |
| Detection searches | [Detection Rules](https://github.com/praharshkumar23/SOC-Analyst-Portfolio---Splunk/tree/main/projects/splunk-soc-lab/detections) |
| Threat hunting | [Threat-Hunting Queries](https://github.com/praharshkumar23/SOC-Analyst-Portfolio---Splunk/tree/main/projects/splunk-soc-lab/threat-hunting) |
| Investigation reports | [Incident Reports](https://github.com/praharshkumar23/SOC-Analyst-Portfolio---Splunk/tree/main/projects/splunk-soc-lab/incident-reports) |
| Response guidance | [Playbooks](https://github.com/praharshkumar23/SOC-Analyst-Portfolio---Splunk/tree/main/projects/splunk-soc-lab/playbooks) |
| App installation | [Splunk App Guide](https://github.com/praharshkumar23/SOC-Analyst-Portfolio---Splunk/blob/main/projects/splunk-soc-lab/splunk-app/README.md) |
| Data ingestion | [Dataset and Ingestion Guide](https://github.com/praharshkumar23/SOC-Analyst-Portfolio---Splunk/blob/main/projects/splunk-soc-lab/data/README.md) |

> **Validation and limitations:** The Splunk datasets are synthetic lab records. The repository's offline tests validate fixtures, dashboard XML, saved-search configuration, package contents, evidence references and replay logic. They do not prove live Splunk indexing, scheduled alert delivery, production detection performance or Splunk AppInspect certification. The live Splunk acceptance work is documented as pending in the lab test plan.

### How I connect Splunk and Wazuh

I use both platforms to practise the same SOC process: collect telemetry, validate parsing, investigate alerts, correlate related events, review false-positive possibilities, preserve evidence and document findings. The implementation remains platform-specific: SPL searches are not Wazuh rules, and Wazuh decoders and rule IDs are not Splunk field extractions or saved-search names.

See the [Splunk–Wazuh investigation crosswalk](https://github.com/praharshkumar23/SOC-Analyst-Portfolio---Splunk/blob/main/docs/SPLUNK-WAZUH-CROSSWALK.md) for the comparison.


## 📌 Portfolio at a glance

| Area | Details |
|---|---|
| **Documented projects** | 12 projects: 11 SOC lab investigations and one offline log-triage tool |
| **Primary SIEM** | Wazuh 4.14.11 |
| **Network monitoring** | Suricata 7.0.3 and Wireshark |
| **Endpoint telemetry** | Sysmon, Windows Security logs, PowerShell Script Block Logging, Linux authentication logs |
| **Identity monitoring** | Windows Server 2025 Active Directory |
| **Lab platform** | Oracle VirtualBox |
| **Operating systems** | Ubuntu 24.04.5 LTS, Kali Linux, Windows 11, Windows Server 2025 |
| **Cloud-log tooling** | CloudLog — local-first multi-format log parsing, triage, correlation, custom rules, and IOC management |

<a id="project-directory"></a>

## 🧭 Project directory

Each project links to its own documentation, including the lab setup, test procedure, detection logic, investigation notes, and available evidence.

| # | Project | What it demonstrates | Main detection / evidence |
|:--:|---|---|---|
| **01** | [SSH Brute-Force Detection](01-ssh-bruteforce-detection/README.md) | Linux authentication monitoring, event correlation, and timeline reconstruction | Wazuh Rules **5760** and **5715**; /var/log/auth.log |
| **02** | [Privileged Activity and Failed Sudo Authentication](02-privilege-escalation/README.md) | Sudo monitoring and failed privileged-authentication analysis | Wazuh Rules **5402**, **5503**, and **5404** |
| **03** | [File Integrity Monitoring](03-file-integrity-monitoring/README.md) | Detection of file creation, modification, and deletion | Wazuh FIM; Rules **550**, **554**, and **553** |
| **04** | [Network Security Monitoring](04-network-security-monitoring/README.md) | Packet analysis, TCP SYN scan detection, and SIEM integration | Wireshark, Suricata SID **1000001**, Wazuh Rule **86601** |
| **05** | [Suricata HTTP Path Traversal Detection](05-suricata-ids/README.md) | Custom HTTP inspection rule with positive and negative testing | Suricata SID **1000002**; Wazuh Rule **86601** |
| **06** | [Windows Sysmon Detection Engineering](06-windows-sysmon-detection/README.md) | Process-creation telemetry and custom Wazuh rule validation | Sysmon Event ID **1**; Wazuh Rule **100100** |
| **07** | [GoPhish Phishing Detection](07-gophish-phishing-detection/README.md) | Controlled phishing simulation monitoring and email-event analysis | GoPhish, Mailpit, Wazuh Rules **100201** and **100202** |
| **08** | [Threat Intelligence and IOC Hunting](08-threat-intelligence-ioc-hunting/README.md) | IOC list creation, matching, and alert investigation | Controlled test IOC; Wazuh Rule **100301** |
| **09** | [Windows Security Event Monitoring](09-windows-security-event-monitoring/README.md) | Account lifecycle monitoring and Windows event analysis | Event IDs **4720**, **4725**, and **4726** |
| **10** | [Windows Incident Response and Forensics](10-windows-incident-response-forensics/README.md) | PowerShell logging, endpoint telemetry validation, and timeline analysis | Sysmon Event ID **1**; PowerShell Event ID **4104**; Wazuh Rule **92027** |
| **11** | [Active Directory Security Monitoring](11-active-directory-security-monitoring/README.md) | Identity lifecycle, group-membership auditing, and privileged-group monitoring | Event IDs **4720**, **4722**, **4738**, **4726**, **4728**, and **4729**; Rule **100501** |
| **12** | [CloudLog — Offline Security Log Triage](12-cloudlog-offline-log-triage/README.md) | Multi-format log parsing, MITRE ATT&CK mapping, incident correlation, and analyst-specific custom rules / IOC blocklists / allowlists | Windows/Sysmon, Zeek, GuardDuty sample findings, syslog; 2,000-finding GuardDuty cross-validation |


## 📑 Investigation reports

The project guides describe the lab setup, detection logic, and technical implementation. The separate investigation reports focus on the analyst's work: **what I did, what the evidence showed, issues or mistakes identified, the result and disposition, and the limits of the investigation**.

[Browse all 12 investigation reports](reports/README.md)


## 🏗️ Home lab architecture — Projects 01–11

The following diagram shows the high-level telemetry flow for the 11 endpoint, network, and identity lab investigations. Project 12, CloudLog, is a separate browser-based log triage application; its processing workflow and screenshots are documented in the [Project 12 guide](12-cloudlog-offline-log-triage/README.md). Individual lab project documentation contains the exact topology, monitored interfaces, host addresses, and log sources used for that investigation.

~~~mermaid
flowchart LR
    subgraph LAB["Personal home lab"]
        L["Linux endpoints<br/>Authentication and sudo logs"]
        W["Windows endpoints<br/>Security, Sysmon and PowerShell logs"]
        K["Kali Linux<br/>Controlled network activity"]
    end

    S["Suricata sensor<br/>Network events / EVE JSON"]
    M["Wazuh Manager<br/>Agent events and Suricata alerts"]
    I["Wazuh Indexer<br/>Search and storage"]
    D["Wazuh Dashboard<br/>Alert review and investigation"]

    L --> M
    W --> M
    K -->|Test traffic| S
    S -->|EVE JSON| M
    M --> I
    I --> D
~~~

### Core lab components

| Component | Technology / role |
|---|---|
| SIEM | Wazuh 4.14.11 |
| Event search and storage | Wazuh Indexer |
| Visualisation | Wazuh Dashboard |
| Linux systems | Ubuntu 24.04.5 LTS and Kali Linux |
| Windows systems | Windows 11 and Windows Server 2025 |
| Endpoint telemetry | Wazuh Agent, Sysmon, Windows Security and PowerShell logs |
| Network monitoring | Suricata 7.0.3 and Wireshark |
| Virtualisation | Oracle VirtualBox |

## 🔎 Investigation methodology

I use a repeatable workflow to investigate activity and avoid treating every alert as a confirmed incident.

1. **Generate or observe** a controlled security event.
2. **Validate telemetry** and confirm that the expected event was collected.
3. **Review the alert** alongside the underlying log, event, or packet evidence.
4. **Identify context** such as affected systems, accounts, processes, network indicators, and timestamps.
5. **Correlate events** and reconstruct the available timeline.
6. **Map behaviour** to MITRE ATT&CK where the evidence supports the mapping.
7. **Document the outcome** with an evidence-based assessment, limitations, and recommended next steps.

> **Analyst principle:** A detection is not automatically proof of compromise. A failed login, suspicious HTTP request, or privileged-group alert may be worth investigating without proving that an account or system was compromised.

## 🧰 Skills demonstrated

<details>
<summary><strong>🛡️ SOC operations and investigation</strong></summary>

- Alert triage, event validation, evidence review, and incident disposition.
- Log analysis, event correlation, and timeline reconstruction.
- MITRE ATT&CK mapping and analyst response recommendations.

</details>

<details>
<summary><strong>📊 SIEM and detection engineering</strong></summary>

- Wazuh monitoring, agent telemetry, alert investigation, and dashboard searches.
- Custom Wazuh rules and JSON event ingestion.
- Analyst-defined keyword / regex detection rules, IOC blocklists, allowlists, and YARA-subset rules in CloudLog.
- Suricata signatures, EVE JSON analysis, and network-alert validation.

</details>

<details>
<summary><strong>💻 Endpoint and identity security</strong></summary>

- Linux authentication and sudo activity analysis.
- Windows Security logs, Sysmon process creation, and PowerShell Script Block Logging.
- Active Directory users, OUs, security groups, account auditing, and privileged-group monitoring.
- File Integrity Monitoring and IOC matching.

</details>

<details>
<summary><strong>🌐 Network and email security</strong></summary>

- Wireshark packet analysis and TCP scan interpretation.
- HTTP request inspection and path-traversal pattern detection.
- Controlled phishing simulation monitoring with GoPhish and Mailpit.

</details>

## 🗂️ How to review a project

For each investigation, start with its project README. It explains the relevant lab setup, test method, detection logic, observed results, analyst assessment, limitations, and screenshot evidence where available.

For a representative walkthrough, start here:

- [Project 01 — SSH Brute-Force Detection](01-ssh-bruteforce-detection/README.md): authentication triage.
- [Project 04 — Network Security Monitoring](04-network-security-monitoring/README.md): packet analysis and network alerts.
- [Project 05 — Suricata HTTP Path Traversal Detection](05-suricata-ids/README.md): custom network detection.
- [Project 10 — Windows Incident Response and Forensics](10-windows-incident-response-forensics/README.md): Windows telemetry and timeline analysis.
- [Project 11 — Active Directory Security Monitoring](11-active-directory-security-monitoring/README.md): identity and privileged-group monitoring.
- [Project 12 — CloudLog](12-cloudlog-offline-log-triage/README.md): multi-source log triage, GuardDuty sample-data validation, and analyst-configurable rules and IOCs.

## 🚀 What's next

This is an evolving learning portfolio. A next step for the cloud-log work is to validate additional cloud audit sources, such as CloudTrail, using clearly documented datasets. The current GuardDuty validation in Project 12 uses sample findings; it is not a live AWS deployment. New work will be documented separately rather than presented as completed.

## ⚠️ Disclaimer

Projects 01–11 were tested in controlled personal lab environments for educational and defensive cybersecurity purposes. Project 12 was validated with local test datasets and documented sample security logs, including sample AWS GuardDuty findings. No unauthorised systems were targeted. Indicators, IP addresses, accounts, and test events are lab artefacts unless a project explicitly states otherwise.

---

<div align="center">

**Praharsh Kumar**  
[GitHub Profile](https://github.com/praharshkumar23) · [Praharsh SOC Portfolio](https://github.com/praharshkumar23/Praharsh-Kumar-Yadav-)

*SOC Operations · SIEM · Threat Detection · Incident Response · Windows Security · Active Directory / IAM*

</div>
