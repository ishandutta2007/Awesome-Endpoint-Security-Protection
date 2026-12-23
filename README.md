# Awesome-Endpoint-Security-Protection
# Awesome-Endpoint-Security-Protection

# Top Endpoint Security & Protection Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Endpoint Detection & Response (EDR), XDR & SIEM Agents, eBPF Kernel Runtime Security, OS Telemetry & Posture Auditing, Malware Scanning & Device Fleet Management*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Endpoint Security & Protection**. These tools monitor laptops, servers, containers, and mobile fleets for malware, ransomware, privilege escalation, suspicious process executions, and compliance drift—combining behavioral Endpoint Detection and Response (EDR), eBPF kernel telemetry, SQL-based OS posture inspection (osquery), automated host isolation, and vulnerability assessment.

**Examples** include Deel Endpoint Protection, CrowdStrike Falcon, SentinelOne, Jamf Protect, Kandji EDR, Huntress, Sophos Intercept X, Bitdefender GravityZone, Microsoft Defender for Endpoint, and Kolide (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, full-stack open-source XDR/SIEM and EDR engines (Wazuh, Velociraptor, Elastic Defend), SQL endpoint visibility and device posture agents (osquery, FleetDM), eBPF runtime security monitors (Falco, Tetragon, Tracee), and open-source antivirus/YARA malware scanners (ClamAV, YARA) — ideal for SecOps engineers, threat hunters, IT administrators, and blue-team defenders.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Deel Endpoint Protection](https://deel.com)**  
  Global IT and device security platform automating endpoint antivirus/EDR deployment, disk encryption enforcement, OS patching, and remote lock/wipe across distributed global teams.

- **[CrowdStrike Falcon](https://crowdstrike.com)**  
  Cloud-native Endpoint Detection and Response (EDR) and XDR platform powered by a single lightweight agent, behavioral AI, threat intelligence, and managed threat hunting.

- **[SentinelOne Singularity](https://sentinelone.com)**  
  Autonomous AI-driven EPP and EDR platform providing real-time behavioral threat prevention, automated ransomware rollback, and deep endpoint visibility across Windows, macOS, and Linux.

- **[Jamf Protect](https://jamf.com)**  
  Purpose-built macOS and mobile endpoint security and threat prevention solution mapping Apple telemetry directly to MITRE ATT&CK and enforcing CIS benchmarks.

- **[Kandji EDR & Device Harmony](https://kandji.io)**  
  Apple-focused endpoint security and MDM platform combining automated compliance remediation, zero-touch onboarding, and real-time behavioral Endpoint Detection and Response.

- **[Huntress](https://huntress.com)**  
  Managed EDR, Identity Threat Detection (ITDR), and Security Awareness platform backed by a 24/7 SOC team hunting persistent footholds and ransomware across SMB and mid-market fleets.

- **[Sophos Intercept X](https://sophos.com)**  
  Next-gen endpoint protection suite combining deep learning malware detection, anti-ransomware CryptoGuard, exploit prevention, and Managed Detection and Response (MDR).

- **[Bitdefender GravityZone](https://bitdefender.com)**  
  Unified endpoint security, risk analytics, and XDR platform offering multi-layered anti-malware, hypervisor-level introspection, and automated patch management.

- **[Microsoft Defender for Endpoint](https://microsoft.com)**  
  Enterprise endpoint security platform natively integrated into Windows and cross-platform fleets delivering attack surface reduction, vulnerability management, and automated investigation.

- **[Kolide (by 1Password)](https://kolide.com)**  
  Zero-trust device posture and honest-security platform built on `osquery` that verifies endpoint compliance (disk encryption, OS updates, firewall) before granting SSO access.

## Open-Source GitHub Projects

- **[Wazuh (`wazuh/wazuh`)](https://github.com)**  
  Flagship open-source XDR and SIEM platform providing unified endpoint threat detection, file integrity monitoring (FIM), vulnerability detection, rootkit scanning, and automated active response.

- **[Velociraptor (`Velocidex/velociraptor`)](https://github.com)**  
  Advanced open-source Digital Forensics and Incident Response (DFIR) and EDR platform using the Velociraptor Query Language (VQL) to hunt threats, collect artifacts, and quarantine hosts at scale.

- **[osquery (`osquery/osquery`)](https://github.com)**  
  Industry-standard open-source operating system instrumentation framework originally created at Facebook that exposes macOS, Linux, and Windows state as high-performance relational SQL tables.

- **[Fleet (`fleetdm/fleet`)](https://github.com)**  
  Leading open-source device management (MDM) and `osquery` fleet orchestration platform—serving as a direct self-hostable alternative to Kolide and Jamf for continuous endpoint posture checks.

- **[Falco (`falcosecurity/falco`)](https://github.com)**  
  CNCF graduated cloud-native runtime security and threat detection engine using eBPF and kernel probes to alert on anomalous process executions, privilege escalation, and container escapes.

- **[Tetragon (Cilium)](https://github.com)**  
  CNCF open-source eBPF-based Security Observability and Runtime Enforcement engine capable of detecting and synchronously blocking malicious syscalls, file writes, and network sockets in the Linux kernel.

- **[Tracee (Aqua Security)](https://github.com)**  
  Open-source runtime security and forensics tool powered by Linux eBPF that traces system calls and behavioral signatures to detect fileless malware and suspicious host activity.

- **[ClamAV (Cisco Talos)](https://github.com)**  
  Ubiquitous open-source antivirus and anti-malware engine for detecting trojans, viruses, malware, and malicious payloads across Linux, Windows, macOS, and mail/file gateways.

- **[YARA & YARA-X (`VirusTotal/yara-x`)](https://github.com)**  
  Industry-standard open-source pattern-matching Swiss Army knife written in Rust for malware researchers and blue teams to classify and scan endpoint files and memory for threat signatures.

- **[Santa (North Pole Security / Google)](https://github.com)**  
  Enterprise-grade open-source binary authorization and application allowlisting/blocklisting system for macOS monitoring every process execution and blocking untrusted binaries in the kernel.

- **[Sysmon for Linux (`Sysinternals/SysmonForLinux`)](https://github.com)**  
  Official open-source Microsoft Sysinternals eBPF utility logging detailed process creations, network connections, and file modifications to syslog for SIEM/EDR ingestion.

- **[OSSEC](https://github.com)**  
  Battle-tested, multi-platform open-source Host-based Intrusion Detection System (HIDS) performing log analysis, integrity checking, Windows registry monitoring, and active response.

- **[Auditbeat & Elastic Agent (`elastic/beats`)](https://github.com)**  
  Open-source lightweight endpoint telemetry shipper auditing Linux kernel auditd events, file integrity changes, and system metrics into Elasticsearch or OpenSearch.

- **[Choria / SaltStack / Ansible (with OpenSCAP)](https://github.com)**  
  Open-source NIST-certified security compliance and vulnerability auditing toolkit evaluating endpoints against CIS Benchmarks, DISA STIGs, and CVE feeds.

- **[Trivy (`aquasecurity/trivy`)](https://github.com)**  
  Fast, comprehensive open-source vulnerability, misconfiguration, and secret scanner capable of auditing host filesystems, OS packages, containers, and VM images.

- **[LimaCharlie / GRR Rapid Response (`google/grr`)](https://github.com)**  
  Open-source incident response framework developed by Google focused on remote live forensics, memory analysis, and scalable endpoint artifact collection.

- **[OpenEDR (`ComodoSecurity/openedr`)](https://github.com)**  
  Open-source Endpoint Detection and Response agent capturing comprehensive endpoint telemetry, MITRE ATT&CK behavioral events, and process trees.

- **[Lynis (CISOfy)](https://github.com)**  
  Battle-tested, zero-dependency open-source security auditing and hardening tool for Linux, macOS, and Unix endpoints performing deep local configuration scans.

- **[Loki & Fenrir (`Neo23x0/Loki`)](https://github.com)**  
  Simple, effective open-source Indicator of Compromise (IoC) and YARA scanner for incident responders hunting known threat actor artifacts across endpoints.

- **[TheHive & Shuffle (SOAR Response)](https://github.com)**  
  Open-source Security Orchestration, Automation, and Response (SOAR) and incident case-management platforms integrating with Wazuh and Velociraptor to automate host containment.

### Additional Strong Open-Source Options

- **[KubeArmor (AccuKnox / CNCF)](https://github.com)** — CNCF open-source cloud-native runtime security enforcement system restricting process, file, and network behavior at the system level using eBPF and LSMs.
