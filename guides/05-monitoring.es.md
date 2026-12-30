# Monitorización ligera y respuesta ante incidentes

[English](05-monitoring.en.md) · [Inicio](../README.es.md) · [Catálogo de herramientas](../tools.es.md)

**Tiempo orientativo:** 10–20 min semanales · Sin privilegios adicionales en la ruta básica; sin pruebas realizadas en tu equipo.

## 1. Establece una rutina con herramientas integradas

![Referencia del historial de protección: captura completa real y flechas externas](../assets/official/protection-history.es.svg)

*Captura oficial de Microsoft, íntegra y sin alterar; flechas fuera de la imagen. Los valores son ejemplos oficiales, no los de tu equipo. Used with permission from Microsoft. [Artículo oficial](https://support.microsoft.com/en-us/windows/security/windows-security/protection-history-in-the-windows-security-app) · [Original a tamaño completo](https://support.microsoft.com/es-es/windows/media/protection-history.png).*

- Semanalmente: abre Seguridad de Windows → **Historial de protección**; anota toda detección nueva y su acción. Una vista vacía no demuestra seguridad.
- Configuración → Windows Update → Historial de actualizaciones: anota si las actualizaciones de seguridad están al día y si queda un reinicio pendiente; prográmalo fuera del horario de juegos.
- Administrador de tareas → Aplicaciones de inicio: revisa entradas inesperadas sin desactivar elementos que no reconozcas. Comprueba antes el editor y su finalidad.
- Visor de eventos: búscalo en Inicio y revisa avisos recientes pertinentes solo de tu equipo. Un error aislado puede ser normal. Anota hora, origen e identificador de evento, no el contenido privado del registro. Contrasta con el comportamiento conocido de la aplicación.

## 2. Herramientas avanzadas (no necesarias para la rutina habitual)

| Herramienta | Modelo | Uso práctico |
| --- | --- | --- |
| [Process Explorer](https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer) (EN) | Utilidad gratuita de Microsoft, no de código abierto | Examinar procesos y diagnosticar consumo de recursos. |
| [Microsoft Sysinternals Autoruns](https://learn.microsoft.com/es-es/sysinternals/downloads/autoruns) | Utilidad gratuita de Microsoft, no de código abierto | Revisar elementos de inicio automático. No desactives ni borres entradas desconocidas: investiga antes. |
| [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) (EN) | Utilidad gratuita de Microsoft Sysinternals; instalación modifica el sistema | Practicar con eventos y procesos inocuos en una máquina virtual desechable antes de instalarlo en el PC habitual. |
| [Defensive Homelab](https://github.com/JimBLogic/defensive-homelab-blue-team) | Laboratorio del proyecto | Aprender monitorización y clasificación de alertas con cargas aisladas, no en equipos en producción. |

Utiliza solo distribuidores oficiales y verifica el editor o firma cuando proceda. Estas herramientas pueden revelar nombres de cuenta, rutas y detalles de red. No subas registros, listas de procesos ni archivos a servicios externos de análisis por defecto. Las funciones de reputación en línea pueden transmitir identificadores o archivos; revísalas antes de activarlas.

## 3. Si se produce una alerta sospechosa

1. Distingue una observación de un incidente confirmado. Registra qué viste, la hora, su fuente y si ya se ejecutó alguna acción.
2. Si hay indicios fiables de compromiso activo, desconecta el equipo de la red y evita usarlo para recuperar cuentas. Conserva evidencias; si existe riesgo serio, consulta a un profesional.
3. Desde un equipo fiable e independiente, revisa sesiones y recuperación de cuentas importantes. No sigas enlaces de la alerta ni restaures archivos desconocidos detectados.
4. Tras una recuperación adecuada, repite comprobaciones y verifica las copias antes de volver al uso habitual. Ni un examen ni un registro vacío prueban una eliminación completa.

**Registro privado:** fecha, origen, estado, siguiente paso y evidencia de recuperación. Utiliza la [ficha](../checklist.es.md). No necesitas muestras de malware, cargas dañinas, exploits, exploraciones públicas ni técnicas ofensivas.

Para contexto de vulnerabilidades, consulta [CyberDailyLog](https://github.com/JimBLogic/CyberDailyLog); un listado de vulnerabilidades no demuestra que tu equipo esté afectado o comprometido.

[Volver a la guía](../README.es.md) · [Fuentes y atribuciones](../SOURCES.es.md)
