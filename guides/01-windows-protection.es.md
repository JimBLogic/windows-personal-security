# Seguridad de Windows: revisión guiada

[English](01-windows-protection.en.md) · [Inicio](../README.es.md) · [Catálogo de herramientas](../tools.es.md)

**Tiempo orientativo:** 25–35 min · Sin privilegios adicionales en la ruta básica; sin pruebas realizadas en tu equipo.

## 1. Localiza los controles reales (2 minutos)

1. Pulsa la tecla Windows, escribe **Seguridad de Windows** y abre la aplicación integrada. Alternativa: Configuración → Privacidad y seguridad → Seguridad de Windows → Abrir Seguridad de Windows.
2. En la vista general, identifica si otro antivirus gestiona la protección. No ejecutes dos motores antivirus en tiempo real simplemente porque parezca mejor.
3. Si el equipo está gestionado por una organización, no eludas las restricciones. Sigue su política informática. Consulta la [vista general oficial](https://support.microsoft.com/es-es/windows/security/windows-security/windows-security-app-overview).

## 2. Firewall y protección de red (8 minutos)

![Referencia del firewall: captura completa real y flechas externas](../assets/official/firewall-and-network-protection.es.svg)

*Captura oficial de Microsoft, íntegra y sin alterar; flechas fuera de la imagen. Los valores son ejemplos oficiales, no los de tu equipo. Used with permission from Microsoft. [Artículo oficial](https://support.microsoft.com/es-es/windows/security/windows-security/firewall-and-network-protection-in-the-windows-security-app) · [Original a tamaño completo](https://support.microsoft.com/es-es/windows/media/firewall-and-network-protection.png).*

1. Abre **Firewall y protección de red**. Identifica el perfil activo; una red doméstica puede ser Privada, una Wi-Fi desconocida debe seguir siendo Pública.
2. Abre cada perfil y comprueba el estado del firewall. Un estado desactivado o inesperado requiere investigación, no un reinicio masivo de reglas.
3. Abre **Permitir una aplicación a través del firewall** solo para revisar las excepciones existentes. Si un juego fiable necesita una regla, verifica el editor y limita la excepción a lo necesario; no habilites todos los perfiles ni abras puertos del router indiscriminadamente.
4. Vuelve a los perfiles y confirma el estado previsto. **Evidencia:** anota el perfil y estado habilitado/desconocido en privado, no el nombre de la red. [Instrucciones y captura oficiales](https://support.microsoft.com/es-es/windows/security/windows-security/firewall-and-network-protection-in-the-windows-security-app).

## 3. Antivirus Microsoft Defender (10 minutos)

![Referencia de Defender: captura completa real y flechas externas](../assets/official/virus-and-threat-protection.es.svg)

*Captura oficial de Microsoft, íntegra y sin alterar; flechas fuera de la imagen. Los valores son ejemplos oficiales, no los de tu equipo. Used with permission from Microsoft. [Artículo oficial](https://support.microsoft.com/es-es/windows/security/threat-malware-protection/virus-and-threat-protection-in-the-windows-security-app) · [Original a tamaño completo](https://support.microsoft.com/es-es/windows/media/virus-and-threat-protection.png).*

1. Abre **Protección contra virus y amenazas** → Administrar la configuración (si Defender es el proveedor). Revisa la protección en tiempo real, basada en la nube y contra alteraciones, si aparecen. No las desactives para jugar. Los servicios en la nube implican tratamiento de datos por parte del proveedor: lee la descripción de las opciones y decide conscientemente.
2. Vuelve a Actualizaciones de protección; comprueba la última actualización de firmas. Ejecuta un examen rápido si quieres revisar el sistema, preferiblemente mientras no juegas.
3. Abre **Historial de protección**; revisa acciones pendientes, fechas y elementos afectados en privado. No restaures ni permitas una detección solo porque lo diga un juego o un foro.
4. Revisa las exclusiones sin añadir ninguna. Las exclusiones amplias reducen la visibilidad. Que un juego vaya lento no basta para justificarlas. **Evidencia:** proveedor, estado de protección y última actualización; el historial permanece privado. [Guía de Defender](https://support.microsoft.com/es-es/windows/security/threat-malware-protection/virus-and-threat-protection-in-the-windows-security-app) · [Historial de protección (EN)](https://support.microsoft.com/en-us/windows/security/windows-security/protection-history-in-the-windows-security-app).

## 4. Reputación y actualizaciones (5–10 minutos)

![Referencia de aplicaciones y explorador: captura completa real y flechas externas](../assets/official/app-and-browser-control-1.es.svg)

*Captura oficial de Microsoft, íntegra y sin alterar; flechas fuera de la imagen. Los valores son ejemplos oficiales, no los de tu equipo. Used with permission from Microsoft. [Artículo oficial](https://support.microsoft.com/es-es/windows/security/windows-security/app-browser-control-in-the-windows-security-app) · [Original a tamaño completo](https://support.microsoft.com/es-es/windows/media/app-and-browser-control-1.png).*

- Abre **Control de aplicaciones y explorador** → Configuración de protección basada en reputación; revisa SmartScreen y la protección frente a aplicaciones potencialmente no deseadas. El Control inteligente de aplicaciones puede no estar disponible en todas las instalaciones. No restablezcas Windows solo para cambiarlo.
- Configuración → Windows Update → Opciones avanzadas → Horas activas. Define un horario razonable para evitar reinicios inoportunos; mantén las actualizaciones habilitadas.
- Consulta **Seguridad del dispositivo** para conocer las protecciones declaradas y usa [Firmware Integrity Baseline](https://github.com/JimBLogic/firmware-integrity-baseline) para estudiar firmware/TPM/Arranque seguro con más profundidad. No alteres el firmware solo para conseguir un icono verde.
- [Guía oficial de aplicaciones](https://support.microsoft.com/es-es/windows/security/windows-security/app-browser-control-in-the-windows-security-app) · [Horas activas](https://support.microsoft.com/es-es/windows/deployment/updates-lifecycle/keep-your-pc-up-to-date-with-active-hours).

## 5. Comprobaciones técnicas opcionales (solo lectura)

Abre **Windows PowerShell** desde Inicio, no el Símbolo del sistema. No hace falta Python ni Docker. Comprueba primero que los comandos existen:

```powershell
Get-Command Get-MpComputerStatus,Get-NetFirewallProfile -ErrorAction SilentlyContinue
```

Si existen ambos, ejecuta las dos consultas por separado. Si un cmdlet no está disponible o se deniega el acceso, registra **desconocido**. No eleves privilegios solo para eliminar un resultado desconocido.

```powershell
Get-MpComputerStatus | Select-Object AntivirusEnabled,RealTimeProtectionEnabled,AntivirusSignatureLastUpdated
Get-NetFirewallProfile | Select-Object Name,Enabled
```

Muestran el estado declarado por el sistema, no prueban la ausencia de malware. [Get-MpComputerStatus](https://learn.microsoft.com/en-us/powershell/module/defender/get-mpcomputerstatus) · [Get-NetFirewallProfile](https://learn.microsoft.com/en-us/powershell/module/netsecurity/get-netfirewallprofile) (EN).

**Avanzado (opcional):** usa el [Analizador de rendimiento de Defender](https://learn.microsoft.com/en-us/defender-endpoint/tune-performance-defender-antivirus) (EN) cuando exista una pérdida de rendimiento medible. Algunas operaciones requieren privilegios elevados; las trazas pueden incluir procesos y rutas. Guárdalas en privado y revisa la documentación y el consumo de recursos antes de grabar. Nunca desactives la protección solo para comparar.

**Detente y busca ayuda:** protección desactivada sin explicación, detecciones repetidas o indicios de compromiso activo. Continúa por [monitorización y respuesta](05-monitoring.es.md), no por una exclusión nueva.

[Volver a la guía](../README.es.md) · [Fuentes y atribuciones](../SOURCES.es.md)
