# Monitoring and response

[Español](05-monitoring.es.md) · [Home](../README.md)

![Monitoring and response — original educational diagram](../assets/05-monitoring.en.svg)

## 1. Check

Once a week, look at Windows Security protection history and Windows Update status. Record timestamps and what you observed rather than claiming that an empty history means a clean device.

## 2. Review

For an unexpected warning, record the source and time, isolate if there is credible active compromise, and contact a qualified responder when needed. Do not delete evidence or follow a pop-up's instructions blindly.

## 3. Verify

Keep a local worksheet: date, control, result (observed / needs review / unknown / not applicable), evidence stored locally, next action. Do not publish raw logs or identifiers.

## 4. Advanced / optional

Advanced: learn event monitoring with Sysmon in an isolated VM and documented benign events; installation requires privileges and changes the system, so it is outside this guide's default path. Use the separate Defensive Homelab for hands-on monitoring.

## Official sources and further reading

- [Windows Security protection history](https://support.microsoft.com/en-us/windows/security/windows-security/windows-security-app-overview)
- [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [Defensive Homelab](https://github.com/JimBLogic/defensive-homelab-blue-team)
- [CyberDailyLog](https://github.com/JimBLogic/CyberDailyLog)

[Record results privately](../checklist.en.md)
