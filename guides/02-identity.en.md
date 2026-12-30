# Accounts, passwords and recovery

[Español](02-identity.es.md) · [Home](../README.md) · [Tool catalog](../tools.en.md)

**Estimated time:** 20–40 min · No additional privileges for the basic path; no tests performed on your device.

## 1. Choose one vault (5 minutes)

![Account recovery workflow](../assets/identity.en.svg)

**Visual reference from the KeePassXC Team** · [Creating a database, figure 12](https://keepassxc.org/docs/KeePassXC_GettingStarted#_creating_your_first_database). Locate the database name and the button to continue. You can follow the example without creating a real vault.

- **Free and local:** [KeePassXC setup](https://keepassxc.org/docs/KeePassXC_GettingStarted). Download from the official site, create an encrypted KDBX database protected by a strong unique passphrase, add a dummy entry and reopen it. Store and test an independent encrypted backup. Keep any key file and database from becoming the sole copies of each other.
- **Free hosted option:** [Bitwarden personal plans](https://bitwarden.com/pricing/). Use the official client and a unique master password; its [client source licenses](https://github.com/bitwarden/clients/blob/main/LICENSE.txt) are mixed, so not every feature is unrestricted FOSS.
- **Proton option:** [Proton Pass setup](https://proton.me/support/pass-setup). Free and paid tiers exist; the [Proton Pass security and app source](https://proton.me/pass/security) describes open-source apps. Paid plans are optional and add service features; do not confuse free software with a free hosted service.

Choose one primary vault. Before migrating an existing vault, test login and restore on a trusted second device. Export formats can be plaintext; use the documented workflow and avoid uploading exports. Don't delete the original vault until the replacement and recovery are verified.

## 2. Protect the vault's account first

1. Open the account directly from the official website. Check the sign-in and security settings and make a unique password.
2. Enable an available additional factor. Prefer passkeys or hardware security keys when supported and appropriately backed up; authenticator codes can still be phished.
3. Keep recovery codes separately offline. Test access from another trusted device while the existing session remains open.
4. Review active sessions and recovery contact methods. Remove only sessions you understand; for a suspicious session, use a known clean device and follow account recovery guidance.

For Proton: [Proton MFA](https://proton.me/support/two-factor-authentication-2fa) · [Proton recovery](https://proton.me/support/set-account-recovery-methods) · [Proton Pass passkeys](https://proton.me/support/pass-use-passkeys).

## 3. Open-source mobile authenticator alternatives

| Option | Suitable for | Important limit |
| --- | --- | --- |
| [Aegis (Android)](https://github.com/beemdevelopment/Aegis) | Android, free/open source, encrypted vault | Check its backup and recovery process first. |
| [2FAS iOS](https://github.com/twofas/2fas-ios) / [2FAS Android](https://github.com/twofas/2fas-android) | iOS or Android, source available | Verify the platform-specific backup and migration process. |
| [Proton Authenticator](https://proton.me/authenticator) | Windows, Linux, iOS and Android; free/open source | Works locally without an account; retain independent recovery if syncing with Proton. |

Existing Authy/Google Authenticator users need not migrate immediately. Add the new factor or re-enroll it with each service's official instructions; confirm a new login and recovery before removing any old method. Never share QR codes, secret seeds or one-time codes.

## 4. Email and identity privacy

- With [Proton Mail encryption explained](https://proton.me/support/proton-mail-encryption-explained), ordinary messages sent to an external email provider are not end-to-end encrypted by default. Choose password-protected mail or another appropriate secure channel when needed; agree the password separately.
- Use aliases where supported to reduce disclosure of your primary address, but keep track of which alias belongs to which account.
- For sensitive conversations, [Signal Desktop source](https://github.com/signalapp/Signal-Desktop) offers open-source desktop software that links to a phone. Keep the phone secure and verify a contact when identity matters.

**Verification:** use one dummy vault entry, one independent recovery route and a successful login test. Never publish any account identifiers or actual recovery material.

**Advanced:** storing passwords and one-time codes in the same vault simplifies use but ties more secrets to one account. For critical accounts, prefer independent factors and verified recovery. Only migrate once access is demonstrably recoverable.

[Back to guide](../README.md) · [Sources and attribution](../SOURCES.en.md)
