# Lightweight monitoring and incident response

[Español](05-monitoring.es.md) · [Home](../README.md) · [Tool catalog](../tools.en.md)

**Estimated time:** 10–20 min weekly · No additional privileges for the basic path; no tests performed on your device.

## 1. Establish a routine with built-in tools

![Protection history reference: complete real screenshot with external callouts](../assets/official/protection-history.en.svg)

*Official Microsoft image, complete and unaltered; arrows outside the screenshot. Values are reference examples, not your device. Used with permission from Microsoft. [Official article](https://support.microsoft.com/en-us/windows/security/windows-security/protection-history-in-the-windows-security-app) · [Full-size original](https://support.microsoft.com/en-us/windows/media/protection-history.png).*

- Weekly: open Windows Security → **Protection history**; note any new detection and its action. An empty view is not proof of safety.
- Settings → Windows Update → Update history: record whether security updates are current and if a restart is pending; schedule it outside gaming hours.
- Task Manager → Startup apps: review unexpected entries without disabling items you don't recognize. Check the publisher and purpose first.
- Event Viewer: search Start for Event Viewer; review recent relevant warnings for your own machine only. A single error may be normal. Record time, source and event ID, not private log contents. Compare with the known application behavior.

## 2. Advanced tools (not needed for the default routine)

| Tool | Model | Practical use |
| --- | --- | --- |
| [Process Explorer](https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer) | Free Microsoft utility, not FOSS | Examine running processes and troubleshoot resource use. |
| [Microsoft Sysinternals Autoruns](https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns) | Free Microsoft utility, not FOSS | Review auto-start entries. Don't disable/delete unknown entries; investigate first. |
| [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) | Free Microsoft Sysinternals utility, installation changes system | Practice benign process/event monitoring in a disposable VM before installing it on a daily PC. |
| [Defensive Homelab](https://github.com/JimBLogic/defensive-homelab-blue-team) | Project lab | Learn monitoring and triage with isolated workloads, not on production equipment. |

Only use the official distributors; verify publisher/signature if applicable. These tools may expose account names, paths and network details. Do not upload logs, process lists or files to third-party analysis services by default. Optional online reputation features may transmit identifiers or files; review them before enabling.

## 3. If a suspicious event occurs

1. Distinguish an observation from a confirmed incident. Record what you saw, time, source and whether an action already occurred.
2. If active compromise is credible, disconnect from the network and avoid using the suspected PC for account recovery. Preserve evidence; if there is serious risk, contact a qualified responder.
3. From an independently trusted device, review high-value account sessions and recovery. Do not follow links in the alert or restore unknown detected files.
4. After an appropriate recovery, repeat checks and verify backed-up files before returning to regular use. Neither a scan nor an empty log proves complete eradication.

**Record privately:** date, source, status, next step and recovery evidence. Use the [worksheet](../checklist.en.md). No malware samples, payloads, exploits, public scans or offensive techniques are required.

For vulnerability context see [CyberDailyLog](https://github.com/JimBLogic/CyberDailyLog); a vulnerability listing does not show whether your device is affected or compromised.

[Back to guide](../README.md) · [Sources and attribution](../SOURCES.en.md)
