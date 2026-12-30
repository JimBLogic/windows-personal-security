# Windows Security: a guided review

[Español](01-windows-protection.es.md) · [Home](../README.md) · [Tool catalog](../tools.en.md)

**Estimated time:** 25–35 min · No additional privileges for the basic path; no tests performed on your device.

## 1. Find the real controls (2 minutes)

1. Press the Windows key, type **Windows Security**, and open the built-in application. Alternatively: Settings → Privacy & security → Windows Security → Open Windows Security.
2. On the overview, note whether a different antivirus provider manages protection. Don't run two real-time antivirus engines simply because more sounds better.
3. If this is a managed PC, do not bypass restrictions. Follow your IT policy. Check the [official overview](https://support.microsoft.com/en-us/windows/security/windows-security/windows-security-app-overview).

## 2. Firewall and network protection (8 minutes)

![Firewall profile reference: complete real screenshot with external callouts](../assets/official/firewall-and-network-protection.en.svg)

*Official Microsoft image, complete and unaltered; arrows outside the screenshot. Values are reference examples, not your device. Used with permission from Microsoft. [Official article](https://support.microsoft.com/en-us/windows/security/windows-security/firewall-and-network-protection-in-the-windows-security-app) · [Full-size original](https://support.microsoft.com/en-us/windows/media/firewall-and-network-protection.png).*

1. Open **Firewall & network protection**. Identify the active profile; a home network can be Private, an unknown Wi-Fi network should remain Public.
2. Open each profile and inspect the firewall status. A disabled or unexpected status deserves investigation, not a bulk reset.
3. Open **Allow an app through firewall** only to review existing exceptions. If a trusted game needs a rule, verify the publisher and use the smallest applicable exception; do not enable all network profiles or open router ports indiscriminately.
4. Return to the profiles page and confirm the expected status. **Evidence:** note the profile and enabled/unknown status locally, not the network name. [Official instructions and screenshot](https://support.microsoft.com/en-us/windows/security/windows-security/firewall-and-network-protection-in-the-windows-security-app).

## 3. Microsoft Defender Antivirus (10 minutes)

![Defender protection reference: complete real screenshot with external callouts](../assets/official/virus-and-threat-protection.en.svg)

*Official Microsoft image, complete and unaltered; arrows outside the screenshot. Values are reference examples, not your device. Used with permission from Microsoft. [Official article](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/virus-and-threat-protection-in-the-windows-security-app) · [Full-size original](https://support.microsoft.com/en-us/windows/media/virus-and-threat-protection.png).*

1. Open **Virus & threat protection** → Manage settings (if Defender is the provider). Review real-time protection, cloud-delivered protection and tamper protection if visible. Do not disable them to run games. Cloud services involve provider data processing: read the setting descriptions and decide knowingly.
2. Go back to Protection updates; check the last signature update. Run a quick scan if you want to check the current system, ideally when not playing.
3. Open **Protection history**; inspect pending action, timestamps and affected item locally. Don't restore or allow a detection merely because a game or forum says so.
4. Review the exclusions area without adding exclusions. Broad exclusions reduce visibility. A slow game is not enough justification. **Evidence:** provider, protection status and last update; detection history remains private. [Defender instructions](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/virus-and-threat-protection-in-the-windows-security-app) · [Protection history](https://support.microsoft.com/en-us/windows/security/windows-security/protection-history-in-the-windows-security-app).

## 4. Reputation and updates (5–10 minutes)

![App and browser control reference: complete real screenshot with external callouts](../assets/official/app-and-browser-control-1.en.svg)

*Official Microsoft image, complete and unaltered; arrows outside the screenshot. Values are reference examples, not your device. Used with permission from Microsoft. [Official article](https://support.microsoft.com/en-us/windows/security/windows-security/app-browser-control-in-the-windows-security-app) · [Full-size original](https://support.microsoft.com/en-us/windows/media/app-and-browser-control-1.png).*

- Open **App & browser control** → Reputation-based protection settings; review SmartScreen and potentially unwanted app protection. Smart App Control may not be available on every installation. Don't reset Windows just to change that setting.
- Settings → Windows Update → Advanced options → Active hours. Set a sensible window to avoid inconvenient restarts; leave update servicing enabled.
- Check **Device security** for reported protections, then use [Firmware Integrity Baseline](https://github.com/JimBLogic/firmware-integrity-baseline) for deeper firmware/TPM/Secure Boot evidence. Do not change firmware settings just to make a tile look green.
- [Official app control guide](https://support.microsoft.com/en-us/windows/security/windows-security/app-browser-control-in-the-windows-security-app) · [Active hours](https://support.microsoft.com/en-us/windows/deployment/updates-lifecycle/keep-your-pc-up-to-date-with-active-hours).

## 5. Optional technical checks (read-only)

Open **Windows PowerShell** via Start, not Command Prompt. No Python or Docker is required. First confirm commands exist:

```powershell
Get-Command Get-MpComputerStatus,Get-NetFirewallProfile -ErrorAction SilentlyContinue
```

If both exist, run the two queries separately. If a cmdlet is unavailable or access denied, register **unknown**. Do not elevate just to remove an unknown result.

```powershell
Get-MpComputerStatus | Select-Object AntivirusEnabled,RealTimeProtectionEnabled,AntivirusSignatureLastUpdated
Get-NetFirewallProfile | Select-Object Name,Enabled
```

These show OS-reported status, not proof of no malware. [Get-MpComputerStatus](https://learn.microsoft.com/en-us/powershell/module/defender/get-mpcomputerstatus) · [Get-NetFirewallProfile](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallprofile).

**Advanced (optional):** use the official [Defender performance analyzer](https://learn.microsoft.com/en-us/defender-endpoint/tune-performance-defender-antivirus) when a measurable slowdown occurs. Some operations require elevated permissions; recordings may contain process and file paths. Keep them local; review documentation and resource use before recording. Never disable protection merely for a comparison.

**Stop and seek help:** an unexplained disabled protection, repeated unwanted detection or evidence of active compromise. Follow [monitoring and response](05-monitoring.en.md), not a new exclusion.

[Back to guide](../README.md) · [Sources and attribution](../SOURCES.en.md)
