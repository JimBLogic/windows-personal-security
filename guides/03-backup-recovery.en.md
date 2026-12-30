# Recoverable backups and encryption

[Español](03-backup-recovery.es.md) · [Home](../README.md) · [Tool catalog](../tools.en.md)

**Estimated time:** 30–45 min · No additional privileges for the basic path; no tests performed on your device.

## 1. Choose a recoverable backup, not only sync

![File History reference: complete real screenshot with external callouts](../assets/official/windows-file-history-backup-screenhot.en.svg)

*Official Microsoft image, complete and unaltered; arrows outside the screenshot. Values are reference examples, not your device. Used with permission from Microsoft. [Official article](https://support.microsoft.com/en-us/windows/experience/backup-recovery/backup-and-restore-with-file-history) · [Full-size original](https://support.microsoft.com/en-us/windows/media/windows-file-history-backup-screenhot.png).*

1. Identify irreplaceable files: personal documents, photographs and project source that do not already have tested copies.
2. Aim for three copies, two types of storage, one off-site or independently protected; at least one copy should be disconnected or otherwise protected from routine edits. A sync service alone can replicate deletions.
3. Check that the backup destination is the intended drive, has sufficient free space and is not your only copy. Do not format anything for this exercise.

**Built-in Windows route:** connect an external drive you own; Control Panel → System and Security → File History. Choose the correct drive and enable it only after confirming the destination. Use the [official screenshots and instructions](https://support.microsoft.com/en-us/windows/experience/backup-recovery/backup-and-restore-with-file-history).

## 2. Restore a harmless test file (15 minutes)

1. Create a new text file named `backup-practice.txt` in a practice folder covered by the backup solution. Write a harmless sample sentence.
2. Run the backup, verify a stored version exists, keep a separate reference copy of the initial content, then make a second version with different text.
3. Restore the first version **to a different folder**, not over the original. With File History use Previous Versions and the available restore-to destination; with other tools use its supported restore procedure.
4. Compare both copies visually or with the optional read-only SHA-256 comparison below. A matching digest of two known copies demonstrates exact bytes for this file, not complete system integrity.

PowerShell optional prerequisites: open Windows PowerShell, check `Get-Command Get-FileHash -ErrorAction SilentlyContinue`. Create practice folders `reference` and `restored` in the same directory and place the initial reference and restored version in them respectively. From that directory:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\reference\backup-practice.txt'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\restored\backup-practice.txt'
```

Use the paths that actually exist, not real private files. Compare the digest of the original version with the restored version. If the contents differ, do not claim success.

## 3. Alternatives for data protection

| Tool | Purpose | Important distinction |
| --- | --- | --- |
| [restic source and docs](https://github.com/restic/restic) | Encrypted versioned backups, Windows/Linux, BSD-2-Clause | Command-line and repository password; test with harmless data and consult official docs. |
| [Cryptomator source](https://github.com/cryptomator/cryptomator) | Client-side file encryption before cloud synchronization | Not backup by itself; desktop source under GPLv3 with commercial licensing options. |
| [Syncthing FAQ](https://docs.syncthing.net/users/faq.html) | Device-to-device synchronization | Changes/deletions can propagate; separate backup required. |
| [Proton Drive version history](https://proton.me/support/version-history) | Hosted encrypted storage and version history | Free/paid plans have limits; independent offline restore copy still recommended. |

## 4. Disk encryption and suspected compromise

Search Start for **Manage BitLocker** or review Settings → Privacy & security → Device encryption (if available). Different Windows editions and hardware expose different options. Verify you can retrieve the recovery key from a different trusted device, and keep it separate from the encrypted drive. Do not enable, disable or alter disk encryption without a tested recovery route. [Official BitLocker recovery guidance](https://support.microsoft.com/en-us/windows/security/encryption/back-up-your-bitlocker-recovery-key).

If compromise is suspected, preserve evidence and use a clean device to review accounts. A rebuild should come from official installation media and carefully selected personal files; don't restore unknown executables, scripts or an unreviewed full image to a supposedly clean PC.

**Evidence:** timestamp, backup destination class (not path), selected restored sample, result match/mismatch/unknown. Never publish actual keys, file names or screenshots.

**Advanced:** use restic on a disposable test folder before applying it to private data. Check restore, repository verification, storage permissions and password recovery first; do not run destructive cleanup commands on real backups.

[Back to guide](../README.md) · [Sources and attribution](../SOURCES.en.md)
