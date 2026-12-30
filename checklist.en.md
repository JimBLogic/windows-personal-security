# Local review worksheet (do not upload results)

[Español](checklist.es.md) · [Home](README.md)

## First review · about 20 minutes

Read only. Leave installations, rule changes and recovery codes alone. If an organisation manages this PC, consult its IT team.

1. **5 min · [Firewall](guides/01-windows-protection.en.md).** Open *Firewall & network protection* in Windows Security. Note the active profile type and whether protection appears enabled. Omit the network name.
2. **5 min · [Antivirus](guides/01-windows-protection.en.md).** In *Virus & threat protection*, identify the provider and the most recent visible update date. If another tool manages protection, use its dashboard.
3. **5 min · [Recovery](guides/02-identity.en.md).** Identify a recovery method that would still be available if you lost your phone. Do not trigger it or copy its contents. Leave the recovery test pending.
4. **5 min · Decide.** If there is a warning, review [Protection history](guides/05-monitoring.en.md). If access is missing, record “unknown” and stop. If there are no outstanding warnings, plan a [practice restore](guides/03-backup-recovery.en.md) with a fictional file.

**Fictional example** · Public profile, firewall enabled, provider visible, update date unknown. Check the date with the provider next. Recovery is still untested.

## Private record

Copy the template into a local file outside this repo. Date, Windows version (without identifiers), and approximate duration. Mark the result expected, needs review, unknown, or not applicable. Absence of warnings is not proof of no threats.

| Check | Status | Next action / local evidence |
| --- | --- | --- |
| Firewall: profiles and active state | Not reviewed | |
| Defender: provider, updates, history | Not reviewed | |
| SmartScreen and active hours | Not reviewed | |
| One vault and MFA; recovery tested | Not reviewed | |
| Independent backup and restore | Not reviewed | |
| Recoverable encryption key | Not reviewed | |
| VPN: connectivity and performance (if used) | Not reviewed | |
| Monitoring: observation and action | Not reviewed | |
| Windows permissions and browser test | Not reviewed | |

Record the minimum necessary information. Do not store codes, credentials, screenshots, raw logs, network names, addresses or backup files in the repository.
