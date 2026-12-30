# Cuentas, contraseñas y recuperación

[English](02-identity.en.md) · [Inicio](../README.es.md) · [Catálogo de herramientas](../tools.es.md)

**Tiempo orientativo:** 20–40 min · Sin privilegios adicionales en la ruta básica; sin pruebas realizadas en tu equipo.

## 1. Elige un único gestor (5 minutos)

![Flujo de recuperación de cuentas](../assets/identity.es.svg)

**Referencia visual del equipo de KeePassXC** · [Crear una base de datos, figura 12 (inglés)](https://keepassxc.org/docs/KeePassXC_GettingStarted#_creating_your_first_database). Localiza el nombre de la base y el botón para continuar. Puedes seguir la explicación sin crear una base real.

- **Gratuito y local:** [Guía de KeePassXC](https://keepassxc.org/docs/KeePassXC_GettingStarted) (EN). Descárgalo desde la web oficial, crea una base KDBX cifrada con una frase de contraseña robusta y única, guarda una entrada ficticia y vuelve a abrirla. Conserva y prueba una copia cifrada independiente. Evita que el archivo de clave y la base de datos dependan de una única copia.
- **Opción alojada gratuita:** [Planes personales de Bitwarden](https://bitwarden.com/pricing/) (EN). Usa el cliente oficial y una contraseña maestra única; las [licencias del código de cliente](https://github.com/bitwarden/clients/blob/main/LICENSE.txt) son mixtas, por lo que no todas sus funciones son código libre sin restricciones.
- **Opción Proton:** [Configurar Proton Pass](https://proton.me/es-es/support/pass-setup). Hay planes gratuitos y de pago; la página de [Seguridad y código de las aplicaciones Proton Pass](https://proton.me/es-es/pass/security) describe las aplicaciones de código abierto. Pagar es opcional y añade funciones de servicio; no confundas software libre con un servicio alojado gratuito.

Elige un gestor principal. Si migras de otro, prueba el inicio de sesión y la recuperación en un segundo dispositivo fiable. Los formatos de exportación pueden estar en claro: sigue el procedimiento oficial y no los subas a Internet. No elimines el gestor anterior hasta verificar el nuevo y su recuperación.

## 2. Protege primero la cuenta del gestor

1. Accede directamente desde la web oficial. Revisa los ajustes de inicio de sesión y seguridad y crea una contraseña única.
2. Activa un factor adicional disponible. Prioriza las llaves de acceso o llaves físicas de seguridad cuando sean compatibles y tengas una vía de recuperación; los códigos del autenticador también pueden ser objeto de suplantación.
3. Conserva los códigos de recuperación por separado y fuera de línea. Prueba el acceso desde otro dispositivo fiable, manteniendo abierta la sesión actual.
4. Revisa sesiones activas y métodos de recuperación. Revoca únicamente sesiones que comprendas; si ves una sospechosa, utiliza un dispositivo conocido y limpio y sigue la recuperación de la cuenta.

En Proton: [MFA de Proton](https://proton.me/es-es/support/two-factor-authentication-2fa) · [Recuperación de Proton](https://proton.me/es-es/support/set-account-recovery-methods) · [Llaves de acceso en Proton Pass](https://proton.me/es-es/support/pass-use-passkeys).

## 3. Alternativas de autenticador móvil de código abierto

| Opción | Para qué sirve | Límite importante |
| --- | --- | --- |
| [Aegis (Android)](https://github.com/beemdevelopment/Aegis) | Android, gratuito/abierto, almacén cifrado | Comprueba primero las copias y la recuperación. |
| [2FAS iOS](https://github.com/twofas/2fas-ios) / [2FAS Android](https://github.com/twofas/2fas-android) | iOS o Android, código disponible | Verifica el procedimiento de copia y migración para la plataforma. |
| [Proton Authenticator](https://proton.me/es-es/authenticator) | Windows, Linux, iOS y Android; gratuito y abierto | Permite uso local sin cuenta; conserva una recuperación independiente si lo sincronizas con Proton. |

Si ya usas Authy o Google Authenticator no tienes por qué migrar de inmediato. Añade el factor nuevo o vuelve a registrarlo siguiendo las instrucciones oficiales de cada servicio; confirma el inicio de sesión y la recuperación antes de retirar el anterior. Nunca compartas QR, semillas secretas ni códigos de un solo uso.

## 4. Correo y privacidad de la identidad

- Con [Cifrado en Proton Mail](https://proton.me/es-es/support/proton-mail-encryption-explained), los correos normales hacia un proveedor externo no tienen cifrado de extremo a extremo por defecto. Elige correo protegido con contraseña u otro canal adecuado cuando proceda; acuerda la contraseña por separado.
- Utiliza alias cuando sea posible para reducir la exposición del correo principal, pero registra qué alias corresponde a cada cuenta.
- Para conversaciones sensibles, [Código de Signal Desktop](https://github.com/signalapp/Signal-Desktop) ofrece software de escritorio de código abierto vinculado al teléfono. Protege el móvil y verifica la identidad del contacto cuando importe.

**Verificación:** una entrada ficticia, una vía independiente de recuperación y un inicio de sesión correcto. Nunca publiques identificadores de cuentas ni material de recuperación real.

**Avanzado:** guardar contraseñas y códigos de un solo uso en el mismo gestor simplifica el uso, pero concentra más secretos en una cuenta. En cuentas críticas, prioriza factores independientes y recuperación comprobada. Migra solo cuando hayas comprobado que conservas el acceso.

[Volver a la guía](../README.es.md) · [Fuentes y atribuciones](../SOURCES.es.md)
