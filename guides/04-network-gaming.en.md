# Network privacy without disrupting gaming

[Español](04-network-gaming.es.md) · [Home](../README.md) · [Tool catalog](../tools.en.md)

**Estimated time:** 15–30 min · No additional privileges for the basic path; no tests performed on your device.

## 1. Home and public networks

Settings → Network & internet → Wi-Fi or Ethernet → properties of the current connection. Keep an untrusted connection Public; a Private profile permits a more discoverable trusted local network. Check the firewall is enabled independently. Don't change a work network or run scans against others.

On your own router: use the official manufacturer support page, ensure firmware updates are available, use a unique administrator password and inspect whether remote administration is necessary. A router change affects other users; plan a rollback and do not open ports for this guide.

## 2. Decide whether you need a VPN

![VPN configuration and performance guide](../assets/vpn.en.svg)

**Visual reference from Proton** · [Proton VPN settings for Windows](https://protonvpn.com/support/protonvpn-windows-vpn-application#settings). Locate the settings menu and connection status. Compare the controls with the illustration without changing any switches.

A VPN creates a tunnel to a provider. The provider becomes a point of trust; trackers, cookies, logins and malware are separate problems. Choose based on your needs, not a claim of invisibility.

- [Proton VPN for Windows](https://protonvpn.com/support/protonvpn-windows-vpn-application): Windows client, free and paid plans. Install only from the official provider and choose the correct architecture.
- Open the app, connect using a nearby server if appropriate, then review the [VPN kill switch](https://protonvpn.com/support/what-is-kill-switch) and [VPN split tunneling](https://protonvpn.com/support/protonvpn-split-tunneling) settings. The advanced kill switch can prevent ordinary Internet access while disconnected; split tunneling exclusions are outside the tunnel.
- Before changing anything, identify whether your threat model requires fail-closed behavior or convenient local connectivity. Use one setting at a time; don't turn off Windows Firewall or antivirus.

## 3. Reproducible gaming comparison (optional)

**Blank worksheet.** Record latency in milliseconds. To find the median, sort the three measurements in each column and use the middle value.

| Record | A: existing setup | B: one justified change |
| --- | --- | --- |
| Game, region, duration | same | same |
| Median latency across 3 runs | — | — |
| FPS/frame time, disconnections | — | — |
| Protection settings | documented | unchanged unless this is the option under test |

Use the same game, settings, server region, duration and similar network conditions. Don't claim a single FPS measurement generalizes. If latency or connectivity becomes unacceptable, undo the one VPN adjustment. Some games restrict VPN use; follow their terms.

**Alternative:** if VPN is not necessary for your threat model, keep system firewall and HTTPS, use a trusted network and protect browser/account privacy separately. No purchase is required.

**Advanced:** DNS filtering or home network changes affect multiple devices and can break content delivery. Evaluate an independently tested configuration on your own devices before applying it across the household. DNS privacy does not make all traffic private.

[Back to guide](../README.md) · [Sources and attribution](../SOURCES.en.md)
