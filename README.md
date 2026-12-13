# MZguard-IDS

MZGuard is a real-time Intrusion Detection System (IDS) and endpoint security platform for Windows (Windows 7, 10, 11, and Server). Designed to run alongside your existing antivirus rather than replacing it, MZGuard monitors system behavior, script execution, device activity, and network traffic locally to stop ransomware, keyloggers, exploit carriers, and advanced attack patterns.

- **24+ Protection Modules** across privacy, ransomware defense, exploit prevention, USB security, and network monitoring
- **50+ Curated Detection Rules** including YARA signatures and threat packs for C2 and botnet patterns
- **100% Local and Open-Source** with offline analysis, no telemetry, and full auditability (MIT License)

---

## Table of Contents

1. [Demo](#demo)
2. [Overview](#overview)
3. [Privacy and Identity (8 Modules)](#privacy-and-identity-8-modules)
4. [Security and Threat Prevention (11 Modules)](#security-and-threat-prevention-11-modules)
5. [System Hardening and Response](#system-hardening-and-response)
6. [Ransomware Shield and USB Defense](#ransomware-shield-and-usb-defense)
7. [Enhanced IDS and Firewall](#enhanced-ids-and-firewall)
8. [System Requirements](#system-requirements)
9. [Privacy and Compliance](#privacy-and-compliance)
10. [Resources and License](#resources-and-license)

---

## Demo

See the MZGuard Agent workflow and real-time protection interface in action:

- [Watch MZGuard Agent Demo (WebM)](https://mzguard.com/assets/media/mzguard-agent.webm?v=1)

---

## Overview

Where traditional antivirus software relies primarily on static file signatures, MZGuard watches how processes, scripts, devices, and network connections behave in real time. Every block and allow decision is recorded in a unified timeline, keeping controls transparent and user-governed.

Key design principles:
- **Companion Architecture**: Works alongside Microsoft Defender and third-party antivirus suites without conflicts.
- **User-Controlled Decisions**: Interactive consent prompts and a Smart Allowlist prevent disruption to legitimate workflows.
- **Offline by Design**: All inspection and decision-making run locally on the endpoint without external API calls or cloud uploads.

---

## Privacy and Identity (8 Modules)

User-controlled defenses designed to stop credential theft, silent surveillance, and payment redirection. Each module displays its live status and logs every decision for review.

| Module | Mode | Description |
| :--- | :--- | :--- |
| **Anti-Keylogger Protection** | `ACTIVE` | Adds a protective layer against keyloggers, credential stealers, and form-grabbers with user-confirmed actions to minimize false blocks. |
| **Screenshot Protection** | `ACTIVE` | Blocks unauthorized screenshots on sensitive workflows using an invisible protection layer to prevent screen scraping and data leakage. |
| **Screen Share Monitor** | `ACTIVE` | Monitors screen sharing inside browsers and conferencing tools, requiring explicit user consent before capture or broadcast. |
| **Clipboard Hijacking Protection** | `ACTIVE` | Detects suspicious clipboard modifications such as address or IBAN swapping to stop silent payment redirection. |
| **Camera Protection** | `CONTROLLED` | Monitors webcam access system-wide with OS-level blocking and allow or deny policies for trusted applications. |
| **Microphone Protection** | `CONTROLLED` | Monitors microphone access system-wide with OS-level blocking to reduce the risk of silent audio recording. |
| **Crypto Wallet Protection** | `ACTIVE` | Detects and blocks clipboard address substitution during cryptocurrency transfers with real-time actionable alerts. |
| **Banking IBAN Protection** | `ACTIVE` | Detects and blocks IBAN or payment code substitution during copy-and-paste operations in banking and invoice workflows. |

---

## Security and Threat Prevention (11 Modules)

Multi-layer behavioral defense targeting ransomware encryption, Living-off-the-Land techniques, boot tampering, and persistence mechanisms.

| Module | Mode | Description |
| :--- | :--- | :--- |
| **File System Monitor** | `ACTIVE` | Detects ransomware-like patterns such as mass file modifications and rapid renames, interrupting activity before encryption spreads. |
| **Process Monitor** | `ACTIVE` | Watches for process injection, process hollowing, and abnormal parent-child process chains. |
| **PowerShell Protection** | `ACTIVE` | Flags encoded or obfuscated scripts and blocks high-risk command flows. |
| **Command-Line Protection** | `ACTIVE` | Detects destructive CLI commands and protects against backup sabotage. |
| **Shadow Copy Protection** | `ACTIVE` | Protects Windows restore points and blocks unauthorized Volume Shadow Copy deletion attempts. |
| **File Download Protection** | `ACTIVE` | Inspects downloaded files before execution, offering block, quarantine, or allow actions. |
| **Legacy File Protection** | `ACTIVE` | Enforces guardrails around document and attachment workflows commonly abused for initial compromise. |
| **System Process Filtering** | `ACTIVE` | Verifies the identity and origin of critical Windows system processes to catch lookalike malware. |
| **Bcdedit Protection** | `ACTIVE` | Prevents boot configuration tampering aimed at disabling Windows recovery options. |
| **USB Malware Protection** | `ACTIVE` | Monitors removable media on insertion and blocks suspicious autorun-style execution with optional rule-based checks. |
| **Persistence Monitor** | `ACTIVE` | Detects unauthorized persistence attempts across startup entries, scheduled tasks, registry keys, and WMI. |

---

## System Hardening and Response

Tools built to audit Windows configuration integrity, neutralize exploit payloads, and streamline incident response.

- **Exploit Guard (YARA-Driven)**: Scans high-risk payload carriers before they become incidents:
  - Office documents: suspicious macros and embedded payloads.
  - PDF files: risky scripts and embedded executables.
  - Executables and script launch patterns.
- **Unified Security Logs**: Centralized event timeline across all protection modules, recording every blocked and allowed action with export support for IT and SOC workflows and direct navigation from any log entry to its corresponding module.
- **System Integrity Scanner**: Hardening checklist that flags weak or tampered Windows settings (including Defender state, firewall profiles, and core services) with guided remediation steps.
- **Quarantine and Response**: Isolate suspicious files for inspection, enforce persistent blocks on recurring detections, or approve items with a documented reason.
- **Smart Allowlist**: Tune detections without disabling protection. Keep trusted developer and admin tools running smoothly while high-risk behaviors remain monitored.

---

## Ransomware Shield and USB Defense

- **Ransomware Shield**: Establishes protected zones for critical user data with early warning signals, clear severity levels, and a built-in recovery workflow supporting automatic backups and file restoration.
- **BadUSB Shield**: Detects non-human input timing and patterns from HID-style devices to block scripted keystroke injection from unknown USB hardware, while keeping trusted devices allowlisted.
- **Removable Media Control**: Complements BadUSB Shield with insertion-time checks and autorun prevention via USB Malware Protection.

---

## Enhanced IDS and Firewall

Real-time network visibility and enforcement integrated directly into Windows Firewall so every block remains inspectable and controllable.

- **Active Threat View**: Inspects active connections by process, remote IP address, local/remote ports, and the enforcement action taken.
- **Rules Workspace**: Manage basic rules, network rules, and threat protections from a single interface.
- **Threat Packs**: Curated detection rules targeting common command-and-control (C2), backdoor, and botnet patterns.
- **DDoS and Rate-Limiting Protections**: Mitigates abnormal connection floods and anomalous outbound/inbound bursts.

---

## System Requirements

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **Operating System** | Windows 7 / 10 (64-bit) / Server | Windows 11 (64-bit) |
| **Memory (RAM)** | 4 GB (50 to 100 MB idle footprint) | 8 GB or more |
| **Disk Space** | 100 MB free | 500 MB free (SSD) |
| **Runtime** | .NET Framework 4.8 or later | Latest .NET Framework 4.8+ |
| **Privileges** | Administrator rights required | Administrator rights required |

---

## Privacy and Compliance

MZGuard is architected for environments with strict data-minimization and audit requirements (including GDPR and NIS2 alignment):
- Runs completely offline on the local endpoint.
- Does not transmit telemetry, files, metadata, or personal data to external servers.
- Focuses on local behavioral and system-call patterns rather than cloud-based file uploads.

---

## Resources and License

- **Website**: [mzguard.com](https://mzguard.com/)
- **Features Overview**: [mzguard.com/features.html](https://mzguard.com/features.html)
- **Author**: Vincenzo Chieppa ([github.com/mzguardit](https://github.com/mzguardit))
- **License**: MIT License
