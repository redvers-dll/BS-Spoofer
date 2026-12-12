<div align="center">

# BADSECTOR - BS-Spoofer

### Windows Hardware Identity Manager, Deterministic Seed Vault & Profile Cleaner

[![Platform](https://img.shields.io/badge/Platform-Windows%20Desktop-0a0a0a?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI0QwRkUwMSI%2BPHBhdGggZD0iTTIgMmg5LjV2OS41SDJWMnptMTAuNSAwSDIydjkuNWgtOS41VjJ6TTIgMTIuNWg5LjVWMjJIMnYtOS41em0xMC41IDBIMjJWMjJoLTkuNXYtOS41eiIvPjwvc3ZnPg%3D%3D)](https://badsector.cc)
[![Seeds](https://img.shields.io/badge/Seeds-SHA--256%20Deterministic-0a0a0a?style=for-the-badge&logo=bitwarden&logoColor=D0FE01)](https://badsector.cc)
[![Backups](https://img.shields.io/badge/Vault-Auto--Backup%20%26%20Diff-0a0a0a?style=for-the-badge&logo=icloud&logoColor=D0FE01)](https://badsector.cc)
[![Modules](https://img.shields.io/badge/Profiles-System%20%7C%20FiveM%20%7C%20Fortnite%20%7C%20ROB%20RUN-D0FE01?style=for-the-badge&logo=windows&logoColor=0a0a0a)](https://badsector.cc)

<p align="center">
  <b>Inspect, rotate, and back up Windows hardware identifiers and application caches from one clean dashboard.</b><br/>
  Built with <b>SHA-256 deterministic seeds</b>, <b>automatic snapshot backups with diff preview</b>, a live <b>Hardware Inspector</b>, and dedicated profiles for <b>System HWID</b>, <b>FiveM</b>, <b>Fortnite</b>, and <b>ROB RUN</b>, all inside one dark Obsidian + Neon Lime interface.
</p>

<p align="center">
  <a href="#why-bs-spoofer">Why BS-Spoofer</a> &bull;
  <a href="#system-hwid--hardware-inspector">System HWID</a> &bull;
  <a href="#dedicated-application-profiles">Profiles</a> &bull;
  <a href="#backup-vault--deterministic-seeds">Backup &amp; Seeds</a> &bull;
  <a href="#privacy-safety--intended-use">Privacy &amp; Safety</a>
</p>

<br/>

<img src="Github1.png" alt="BS-Spoofer - Main Preview" width="100%" />

</div>

> [!IMPORTANT]
> **Privacy, Testing & Educational Use Only:** BS-Spoofer is designed for authorized system administrators, QA/compatibility testers, and privacy-conscious users managing their own Windows machines. **Do not** use this software to violate third-party Terms of Service, bypass legitimate security controls, or modify systems you do not own.

---

## Why BS-Spoofer?

Manually editing Windows registry identifiers, network adapter MAC addresses, and local application caches is error-prone and difficult to reverse if something goes wrong.

**BS-Spoofer** keeps every change structured, traceable, and reversible:

- **Deterministic `SHA-256` Seeds:** Generates consistent, reproducible identifiers across system restarts so your machine identity stays stable until you intentionally rotate the seed.
- **Automatic Snapshot Backups & Diff:** Saves a local backup snapshot before applying changes, lets you compare `MachineGuid` and `ProductId` diffs, and restores previous states in one click.
- **Live Hardware Inspector:** View and copy your current `MachineGuid`, `SMBIOS UUID (WMI)`, `Windows ProductId`, `Host / Workstation`, `Primary MAC Address`, and ready volumes/adapters in real time.
- **Dedicated Profile Workflows:** Switch between **System HWID**, **FiveM**, **Fortnite**, and **ROB RUN** presets, with built-in **Console** diagnostics and **Consent** controls.

---

## System HWID & Hardware Inspector

Rotate core Windows hardware and OS fingerprint identifiers individually, or use **Select All** / **Clear** to configure a custom system profile.

| Identifier | Scope / Target |
| :--- | :--- |
| **Spoof MachineGuid (Registry + WMI)** | Rotates the Windows Cryptography `MachineGuid` identifier. |
| **Spoof Volume Serials (All Drives)** | Updates volume serials across all mounted local storage volumes. |
| **Spoof MAC Addresses (All Adapters)** | Rotates network adapter addresses under Network Class `{4d36e972-e325-11ce-bfc1-08002be10318}`. |
| **Spoof SMBIOS UUID** | Rotates the motherboard / system firmware UUID. |
| **Spoof Windows ProductId** | Updates `ProductId` in `HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion`. |
| **Spoof Computer Name** | Generates and applies a randomized `DESKTOP-XXXXXXX` hostname. |
| **Spoof Telemetry & Advertising IDs** | Resets `SQMClient MachineId` and Windows `AdvertisingInfo` identifiers. |

### Hardware Inspector Panel
- **Instant Rescan & Copy:** Inspect live `MACHINE GUID`, `SMBIOS UUID (WMI)`, `WINDOWS PRODUCT ID`, `HOST / WORKSTATION`, `PRIMARY MAC ADDRESS`, and `VOLUMES & ADAPTERS` counts with one-click clipboard copy.

<div align="center">
  <img src="SystemHWID.png" alt="BS-Spoofer - System HWID & Hardware Inspector" width="90%" />
</div>

---

## Dedicated Application Profiles

### 1. FiveM (`CfX / CitizenFX / Rockstar`)
Cache cleanup and hardware identity reset tailored for FiveM environments, with **Auto-Backup Enabled** before any change is applied.
- **Clear FiveM Local Cache** (`%LocalAppData%\FiveM`)
- **Clear CitizenFX Roaming Data** (`%AppData%\CitizenFX`)
- **Reset DigitalEntitlements Cache** (`XboxGameOverlay` & entitlement cache)
- **Spoof Windows MachineGuid**, **Spoof Volume Serials**, and **Spoof Physical MAC Addresses** (active non-loopback adapters)
- Dedicated **FiveM Profile Seed** with one-click **Rotate**

<div align="center">
  <img src="FIveM.png" alt="BS-Spoofer - FiveM Profile" width="90%" />
</div>

### 2. Fortnite (`Standard Profile`)
Standard Windows registry reset and Epic Games Launcher cache cleanup, with restart guidance so Windows refreshes all cached identifiers cleanly.
- **Spoof MachineGuid** (Standard Windows registry reset) & **Spoof Volume Serials** (all ready local partitions)
- **Clear Epic Games Launcher Cache** (`%LocalAppData%\EpicGamesLauncher`)
- Dedicated **Fortnite Profile Seed** with one-click **Rotate**
- *Upcoming Module (`SOON`):* Deep hardware options (`SMBIOS UUID`, `Disk Serials`, `CPU ProcessorId`)

<div align="center">
  <img src="Fortnite.png" alt="BS-Spoofer - Fortnite Profile" width="90%" />
</div>

### 3. ROB RUN (`Kefir / Steam`)
System ID reset and local game cache cleanup for ROB RUN without touching core game installation files.
- **Clear Easy Anti-Cheat identity cache** (local cache folders only, game files untouched)
- **Clear ROB RUN local cache** (`ROBRUN` / `RobRun` Saved config folders)
- **Spoof MachineGuid**, **Spoof Volume Serials**, **Spoof MAC Addresses**, and **Spoof Windows ProductId**

<div align="center">
  <img src="RobRun.png" alt="BS-Spoofer - ROB RUN Profile" width="90%" />
</div>

<!-- Optional Upcoming RING0 / Console / Consent Screenshots:
<div align="center">
  <img src="YOUR_RING0_OR_CONSOLE_IMAGE.png" alt="BS-Spoofer - Console & Diagnostics" width="90%" />
</div>
-->

---

## Backup Vault & Deterministic Seeds

### Backup Vault & Snapshot Diff
- **Automatic & Manual Snapshots:** Click **CREATE BACKUP** anytime or rely on automatic pre-apply snapshots stored in `C:\ProgramData\BADSECTOR\Spoofer\backups`.
- **Snapshot Diff & Restore:** Preview exact `MachineGuid` and `ProductId` changes before restoring any saved snapshot via **RESTORE SELECTED**.

### Deterministic Seed Vault
- **Consistent Across Restarts:** Seeds are derived using `SHA-256` and stored locally in `%ProgramData%\BADSECTOR\Spoofer\seeds`.
- **Per-Profile Seed Rotation:** Independently rotate your **FiveM Profile Seed** or **Fortnite Profile Seed** whenever you need a fresh deterministic identity.

<div align="center">
  <img src="Backup%26Seed.png" alt="BS-Spoofer - Backup & Deterministic Seeds" width="90%" />
</div>

---

## Privacy, Safety & Intended Use

- **Local-First Snapshots & Seeds:** All registry backups, snapshot diffs, and `SHA-256` deterministic seeds are stored locally on your machine under `%ProgramData%\BADSECTOR\Spoofer\`.
- **Reversible Operations:** Built-in **Consent** prompts, diagnostic **Console** logging, and automatic **Backup Vault** snapshots ensure every system modification can be audited and reverted safely.
- **Authorized Systems Only:** Use BS-Spoofer strictly on personal or authorized Windows machines for privacy hardening, testing, and educational research. The user assumes full responsibility for compliance with applicable laws and platform terms.

---

<div align="center">

### Want to see BS-Spoofer in action?

Explore the full **BADSECTOR** suite, live previews, and more tools on our website.

<br/>

[![Explore BS-Spoofer at badsector.cc](https://img.shields.io/badge/EXPLORE%20FULL%20SUITE%20AT-BADSECTOR.CC-D0FE01?style=for-the-badge&labelColor=0a0a0a&logo=rocket&logoColor=D0FE01)](https://badsector.cc)

<br/><br/>

<sub>&copy; BADSECTOR &bull; <a href="https://badsector.cc">badsector.cc</a> &bull; BS-Spoofer</sub>

</div>
