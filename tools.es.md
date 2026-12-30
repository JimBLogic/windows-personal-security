# Catálogo de herramientas y criterios de selección

[English](tools.en.md) · [Inicio](README.es.md)

No se recomienda instalar todo. Las herramientas incluidas, el software libre, los programas gratuitos propietarios y los servicios con suscripción son categorías diferentes. Los planes cambian: comprueba las condiciones en la página oficial antes de pagar. No se incluyen afiliados ni pruebas independientes de auditoría de todos los proveedores.

Inspiración de descubrimiento: [PrivacyTools (inspiración para descubrir herramientas)](https://privacytools.io/es). La web incluye anuncios; hemos usado sus categorías para orientar la selección, no sus rankings como prueba. Cada recomendación enlaza con la documentación o repositorio de su autor.

| Necesidad | Herramienta / fuente | Modelo | Cuándo elegirla y límites |
| --- | --- | --- | --- |
| ![](assets/icons/shield.svg) Protección del sistema | [Seguridad de Windows](https://support.microsoft.com/es-es/windows/security/windows-security/windows-security-app-overview) | Incluido en Windows, propietario | Punto de partida, sin antivirus extra si procede. |
| ![](assets/icons/browser.svg) Navegador | [Protección contra rastreo de Firefox](https://support.mozilla.org/es/kb/Protecci%C3%B3n-contra-el-rastreo-mejorada-en-Firefox-para-escritorio) | Gratuito, navegador de código abierto | Empieza con protección Estándar; prueba Estricta tras los cambios. |
| ![](assets/icons/browser.svg) Bloqueo de rastreo | [uBlock Origin](https://github.com/gorhill/uBlock) | Gratuito · GPLv3 | Usa Firefox y el complemento oficial; no superpongas bloqueadores. |
| ![](assets/icons/key.svg) Contraseñas, local | [Código de KeePassXC y GPL-3.0](https://github.com/keepassxreboot/keepassxc) | Gratuito · GPLv3 | Base local cifrada; recuperación y copia independientes. |
| ![](assets/icons/key.svg) Contraseñas, alojado | [Licencias de Bitwarden](https://github.com/bitwarden/clients/blob/main/LICENSE.txt) | Gratuito + pago · licencias mixtas | Plan personal gratuito; parte del código usa licencia comercial. |
| ![](assets/icons/key.svg) Contraseñas y alias | [Seguridad y código de las aplicaciones Proton Pass](https://proton.me/es-es/pass/security) | Gratuito + pago · apps de código abierto | Gestor alojado opcional; revisar recuperación y límites. |
| ![](assets/icons/key.svg) Autenticador | [Aegis (Android)](https://github.com/beemdevelopment/Aegis) | Gratuito · código abierto, Android | Úsalo de forma independiente al gestor si procede. |
| ![](assets/icons/key.svg) Autenticador | [2FAS iOS](https://github.com/twofas/2fas-ios) | App gratuita / código del proyecto, iOS | Comprueba la recuperación antes de sustituir un factor. |
| ![](assets/icons/key.svg) Autenticador | [Proton Authenticator](https://proton.me/es-es/authenticator) | Gratuito · código abierto | Uso local sin cuenta o sincronización opcional; conserva recuperación independiente. |
| ![](assets/icons/storage.svg) Cifrado de archivos | [Código de Cryptomator](https://github.com/cryptomator/cryptomator) | Escritorio libre GPLv3; otras ofertas varían | Cifra antes de subir; no es una copia. |
| ![](assets/icons/storage.svg) Copia local | [Código y documentación de restic](https://github.com/restic/restic) | Gratuito · BSD-2-Clause | Copia versionada y cifrada; prueba la restauración antes. |
| ![](assets/icons/storage.svg) Sincronización | [Preguntas frecuentes de Syncthing](https://docs.syncthing.net/users/faq.html) | Gratuito · código disponible MPL-2.0 | Sincronizar no es copiar; requiere una copia independiente. |
| ![](assets/icons/mail.svg) Correo | [Cifrado en Proton Mail](https://proton.me/es-es/support/proton-mail-encryption-explained) | Servicio alojado gratuito + pago | El correo externo normal no lleva automáticamente E2EE. |
| ![](assets/icons/storage.svg) Almacenamiento en nube | [Historial de versiones de Proton Drive](https://proton.me/es-es/support/version-history) | Servicio alojado gratuito + pago | Historial sujeto al plan; conserva copia desconectada. |
| ![](assets/icons/network.svg) VPN | [Proton VPN para Windows](https://protonvpn.com/es-es/support/protonvpn-windows-vpn-application) | Servicio gratuito + pago | Túnel opcional; no sustituye protección del equipo. |
| ![](assets/icons/message.svg) Mensajería | [Código de Signal Desktop](https://github.com/signalapp/Signal-Desktop) | Gratuito · código de escritorio AGPLv3 | Teléfono vinculado; no protege un dispositivo comprometido. |
| ![](assets/icons/monitor.svg) Monitorización | [Microsoft Sysinternals Autoruns](https://learn.microsoft.com/es-es/sysinternals/downloads/autoruns) | Utilidad gratuita de Microsoft, propietaria | Observación opcional; no elimines entradas desconocidas. |
| ![](assets/icons/monitor.svg) Laboratorio de monitorización | [Defensive Homelab](https://github.com/JimBLogic/defensive-homelab-blue-team) | Laboratorio del proyecto · consulta repo | Separa la práctica aislada del PC diario. |

## Cómo decidir antes de instalar

1. Identifica la amenaza concreta y comprueba si ya la cubre una herramienta que tienes.
2. Verifica la web oficial, los requisitos, el editor/firma y la licencia del componente concreto. Código disponible no equivale automáticamente a licencia libre ni a seguridad garantizada.
3. Elige el mínimo de permisos, revisa dependencia del proveedor, copias, exportación y posibilidad de abandonar el servicio.
4. Instala una herramienta cada vez y prueba una tarea no sensible, la recuperación y el funcionamiento habitual. Reviértela si falla.

**Proton como opción y no requisito:** [Planes Proton](https://proton.me/es-es/support/proton-plans). Si ya utilizas su paquete de pago, puede tener sentido mantenerlo en vez de añadir servicios duplicados. Protege la cuenta principal y guarda recuperación fuera de ella. La concentración de servicios aporta comodidad, pero crea una dependencia común.

Ver también: [Cuentas e identidad](guides/02-identity.es.md), [Copias](guides/03-backup-recovery.es.md), [VPN y juegos](guides/04-network-gaming.es.md), [Navegación y privacidad](guides/06-privacy-browser.es.md).
