# Copias recuperables y cifrado

[English](03-backup-recovery.en.md) · [Inicio](../README.es.md) · [Catálogo de herramientas](../tools.es.md)

**Tiempo orientativo:** 30–45 min · Sin privilegios adicionales en la ruta básica; sin pruebas realizadas en tu equipo.

## 1. Elige una copia recuperable, no solo sincronización

![Referencia del Historial de archivos: captura completa real y flechas externas](../assets/official/windows-file-history-backup-screenhot.es.svg)

*Captura oficial de Microsoft, íntegra y sin alterar; flechas fuera de la imagen. Los valores son ejemplos oficiales, no los de tu equipo. El fabricante proporciona esta misma captura en inglés para su artículo en español; las indicaciones sí están traducidas. Used with permission from Microsoft. [Artículo oficial](https://support.microsoft.com/es-es/windows/experience/backup-recovery/backup-and-restore-with-file-history) · [Original a tamaño completo](https://support.microsoft.com/es-es/windows/media/windows-file-history-backup-screenhot.png).*

1. Identifica archivos irreemplazables: documentos, fotos y código de proyectos que todavía no tienen copias comprobadas.
2. Procura tener tres copias, dos tipos de almacenamiento y una fuera del equipo o protegida independientemente; al menos una copia debería estar desconectada o protegida frente a cambios habituales. La sincronización puede replicar borrados.
3. Comprueba que el destino sea el disco previsto, tenga espacio suficiente y no sea tu única copia. No formatees nada para esta práctica.

**Ruta integrada en Windows:** conecta un disco externo propio; Panel de control → Sistema y seguridad → Historial de archivos. Selecciona la unidad correcta y actívalo únicamente tras confirmar el destino. Consulta las [capturas e instrucciones oficiales](https://support.microsoft.com/es-es/windows/experience/backup-recovery/backup-and-restore-with-file-history).

## 2. Restaura un archivo de prueba inocuo (15 minutos)

1. Crea un archivo de texto nuevo llamado `backup-practice.txt` en una carpeta de práctica cubierta por la solución de copias. Escribe una frase inocua.
2. Ejecuta la copia, comprueba que existe una versión guardada, conserva en otra carpeta una copia de referencia con el contenido inicial y crea otra versión con texto diferente.
3. Restaura la primera versión **en una carpeta distinta**, no sobre el original. Con Historial de archivos, usa Versiones anteriores y el destino de restauración disponible; en otras herramientas, sigue su proceso admitido de restauración.
4. Compara ambas copias visualmente o mediante la comparación opcional de SHA-256 indicada abajo. Un hash coincidente de dos copias conocidas demuestra la igualdad de bytes de ese archivo, no la integridad del sistema entero.

Requisitos opcionales de PowerShell: abre Windows PowerShell y comprueba `Get-Command Get-FileHash -ErrorAction SilentlyContinue`. Crea las carpetas de práctica `reference` y `restored` en el mismo directorio y coloca allí, respectivamente, la referencia inicial y la versión restaurada. Desde ese directorio:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\reference\backup-practice.txt'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\restored\backup-practice.txt'
```

Utiliza las rutas que existan realmente, no archivos privados. Compara el hash de la versión original con el de la versión restaurada. Si el contenido difiere, no des por superada la prueba.

## 3. Alternativas para proteger datos

| Herramienta | Para qué sirve | Distinción importante |
| --- | --- | --- |
| [Código y documentación de restic](https://github.com/restic/restic) | Copias cifradas con versiones, Windows/Linux, BSD-2-Clause | Línea de comandos y contraseña del repositorio; prueba con archivos inocuos y consulta la documentación oficial. |
| [Código de Cryptomator](https://github.com/cryptomator/cryptomator) | Cifrado de archivos en el cliente antes de sincronizar con la nube | No es una copia por sí solo; código de escritorio GPLv3 con opciones de licencia comercial. |
| [Preguntas frecuentes de Syncthing](https://docs.syncthing.net/users/faq.html) | Sincronización entre dispositivos | Los cambios y borrados se pueden propagar; requiere copia independiente. |
| [Historial de versiones de Proton Drive](https://proton.me/es-es/support/version-history) | Almacenamiento cifrado alojado e historial de versiones | Los planes gratuitos/de pago tienen límites; conviene conservar una copia recuperable desconectada. |

## 4. Cifrado de disco y sospecha de compromiso

Busca en Inicio **Administrar BitLocker** o revisa Configuración → Privacidad y seguridad → Cifrado del dispositivo (si existe). Las ediciones de Windows y el hardware muestran opciones diferentes. Verifica que puedes recuperar la clave desde otro dispositivo fiable y guárdala separada del disco cifrado. No actives, desactives ni alteres el cifrado sin una vía de recuperación comprobada. [Guía oficial de recuperación de BitLocker](https://support.microsoft.com/es-es/windows/security/encryption/back-up-your-bitlocker-recovery-key).

Si sospechas un compromiso, conserva evidencias y usa un equipo limpio para revisar las cuentas. Una reinstalación debe partir de medios oficiales y archivos personales seleccionados con cuidado; no restaures ejecutables desconocidos, scripts o una imagen completa sin revisar a un PC supuestamente limpio.

**Evidencia:** fecha, tipo de destino (no ruta), muestra restaurada y resultado coincide/no coincide/desconocido. Nunca publiques claves, nombres de archivos ni capturas reales.

**Avanzado:** utiliza restic antes en una carpeta de prueba desechable. Comprueba restauración, verificación del repositorio, permisos y recuperación de contraseña; no ejecutes comandos destructivos de limpieza sobre copias reales.

[Volver a la guía](../README.es.md) · [Fuentes y atribuciones](../SOURCES.es.md)
