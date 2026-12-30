# Ficha local de revisión (no subir resultados)

[English](checklist.en.md) · [Inicio](README.es.md)

## Primera revisión · unos 20 minutos

Solo lectura. No instales nada, no cambies reglas y no copies claves. Si el equipo está gestionado por una organización, consulta a su equipo de TI.

1. **5 min · [Firewall](guides/01-windows-protection.es.md).** En Seguridad de Windows abre *Firewall y protección de red*. Anota el tipo de perfil activo y si la protección aparece activada. Omite el nombre de la red.
2. **5 min · [Antivirus](guides/01-windows-protection.es.md).** En *Protección contra virus y amenazas* identifica el proveedor y la fecha de la última actualización visible. Si otra herramienta gestiona la protección, consulta su panel.
3. **5 min · [Recuperación](guides/02-identity.es.md).** Identifica un método que seguiría disponible si perdieras el teléfono. No lo actives ni anotes su contenido. Marca la prueba de recuperación como pendiente.
4. **5 min · Decide.** Si aparece una alerta, revisa el [historial de protección](guides/05-monitoring.es.md). Si falta acceso, anota «desconocido» y detente. Si no quedan avisos, planifica una [restauración de prueba](guides/03-backup-recovery.es.md) con un archivo ficticio.

**Ejemplo ficticio** · Perfil público, firewall activado, proveedor visible, fecha desconocida. Confirma la fecha con el proveedor. La recuperación sigue sin probar.

## Registro privado

Copia la plantilla en un archivo local fuera del repositorio. Fecha, versión de Windows (sin identificadores) y duración orientativa. Marca el resultado observado como esperado, requiere revisión, desconocido o no aplicable. La ausencia de avisos no prueba ausencia de amenazas.

| Comprobación | Estado | Siguiente acción / evidencia local |
| --- | --- | --- |
| Firewall: perfiles y activo | Sin revisar | |
| Defender: proveedor, actualizaciones, historial | Sin revisar | |
| SmartScreen y horas activas | Sin revisar | |
| Gestor único y MFA; recuperación probada | Sin revisar | |
| Copia independiente y restauración | Sin revisar | |
| Clave de cifrado recuperable | Sin revisar | |
| VPN: conectividad y rendimiento (si se usa) | Sin revisar | |
| Monitorización: observación y acción | Sin revisar | |
| Permisos de Windows y prueba de navegación | Sin revisar | |

Registra el mínimo dato necesario. No guardes en el repositorio códigos, credenciales, capturas, registros originales, nombres de red, direcciones ni archivos de copia.
