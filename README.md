<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Endpoint Security & Protection — Curated EDR, XDR, eBPF & Open-Source Security Ecosystem" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/Focus-EDR%20%7C%20XDR%20%7C%20eBPF%20%7C%20osquery-0ea5e9?style=flat-square" alt="Endpoint Security Focus" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Endpoint Security & Protection

> **Curated List of SaaS/Commercial Endpoint Security Platforms & Open-Source EDR, XDR, eBPF, and Malware Scanning Projects**  
> *Focused on Endpoint Detection & Response (EDR), Extended Detection & Response (XDR), SIEM Agents, eBPF Kernel Runtime Security, OS Telemetry & Posture Auditing, Ransomware Protection, and Device Fleet Management.*  
> **Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source GitHub projects** for **Endpoint Security & Protection**. These tools monitor laptops, servers, containers, and mobile fleets for malware, ransomware, privilege escalation, suspicious process executions, and compliance drift—combining behavioral Endpoint Detection and Response (EDR), eBPF kernel telemetry, SQL-based OS posture inspection (`osquery`), automated host isolation, and vulnerability assessment.

**Keywords:** `endpoint-security` · `edr` · `xdr` · `ebpf` · `osquery` · `ransomware-protection` · `threat-hunting` · `dfir` · `secops` · `blue-team`

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [🤝 How to Contribute](#-how-to-contribute)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **Endpoint Security & Protection** market is estimated at **$17.7 billion to $23.3 billion** (2025–2026) and is projected to expand to **$28B–$39B+** over the next several years at an 8%–11% CAGR, driven by AI-assisted ransomware, remote/hybrid device fleets, and zero-trust compliance mandates. The market is **moderately concentrated at the enterprise top end**—where hyperscale leaders like Microsoft, CrowdStrike, and SentinelOne capture the majority of large-enterprise spend—while remaining **competitively fragmented** across SMB-focused MDR, Apple/mobile MDM security (Jamf, Kandji), and specialized device-trust niches.

---

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Defender for Endpoint](https://microsoft.com)** | Enterprise endpoint security platform natively integrated into Windows and cross-platform fleets delivering attack surface reduction, vulnerability management, and automated investigation. | **$3.00 / user / month** (Plan 1 / Defender for Business); **$5.20 / user / month** (Plan 2 with full EDR) | **30–90 day free trial** via Microsoft 365 admin center or enterprise pilot programs | **~$3.41 Trillion** market cap ($331.8B FY26 revenue) |
| **[CrowdStrike Falcon](https://crowdstrike.com)** | Cloud-native Endpoint Detection and Response (EDR) and XDR platform powered by a single lightweight agent, behavioral AI, threat intelligence, and managed threat hunting. | **$59.99 / device / year** ($7.99/mo, Falcon Go, max 100 devices); **$184.99 / device / year** (Falcon Enterprise with full EDR) | **15-day free trial** (no credit card required; core prevention by default, EDR modules available on request) | **~$240B–$260B** market cap (~$4.81B annual revenue) |
| **[Deel Endpoint Protection](https://deel.com)** | Global IT and device security platform automating endpoint antivirus/EDR deployment, disk encryption enforcement, OS patching, and remote lock/wipe across distributed global teams. | **$5 / employee / month** (Deel HR Core); **$29 / employee / month** (Global Payroll) | **Limited free tier** for basic HR features for small teams/startups; **no self-service free trial** for paid modules (live demos available) | **~$12 Billion** valuation ($500M+ ARR) |
| **[SentinelOne Singularity](https://sentinelone.com)** | Autonomous AI-driven EPP and EDR platform providing real-time behavioral threat prevention, automated ransomware rollback, and deep endpoint visibility across Windows, macOS, and Linux. | **$69.99 / endpoint / year** (Singularity Core); **$179.99 / endpoint / year** (Singularity Complete with full EDR) | **30-day free trial** (up to 60 days via select MSP partners) | **~$11.8 Billion** market cap (~$1.0B annual revenue) |
| **[Kolide (by 1Password)](https://kolide.com)** | Zero-trust device posture and honest-security platform built on `osquery` that verifies endpoint compliance (disk encryption, OS updates, firewall) before granting SSO access. | **$8.99 / user / month** (1Password Business tier, billed annually) | **14-day free trial** (no credit card required) | **~$6.8 Billion** valuation (1Password, $250M+ ARR) |
| **[Sophos Intercept X](https://sophos.com)** | Next-gen endpoint protection suite combining deep learning malware detection, anti-ransomware CryptoGuard, exploit prevention, and Managed Detection and Response (MDR). | **~$50–$70 / user / year** (Sophos Endpoint / Intercept X Advanced); **$108+ / user / year** (Sophos XDR) | **30-day free trial** (fully functional via Sophos Central or partners) | **~$3.9 Billion** valuation (Thoma Bravo buyout EV; $1.2B+ revenue) |
| **[Jamf Protect](https://jamf.com)** | Purpose-built macOS and mobile endpoint security and threat prevention solution mapping Apple telemetry directly to MITRE ATT&CK and enforcing CIS benchmarks. | **$3–$8 / device / month** (standalone, typically ~$5–$6/device/mo); **$12.50 / device / month** (Jamf for Mac bundle, 25-device min) | **14-day free trial** (available upon request/demo) | **~$1.75 Billion** market cap (~$627M–$690M annual revenue) |
| **[Huntress](https://huntress.com)** | Managed EDR, Identity Threat Detection (ITDR), and Security Awareness platform backed by a 24/7 SOC team hunting persistent footholds and ransomware across SMB and mid-market fleets. | **Quote-based via MSP/resellers** (standalone distributor options typically enforce a **50-endpoint minimum**) | **14-day free trial** (fully featured across Windows, macOS, and Linux; no credit card required) | **~$1.5B–$1.6B** valuation (~$100M–$212M est. ARR) |
| **[Kandji EDR & Device Harmony](https://kandji.io)** | Apple-focused endpoint security and MDM platform combining automated compliance remediation, zero-touch onboarding, and real-time behavioral Endpoint Detection and Response. | **~$2.40+ / device / month** (EDR add-on, 25-device min); **$30–$80+ / device / year** (combined suite, billed annually) | **14–21 day free trial** (available upon request through sales/demo) | **~$850 Million** valuation (~$60M–$66M est. revenue) |
| **[Bitdefender GravityZone](https://bitdefender.com)** | Unified endpoint security, risk analytics, and XDR platform offering multi-layered anti-malware, hypervisor-level introspection, and automated patch management. | **$32.50 / device / year** (Small Business Security, 10-device list); **$38.50 / device / year** (Business Security) | **30-day free trial** (fully functional cloud console deployment) | **~$600M–$1B** est. valuation (~$330M–$500M est. revenue) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Click any Stars_Badge to view its stargazers.*

- **[osquery (`osquery/osquery`)](https://github.com/osquery/osquery)** [![GitHub_Stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers)  
  Industry-standard open-source operating system instrumentation framework originally created at Facebook that exposes macOS, Linux, and Windows state as high-performance relational SQL tables.

- **[Wazuh (`wazuh/wazuh`)](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Flagship open-source XDR and SIEM platform providing unified endpoint threat detection, file integrity monitoring (FIM), vulnerability detection, rootkit scanning, and automated active response.

- **[Sigma (`SigmaHQ/sigma`)](https://github.com/SigmaHQ/sigma)** [![GitHub_Stars](https://img.shields.io/github/stars/SigmaHQ/sigma?style=social&color=white)](https://github.com/SigmaHQ/sigma/stargazers)  
  Generic and open signature format for SIEMs and EDRs that allows blue teams and threat hunters to describe relevant log events and endpoint detections in a vendor-agnostic YAML format.

- **[Falco (`falcosecurity/falco`)](https://github.com/falcosecurity/falco)** [![GitHub_Stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers)  
  CNCF graduated cloud-native runtime security and threat detection engine using eBPF and kernel probes to alert on anomalous process executions, privilege escalation, and container escapes.

- **[ClamAV (`Cisco-Talos/clamav`)](https://github.com/Cisco-Talos/clamav)** [![GitHub_Stars](https://img.shields.io/github/stars/Cisco-Talos/clamav?style=social&color=white)](https://github.com/Cisco-Talos/clamav/stargazers)  
  Ubiquitous open-source antivirus and anti-malware engine for detecting trojans, viruses, malware, and malicious payloads across Linux, Windows, macOS, and mail/file gateways.

- **[Fleet (`fleetdm/fleet`)](https://github.com/fleetdm/fleet)** [![GitHub_Stars](https://img.shields.io/github/stars/fleetdm/fleet?style=social&color=white)](https://github.com/fleetdm/fleet/stargazers)  
  Leading open-source device management (MDM) and `osquery` fleet orchestration platform—serving as a direct self-hostable alternative to Kolide and Jamf for continuous endpoint posture checks.

- **[Tetragon (`cilium/tetragon`)](https://github.com/cilium/tetragon)** [![GitHub_Stars](https://img.shields.io/github/stars/cilium/tetragon?style=social&color=white)](https://github.com/cilium/tetragon/stargazers)  
  CNCF open-source eBPF-based Security Observability and Runtime Enforcement engine capable of detecting and synchronously blocking malicious syscalls, file writes, and network sockets in the Linux kernel.

- **[Tracee (`aquasecurity/tracee`)](https://github.com/aquasecurity/tracee)** [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/tracee?style=social&color=white)](https://github.com/aquasecurity/tracee/stargazers)  
  Open-source runtime security and forensics tool powered by Linux eBPF that traces system calls and behavioral signatures to detect fileless malware and suspicious host activity.

- **[Velociraptor (`Velocidex/velociraptor`)](https://github.com/Velocidex/velociraptor)** [![GitHub_Stars](https://img.shields.io/github/stars/Velocidex/velociraptor?style=social&color=white)](https://github.com/Velocidex/velociraptor/stargazers)  
  Advanced open-source Digital Forensics and Incident Response (DFIR) and EDR platform using the Velociraptor Query Language (VQL) to hunt threats, collect artifacts, and quarantine hosts at scale.

- **[Chainsaw (`WithSecureLabs/chainsaw`)](https://github.com/WithSecureLabs/chainsaw)** [![GitHub_Stars](https://img.shields.io/github/stars/WithSecureLabs/chainsaw?style=social&color=white)](https://github.com/WithSecureLabs/chainsaw/stargazers)  
  Rapidly search and hunt through Windows Forensic Artefacts (EVTX, MFT, Registry) using built-in detection logic and Sigma rules for fast endpoint incident response.

- **[Hayabusa (`Yamato-Security/hayabusa`)](https://github.com/Yamato-Security/hayabusa)** [![GitHub_Stars](https://img.shields.io/github/stars/Yamato-Security/hayabusa?style=social&color=white)](https://github.com/Yamato-Security/hayabusa/stargazers)  
  Sigma-based threat hunting and fast forensics timeline generator for Windows event logs, built in Rust for high-speed endpoint triage.

- **[YARA-X (`VirusTotal/yara-x`)](https://github.com/VirusTotal/yara-x)** [![GitHub_Stars](https://img.shields.io/github/stars/VirusTotal/yara-x?style=social&color=white)](https://github.com/VirusTotal/yara-x/stargazers)  
  Next-generation Rust rewrite of YARA—the pattern-matching Swiss knife for malware researchers and endpoint scanners to identify and classify malware families.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Endpoint-Security-Protection&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Endpoint-Security-Protection&type=date&legend=top-left)

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add or update entries. Keep descriptions factual, include official links, and follow the existing formatting.

## 💖 Support

Thank you for exploring **Awesome Endpoint Security & Protection**! If you find this list helpful for your SecOps, blue-team, or research work, please consider giving the repository a **⭐ Star**, **🍴 Forking** it, or **📢 Sharing** it with your community.

If you'd like to support ongoing maintenance and curation, you can also [☕ Buy Me a Coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007).

## ⚠️ Disclaimer

This list is for informational and educational purposes only. Pricing, valuations, and Stars_Counts are snapshots and may change over time. Always verify licensing and terms directly with each vendor or project.

## ⭐ Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Endpoint-Security-Protection&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Endpoint-Security-Protection_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Endpoint-Security-Protection_growth.svg">
  </picture>
</a>
