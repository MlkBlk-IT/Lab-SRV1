> ⚠️ **Note:** The rest of this repository (code, comments, scripts, docs, commits, issues) is written in **French**. Only this README is in English.

<div align="center">

<p align="center"><img src="https://raw.githubusercontent.com/MlkBlk-IT/MlkBlk-IT/main/assets/mlkblk-banner-v8.svg" width="100%" alt="MLKBLK — AI infrastructure & agent-platform builder" /></p>

<img src="https://img.shields.io/badge/Windows%20Server%202025-ea4335?style=for-the-badge&logo=windows&logoColor=ea4335&labelColor=0b1f4d" /> <img src="https://img.shields.io/badge/Hyper--V-009edc?style=for-the-badge&labelColor=0b1f4d" /> <img src="https://img.shields.io/badge/PowerShell-5391fe?style=for-the-badge&logo=powershell&logoColor=5391fe&labelColor=0b1f4d" /> <img src="https://img.shields.io/badge/Active%20Directory-4285f4?style=for-the-badge&labelColor=0b1f4d" />
<a href="https://github.com/MlkBlk-IT/Lab-SRV1/releases"><img src="https://img.shields.io/github/downloads/MlkBlk-IT/Lab-SRV1/total?style=for-the-badge&logo=github&label=Downloads&labelColor=0b1f4d&color=34a853" alt="Downloads" /></a>
<a href="https://github.com/MlkBlk-IT/Lab-SRV1"><img src="https://komarev.com/ghpvc/?username=MlkBlk-IT-Lab-SRV1&style=for-the-badge&color=4285f4&label=PAGE+VIEWS&labelColor=0b1f4d" alt="Page Views" /></a>

</div>

> **Part of the [MLKBLK-IT ecosystem](https://github.com/MlkBlk-IT)** — local-first AI infrastructure, native apps & security, CPU-only, `$0` budget, runtime-verified.
>
> **Ecosystem:** [ACT-AI](https://github.com/MlkBlk-IT/ACT-AI) · [Aurora](https://github.com/MlkBlk-IT/aurora-android) · [Smart RAM Booster](https://github.com/MlkBlk-IT/smart-ram-booster) · [Hermes](https://github.com/MlkBlk-IT/hermes-environment) · [KYRX](https://github.com/MlkBlk-IT/kyrx) · [IcyLoom](https://github.com/MlkBlk-IT/icy-loom) · [Osiris](https://github.com/MlkBlk-IT/osiris) · [IcyCache](https://github.com/MlkBlk-IT/icycache)


> **Isolated double-NAT lab**: hardened SRV1 (Windows Server 2025) + vulnerable target SRV2 (SMB)
> Dell Latitude 5420 — 32GB RAM, i7-1185G7, Iris Xe (0 VRAM)

## At a glance

| | |
|---|---|
| **What it is** | An isolated **double-NAT lab** — a hardened SRV1 (Windows Server 2025) facing a deliberately vulnerable SRV2 (SMB). |
| **Stack** | Windows Server 2025 · Hyper-V · PowerShell · Active Directory |
| **Host** | Dell Latitude 5420 — 32 GB RAM, i7-1185G7, Iris Xe (0 VRAM) |

## What's new — 2026-12-02 — Unified visuals & portfolio sync

| Tag | Change | Evidence |
|---|---|---|
| 🎨 ecosystem | Unified profile-hosted MLKBLK banner v5 + MLKBLK-IT ecosystem cross-link | commit `2bc0945` (2026-11-30) |
| 🔄 sync | Portfolio-wide timestamp & status synchronization across all MLKBLK-IT repos | 2026-12-02 |

## What's new — 2026-11-28 — Repository hygiene & unified visuals

| Tag | Change | Evidence |
|---|---|---|
| 🔐 security | Full-history secret scan | gitleaks 8.30.1 · all branches · 0 findings |
| 🧹 privacy | Git history sanitised: author identity → GitHub noreply; local network details redacted | verified on a fresh clone: 0 occurrences |
| 🛡️ hardening | GitHub secret scanning + push protection enabled | repository settings |
| 🎨 visuals | Unified MLKBLK banner v5 (same design system as the profile) | `docs/mlkblk-banner-v5.svg` |
| ⚠️ note | Commit SHAs changed with the history rewrite — re-clone, or `git fetch && git reset --hard origin/<branch>` | — |

## Architecture

```
Internet → [NAT Router/RRAS] → vSwitch_External → SRV1 (Win Server 2025)
                                                  ↓ vSwitch_Internal
                                               SRV2 (Win Server 2025 — vulnerable)
```

- **SRV1**: DHCP, DNS, RRAS/NAT, WSUS, Windows Admin Center — full hardening
- **SRV2**: SMB simulation with deliberate flaws (DNS recursion, IIS, anon FTP, MariaDB root, SMB Everyone:FC)

## Repository structure

```
├── 00_Fondations_Systeme/     # Host optimization, reinstall roadmap
├── 01_Architecture_Reseau/    # DOC-ARCH-001: isolated Hyper-V network architecture
├── 02_Securite_Hardening/     # SRV1 hardening documentation + scripts
├── 03_Identite_Domaine_AD/    # DOC-DOM-001: Active Directory planning
├── 04_Scripts_PowerShell/     # Automation scripts (maintenance, audit, security)
├── 05_Audits_et_Logs/         # Audit scripts + firewall/security logs
└── 06_Virtual_Machines/       # SRV2 documentation (network flaws, assessment)
```

## Proven artifacts

| Artifact | File | Proof |
|----------|------|-------|
| PowerShell scripts | `04_Scripts_PowerShell/` | 9 working scripts (.ps1) |
| Forensic audit | `05_Audits_et_Logs/Scripts/audit_forensics.ps1` | 38KB, Sysmon included |
| Infrastructure audit | `05_Audits_et_Logs/Scripts/audit_infrastructure.ps1` | 45KB |
| Firewall logs | `05_Audits_et_Logs/Logs/Firewall_Rules.txt` | 50KB of rules |
| AD documentation | `03_Identite_Domaine_AD/` | DOC-DOM-001 v1.0 → v1.1 |
| Network architecture | `01_Architecture_Reseau/` | DOC-ARCH-001 + fixed v2.0/v2.1 |

## Methodology

- Audit before action (timestamped transcripts)
- Hyper-V snapshots before every change
- Systematic secret masking `[MOT_DE_PASSE_MASQUE]`
- Document versioning (DOC-ARCH-001, DOC-DOM-001)

## Timeline

- **2026-05-24**: First script (AMT toggle)
- **2026-07-01**: Audit scripts v1→v12
- **2026-08-02**: Documentation v1.0
- **2026-08-22**: Published on GitHub

## Author

**Malik** — IT Support student (DEP), self-taught
Target specialization: Sysadmin + Cyber + AI + Cloud


## Ownership and license

[Project origin and evidence](PROJECT-ORIGIN.md) · [License](LICENSE)

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4285f4,33:ea4335,66:fbbc04,100:34a853&height=100&section=footer" width="100%" alt="" />

**⚡ Built on CPU. Proven on disk. ⚡**

</div>


---

<div align="center">

<sub>Original project and documentation by <strong>Malik Belkacemi · MLKBLK-IT</strong> · © 2026</sub>

</div>

---

<sub>Designed & orchestrated by **Malik Belkacemi ([MlkBlk-IT](https://github.com/MlkBlk-IT))** — IT student & hybrid AI systems/product builder in Montréal (CPU-only, `$0` budget, AI-assisted & runtime-verified).</sub>
