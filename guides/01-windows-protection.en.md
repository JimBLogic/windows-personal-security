# Windows protection

[Español](01-windows-protection.es.md) · [Home](../README.md)

![Windows protection — original educational diagram](../assets/01-windows-protection.en.svg)

## 1. Check

Open Start → Windows Security → Firewall & network protection. Check the active network profile and that the firewall is on. Prefer a specific, justified application exception to a broad port or directory exception. Do not change corporate policies.

## 2. Review

Open Virus & threat protection. Check the active antivirus provider, protection updates, real-time protection and protection history. Do not disable Defender or create game-folder exclusions simply to improve FPS.

## 3. Verify

Open App & browser control. Review reputation-based protection; note that Smart App Control availability depends on the installation. Use Windows Update active hours rather than disabling updates.

## 4. Advanced / optional

Optional: open Windows PowerShell (not CMD). Run `Get-Command Get-MpComputerStatus,Get-NetFirewallProfile -ErrorAction SilentlyContinue` first. If available, inspect `Get-MpComputerStatus | Select-Object AntivirusEnabled,RealTimeProtectionEnabled,AntivirusSignatureLastUpdated` and `Get-NetFirewallProfile | Select-Object Name,Enabled`. These are read-only queries; unavailable or access denied means unknown, not disabled. Ask an administrator only if appropriate.

## Official sources and further reading

- [Windows Security / Seguridad de Windows](https://support.microsoft.com/en-us/windows/security/windows-security/windows-security-app-overview)
- [Firewall](https://support.microsoft.com/es-es/windows/security/windows-security/firewall-and-network-protection-in-the-windows-security-app)
- [Antivirus](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/virus-and-threat-protection-in-the-windows-security-app)
- [App & browser control / Control de aplicaciones](https://support.microsoft.com/es-es/windows/security/windows-security/app-browser-control-in-the-windows-security-app)
- [Get-Command](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-command)

[Record results privately](../checklist.en.md)
