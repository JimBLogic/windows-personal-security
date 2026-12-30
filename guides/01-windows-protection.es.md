# Protección de Windows

[English](01-windows-protection.en.md) · [Inicio](../README.es.md)

![Protección de Windows — esquema didáctico propio](../assets/01-windows-protection.es.svg)

## 1. Comprueba

Abre Inicio → Seguridad de Windows → Firewall y protección de red. Comprueba el perfil activo y que el firewall esté habilitado. Prefiere una excepción específica y justificada para una aplicación antes que un puerto o directorio amplio. No cambies políticas corporativas.

## 2. Revisa

Abre Protección contra virus y amenazas. Comprueba el proveedor activo, las actualizaciones, la protección en tiempo real y el historial de protección. No desactives Defender ni excluyas carpetas de juegos solo para ganar FPS.

## 3. Verifica

Abre Control de aplicaciones y explorador. Revisa la protección basada en reputación; la disponibilidad del Control inteligente de aplicaciones depende de la instalación. Usa las horas activas de Windows Update en vez de desactivar las actualizaciones.

## 4. Avanzado / opcional

Opcional: abre Windows PowerShell (no CMD). Ejecuta primero `Get-Command Get-MpComputerStatus,Get-NetFirewallProfile -ErrorAction SilentlyContinue`. Si están disponibles, consulta `Get-MpComputerStatus | Select-Object AntivirusEnabled,RealTimeProtectionEnabled,AntivirusSignatureLastUpdated` y `Get-NetFirewallProfile | Select-Object Name,Enabled`. Son consultas de solo lectura; si el comando no existe o se deniega el acceso, el estado es desconocido, no desactivado. Recurre a un administrador solo si procede.

## Fuentes oficiales y ampliación

- [Windows Security / Seguridad de Windows](https://support.microsoft.com/en-us/windows/security/windows-security/windows-security-app-overview)
- [Firewall](https://support.microsoft.com/es-es/windows/security/windows-security/firewall-and-network-protection-in-the-windows-security-app)
- [Antivirus](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/virus-and-threat-protection-in-the-windows-security-app)
- [App & browser control / Control de aplicaciones](https://support.microsoft.com/es-es/windows/security/windows-security/app-browser-control-in-the-windows-security-app)
- [Get-Command](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/get-command)

[Registrar resultados en privado](../checklist.es.md)
