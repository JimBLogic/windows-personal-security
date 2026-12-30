# Tool catalog and selection criteria

[Español](tools.es.md) · [Home](README.md)

Do not install everything. Built-in tools, open-source software, free proprietary software and subscription services are different categories. Plans change: check the official terms before paying. No affiliate links or claims of independent auditing of all providers.

Discovery inspiration: [PrivacyTools (discovery inspiration)](https://privacytools.io/). The site includes advertising; we use its categories to guide discovery, not its rankings as evidence. Each recommendation links to its author's documentation or repository.

| Need | Tool / source | Model | When to choose & limitations |
| --- | --- | --- | --- |
| ![](assets/icons/shield.svg) OS protection | [Windows Security](https://support.microsoft.com/en-us/windows/security/windows-security/windows-security-app-overview) | Included in Windows, proprietary | Default baseline, no extra antivirus required if appropriate. |
| ![](assets/icons/browser.svg) Browser | [Firefox tracking protection](https://support.mozilla.org/en-US/kb/enhanced-tracking-protection-firefox-desktop) | Free, open-source browser | Start with Standard ETP; test Strict after changes. |
| ![](assets/icons/browser.svg) Tracker blocking | [uBlock Origin](https://github.com/gorhill/uBlock) | Free · GPLv3 | Use Firefox and the official add-on; don't stack blockers. |
| ![](assets/icons/key.svg) Passwords, offline | [KeePassXC source and GPL-3.0](https://github.com/keepassxreboot/keepassxc) | Free · GPLv3 | Local encrypted database; independent recovery and backup. |
| ![](assets/icons/key.svg) Passwords, hosted | [Bitwarden licenses](https://github.com/bitwarden/clients/blob/main/LICENSE.txt) | Free + paid · mixed licenses | Free personal tier; some code uses a commercial license. |
| ![](assets/icons/key.svg) Passwords/aliases | [Proton Pass security and app source](https://proton.me/pass/security) | Free + paid · apps open source | Optional hosted vault; review recovery and plan limits. |
| ![](assets/icons/key.svg) Authenticator | [Aegis (Android)](https://github.com/beemdevelopment/Aegis) | Free · open source, Android | Use independently of the primary vault if suitable. |
| ![](assets/icons/key.svg) Authenticator | [2FAS iOS](https://github.com/twofas/2fas-ios) | Free app / project source, iOS | Check the recovery procedure before replacing a factor. |
| ![](assets/icons/key.svg) Authenticator | [Proton Authenticator](https://proton.me/authenticator) | Free · open source | Local without account or optional sync; maintain independent recovery. |
| ![](assets/icons/storage.svg) Encrypted file storage | [Cryptomator source](https://github.com/cryptomator/cryptomator) | Desktop FOSS GPLv3; other offerings vary | Encrypts files before upload; not a backup. |
| ![](assets/icons/storage.svg) Local backup | [restic source and docs](https://github.com/restic/restic) | Free · BSD-2-Clause | Versioned encrypted backup; test restore first. |
| ![](assets/icons/storage.svg) Synchronization | [Syncthing FAQ](https://docs.syncthing.net/users/faq.html) | Free · source available MPL-2.0 | Sync is not a backup; independent copy required. |
| ![](assets/icons/mail.svg) Mail | [Proton Mail encryption explained](https://proton.me/support/proton-mail-encryption-explained) | Free + paid hosted service | External normal email is not automatically E2EE. |
| ![](assets/icons/storage.svg) Cloud storage | [Proton Drive version history](https://proton.me/support/version-history) | Free + paid hosted service | Version history subject to provider plan; keep offline copy. |
| ![](assets/icons/network.svg) VPN | [Proton VPN for Windows](https://protonvpn.com/support/protonvpn-windows-vpn-application) | Free + paid service | Optional tunnel; does not replace endpoint protection. |
| ![](assets/icons/message.svg) Messaging | [Signal Desktop source](https://github.com/signalapp/Signal-Desktop) | Free · desktop code AGPLv3 | Linked phone; does not protect a compromised endpoint. |
| ![](assets/icons/monitor.svg) Monitoring | [Microsoft Sysinternals Autoruns](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns) | Free Microsoft utility, proprietary | Optional observation; do not remove unknown entries. |
| ![](assets/icons/monitor.svg) Monitoring lab | [Defensive Homelab](https://github.com/JimBLogic/defensive-homelab-blue-team) | Project lab · see its repo | Separate isolated practice from the daily PC. |

## How to decide before installing

1. Identify the actual threat and whether an existing tool already covers it.
2. Verify the official site, requirements, publisher/signature and license of the specific component. Source availability does not automatically imply a free license or guaranteed safety.
3. Choose least privilege and review provider dependence, backups, export and exit options.
4. Install one tool at a time and test a non-sensitive task, recovery and everyday functionality. Revert if worse.

**Proton as an option, not a requirement:** [Proton plans](https://proton.me/support/proton-plans). If you already use a paid bundle, keeping it instead of adding duplicate services can be sensible. Secure the primary account and keep recovery outside it. Concentration of services adds convenience but creates a common dependency.

See also: [Identity and accounts](guides/02-identity.en.md), [Backups](guides/03-backup-recovery.en.md), [Networking and gaming](guides/04-network-gaming.en.md), [Browsing and privacy](guides/06-privacy-browser.en.md).
