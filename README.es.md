# Seguridad personal en Windows 11

[English](README.md) · Guía educativa independiente · Versión 0.3 · No requiere instalación para empezar

<picture>
  <source media="(max-width: 979px)" srcset="assets/banner.compact.es.svg">
  <img src="assets/banner.es.svg" alt="Seguridad personal · Windows 11">
</picture>

Revisa tu PC de uso diario sin interrumpir tus juegos ni tu trabajo. Empieza por el firewall, el antivirus y la recuperación de cuentas. Necesitas Windows 11 y permiso para revisar el equipo.

**[Primera revisión · 20 minutos](checklist.es.md)** · [Seis módulos](#guías-paso-a-paso) · [Herramientas](tools.es.md)

**Qué puedes comprobar.** Las referencias muestran dónde mirar. La prueba en un PC real sigue pendiente. Si falta un dato, anota «desconocido» y conserva la configuración.

## Guías paso a paso

| Módulo | Tiempo estimado |
| --- | --- |
| 1. [Seguridad de Windows: revisión guiada](guides/01-windows-protection.es.md) | 25–35 min |
| 2. [Cuentas, contraseñas y recuperación](guides/02-identity.es.md) | 20–40 min |
| 3. [Copias recuperables y cifrado](guides/03-backup-recovery.es.md) | 30–45 min |
| 4. [Privacidad de red sin perjudicar los juegos](guides/04-network-gaming.es.md) | 15–30 min |
| 5. [Monitorización ligera y respuesta ante incidentes](guides/05-monitoring.es.md) | 10–20 min semanales |
| 6. [Privacidad de Windows y navegación más segura](guides/06-privacy-browser.es.md) | 20–30 min |

[**Catálogo de herramientas gratuitas y de pago**](tools.es.md) · [Ficha local de comprobación](checklist.es.md) · [Fuentes y atribuciones](SOURCES.es.md)

<picture>
  <source media="(max-width: 979px)" srcset="assets/overview.compact.es.svg">
  <img src="assets/overview.es.svg" alt="Seguridad de Windows · Cuentas y recuperación · Copias y restauración · Red y videojuegos · Revisión semanal · Permisos y navegador">
</picture>

## Elige tu ruta

| Ruta | Qué hacer |
| --- | --- |
| **Gratuita con herramientas abiertas** | Windows integrado + Firefox/uBlock Origin, un gestor de contraseñas y MFA, copia independiente. |
| **Proton gratuito o de pago** | Mantén las protecciones de Windows; integra Pass, Mail, Drive y VPN según tus necesidades, sin duplicar gestores. |
| **Avanzada** | PowerShell de solo lectura y prácticas de restauración y monitorización separadas del equipo habitual. |

## Antes de empezar

- Windows 11 en un equipo propio o autorizado. Ruta básica: sin Python, Docker ni privilegios añadidos. Los pasos pueden variar según edición, idioma y versión; consulta la documentación oficial.
- No instales todas las herramientas: elige una por función, comprueba fuentes, permisos y recuperación, y haz un cambio reversible cada vez.
- No subas registros, identificadores, rutas, claves ni capturas personales. Las capturas oficiales de referencia se muestran completas, con indicaciones fuera de la imagen; no representan los resultados de tu PC. Los demás esquemas son originales.
- Documentación revisada con fuentes primarias; no se ha ejecutado una auditoría física ni medido el rendimiento en juegos. Un estado correcto no demuestra ausencia de compromiso.

## Proyectos relacionados, alcances diferentes

- [Firmware Integrity Baseline](https://github.com/JimBLogic/firmware-integrity-baseline) — compara observaciones ficticias en una demo sin conexión. Las pruebas físicas siguen pendientes.
- [Defensive Homelab](https://github.com/JimBLogic/defensive-homelab-blue-team) — monitorización y respuesta en laboratorio.
- [CyberDailyLog](https://github.com/JimBLogic/CyberDailyLog) — contexto de vulnerabilidades publicadas, no SIEM.
