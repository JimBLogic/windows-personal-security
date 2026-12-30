# Windows 11 Personal Security

[Español](README.es.md) · Independent educational guide · Version 0.3 · No installation required to start

<picture>
  <source media="(max-width: 979px)" srcset="assets/banner.compact.en.svg">
  <img src="assets/banner.en.svg" alt="Personal security · Windows 11">
</picture>

Review your everyday PC without interrupting work or games. Start with the firewall, antivirus and account recovery. Use a Windows 11 device you own or have permission to review.

**[First review · 20 minutes](checklist.en.md)** · [Six modules](#step-by-step-guides) · [Tools](tools.en.md)

**What you can verify.** The references show where to look. Testing on a physical PC is still pending. If a value is missing, record “unknown” and leave the setting as it is.

## Step-by-step guides

| Module | Estimated time |
| --- | --- |
| 1. [Windows Security: a guided review](guides/01-windows-protection.en.md) | 25–35 min |
| 2. [Accounts, passwords and recovery](guides/02-identity.en.md) | 20–40 min |
| 3. [Recoverable backups and encryption](guides/03-backup-recovery.en.md) | 30–45 min |
| 4. [Network privacy without disrupting gaming](guides/04-network-gaming.en.md) | 15–30 min |
| 5. [Lightweight monitoring and incident response](guides/05-monitoring.en.md) | 10–20 min weekly |
| 6. [Windows privacy and safer browsing](guides/06-privacy-browser.en.md) | 20–30 min |

[**Free and paid tool catalog**](tools.en.md) · [Local review worksheet](checklist.en.md) · [Sources and attribution](SOURCES.en.md)

<picture>
  <source media="(max-width: 979px)" srcset="assets/overview.compact.en.svg">
  <img src="assets/overview.en.svg" alt="Windows Security · Account recovery · Backups and restore · Network and gaming · Weekly monitoring · App and browser privacy">
</picture>

## Choose your path

| Path | What to do |
| --- | --- |
| **Free path with open-source tools** | Built-in Windows + Firefox/uBlock Origin, one password manager and MFA, independent backup. |
| **Proton free or paid** | Keep Windows protections; integrate Pass, Mail, Drive and VPN as needed, without duplicate vaults. |
| **Advanced** | Read-only PowerShell, restoration practice and monitoring separate from the daily PC. |

## Before you start

- Windows 11 on a device you own or are authorized to review. Basic path: no Python, Docker or additional privileges. Steps vary by edition, language and version; consult vendor documentation.
- Do not install every tool: choose one per function, verify sources, permissions and recovery, and make one reversible change at a time.
- Do not upload logs, identifiers, paths, keys or personal screenshots. Official reference screenshots are displayed in full with external annotations; they are not results from your PC. Other diagrams are original.
- Documentation reviewed against primary sources; no physical audit or gaming benchmarks have been run. A healthy reported state does not establish absence of compromise.

## Related projects, separate scopes

- [Firmware Integrity Baseline](https://github.com/JimBLogic/firmware-integrity-baseline) — compare fictional observations in an offline demo. Physical checks remain pending.
- [Defensive Homelab](https://github.com/JimBLogic/defensive-homelab-blue-team) — lab monitoring and response.
- [CyberDailyLog](https://github.com/JimBLogic/CyberDailyLog) — published vulnerability context, not a SIEM.
