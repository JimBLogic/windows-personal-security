# Seguridad personal en Windows 11

![Windows Personal Security — portada del proyecto](assets/banner.es.svg)

[English](README.md) · Guía educativa independiente · Versión 0.3 · No requiere instalación para empezar

Guía práctica e independiente para proteger un PC personal sin renunciar al uso cotidiano y a los videojuegos. De principiante a avanzado, con rutas de Windows, alternativas gratuitas y de código abierto y un itinerario opcional con Proton. Observa primero, comprueba los resultados y conserva las evidencias en privado.

![Itinerario de seis módulos de protección personal](assets/overview.es.svg)

## Elige tu ruta

| Ruta | Qué hacer |
| --- | --- |
| **20 min · Inicio seguro** | Revisa firewall, antivirus y recuperación del gestor sin cambiar nada. |
| **Gratuita con herramientas abiertas** | Windows integrado + Firefox/uBlock Origin, un gestor de contraseñas y MFA, copia independiente. |
| **Proton gratuito o de pago** | Mantén las protecciones de Windows; integra Pass, Mail, Drive y VPN según tus necesidades, sin duplicar gestores. |
| **Avanzada** | PowerShell de solo lectura y prácticas de restauración y monitorización separadas del equipo habitual. |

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

## Antes de empezar

- Windows 11 en un equipo propio o autorizado. Ruta básica: sin Python, Docker ni privilegios añadidos. Los pasos pueden variar según edición, idioma y versión; consulta la documentación oficial.
- No instales todas las herramientas: elige una por función, comprueba fuentes, permisos y recuperación, y haz un cambio reversible cada vez.
- No subas registros, identificadores, rutas, claves ni capturas personales. Las capturas oficiales de referencia se muestran completas, con indicaciones fuera de la imagen; no representan los resultados de tu PC. Los demás esquemas son originales.
- Documentación revisada con fuentes primarias; no se ha ejecutado una auditoría física ni medido el rendimiento en juegos. Un estado correcto no demuestra ausencia de compromiso.

## Proyectos relacionados, alcances diferentes

- [Firmware Integrity Baseline](https://github.com/JimBLogic/firmware-integrity-baseline) — inventario e integridad de firmware, no certificación.
- [Defensive Homelab](https://github.com/JimBLogic/defensive-homelab-blue-team) — monitorización y respuesta en laboratorio.
- [CyberDailyLog](https://github.com/JimBLogic/CyberDailyLog) — contexto de vulnerabilidades publicadas, no SIEM.
