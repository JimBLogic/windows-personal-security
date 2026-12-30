# Privacidad de Windows y navegación más segura

[English](06-privacy-browser.en.md) · [Inicio](../README.es.md) · [Catálogo de herramientas](../tools.es.md)

**Tiempo orientativo:** 20–30 min · Sin privilegios adicionales en la ruta básica; sin pruebas realizadas en tu equipo.

## 1. Revisa los permisos de aplicaciones de Windows

![Guía visual de Privacidad y seguridad](../assets/privacy.es.svg)

Abre Configuración → Privacidad y seguridad. Revisa Cámara, Micrófono y Ubicación en los permisos de aplicaciones. Decide por aplicación antes que denegar todo; un chat de voz, reunión o videojuego puede necesitar el micrófono. Las aplicaciones de escritorio de Windows no siempre se controlan individualmente mediante estos ajustes. [Guía oficial](https://support.microsoft.com/es-es/windows/privacy/windows-privacy-settings-that-apps-use).

Revisa Diagnóstico y comentarios. Los datos de diagnóstico opcionales y la telemetría requerida son distintos; desactiva el envío opcional si encaja con tus preferencias y el control está disponible, sin bloquear actualizaciones ni deshabilitar servicios de seguridad. [Explicación de Microsoft](https://support.microsoft.com/es-es/windows/privacy/diagnostics-feedback-and-privacy-in-windows).

## 2. Firefox + uBlock Origin (ruta gratuita)

![Guía visual del panel de privacidad de Firefox](../assets/browser.es.svg)

**Referencia visual de Mozilla Support** · [Ajustes globales de protección contra el rastreo](https://support.mozilla.org/es/kb/Protecci%C3%B3n-contra-el-rastreo-mejorada-en-Firefox-para-escritorio#w_ajustar-tu-configuracion-global-de-la-proteccion-contra-el-rastreo-mejorada). Identifica el escudo y el modo activo. Compara los modos Estándar y Estricto antes de cambiar nada.

1. Instala Firefox desde la [página oficial de Firefox](https://www.mozilla.org/es-ES/firefox/new/) o actualiza tu copia desde Ayuda → Acerca de Firefox. No importes indiscriminadamente todos los complementos antiguos.
2. Abre Ajustes → Privacidad y seguridad. Empieza con la protección contra rastreo mejorada Estándar; prueba Estricta solo si encaja con tus necesidades y comprueba después los accesos y vídeos.
3. Instala [uBlock Origin](https://github.com/gorhill/uBlock) desde el enlace oficial a Mozilla Add-ons del README del proyecto, comprueba el editor y los permisos y conserva inicialmente las listas habituales. Evita bloqueadores superpuestos. Cada navegador tiene su propio soporte; no des por sentado que uBlock Origin completo está disponible en todos los navegadores Chromium.
4. Abre una web conocida y consulta el escudo de Firefox y el resumen local de la extensión. El número de rastreadores no es una puntuación universal de privacidad. Si una web falla, investiga ese sitio y revierte el cambio concreto en lugar de rebajar todas las protecciones.

[Guía oficial de protección contra rastreo de Firefox](https://support.mozilla.org/es/kb/Protecci%C3%B3n-contra-el-rastreo-mejorada-en-Firefox-para-escritorio).

## 3. Elige menos herramientas, pero bien

Usa marcadores a páginas oficiales de acceso, un gestor de contraseñas y MFA (capítulo 02). Para comunicaciones sensibles, emplea un canal cifrado apropiado (Signal o correo Proton Mail cifrado de forma adecuada). Los servicios opcionales no sustituyen las actualizaciones, copias ni protección de cuentas.

**Verificación:** prueba el acceso habitual a una web, reproducción de vídeo y llamada de voz tras los cambios; conserva los ajustes y resultados en privado. No publiques cookies, historial de navegación ni identificadores de cuentas.

**Avanzado:** un perfil separado del navegador para banca u otras tareas importantes puede reducir la exposición a extensiones. Un perfil no es un aislamiento de seguridad ni garantiza anonimato; no instales extensiones cuya necesidad no puedas justificar.

[Volver a la guía](../README.es.md) · [Fuentes y atribuciones](../SOURCES.es.md)
