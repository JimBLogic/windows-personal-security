# Privacidad de red sin perjudicar los juegos

[English](04-network-gaming.en.md) · [Inicio](../README.es.md) · [Catálogo de herramientas](../tools.es.md)

**Tiempo orientativo:** 15–30 min · Sin privilegios adicionales en la ruta básica; sin pruebas realizadas en tu equipo.

## 1. Redes domésticas y públicas

Configuración → Red e Internet → Wi-Fi o Ethernet → propiedades de la conexión actual. Mantén una conexión no fiable como Pública; el perfil Privado permite una mayor capacidad de detección de dispositivos en una red local fiable. Comprueba independientemente que el firewall esté habilitado. No cambies redes corporativas ni explores dispositivos ajenos.

En tu propio router: consulta la página oficial del fabricante, comprueba si hay actualizaciones de firmware, utiliza una contraseña de administración única y revisa si es necesaria la administración remota. Un cambio en el router afecta a otros usuarios; prepara una forma de revertirlo y no abras puertos para esta guía.

## 2. Decide si necesitas VPN

![Guía visual de configuración y rendimiento de VPN](../assets/vpn.es.svg)

**Referencia visual de Proton** · [Ajustes de Proton VPN para Windows](https://protonvpn.com/es-es/support/protonvpn-windows-vpn-application#settings). Localiza el menú de ajustes y el estado de conexión. Compara los controles con el esquema sin activar ni desactivar funciones.

Una VPN crea un túnel hasta el proveedor. Este se convierte en un punto de confianza; el rastreo, las cookies, los inicios de sesión y el malware son problemas distintos. Elige según tus necesidades, no una promesa de invisibilidad.

- [Proton VPN para Windows](https://protonvpn.com/es-es/support/protonvpn-windows-vpn-application): cliente Windows, planes gratuitos y de pago. Instálalo solo desde el proveedor oficial y elige la arquitectura correcta.
- Abre la aplicación, conecta a un servidor cercano si procede y revisa el [Interruptor de bloqueo de la VPN](https://protonvpn.com/es-es/support/what-is-kill-switch) y el [Túnel dividido de la VPN](https://protonvpn.com/es-es/support/protonvpn-split-tunneling). El interruptor avanzado puede impedir la conexión a Internet cuando la VPN se desconecta; las aplicaciones excluidas por túnel dividido quedan fuera del túnel.
- Antes de cambiar nada, identifica si tu modelo de riesgos requiere bloqueo al desconectar o una conectividad local más cómoda. Cambia una opción cada vez; no desactives el firewall ni el antivirus de Windows.

## 3. Comparación reproducible en videojuegos (opcional)

**Plantilla sin resultados.** Registra la latencia en milisegundos. Para hallar la mediana, ordena las tres mediciones de cada columna y elige el valor central.

| Registro | A: configuración actual | B: un cambio justificado |
| --- | --- | --- |
| Juego, región y duración | iguales | iguales |
| Mediana de latencia en 3 pruebas | — | — |
| FPS/tiempo por fotograma, desconexiones | — | — |
| Protecciones | documentadas | iguales salvo la opción estudiada |

Utiliza el mismo juego, ajustes, región, duración y unas condiciones de red comparables. No generalices a partir de una sola medición de FPS. Si la latencia o conectividad resulta inaceptable, revierte únicamente ese ajuste de VPN. Algunos juegos restringen las VPN: respeta sus condiciones.

**Alternativa:** si la VPN no es necesaria para tu modelo de riesgos, mantén el firewall y HTTPS, utiliza una red fiable y protege por separado el navegador y las cuentas. No hace falta comprar nada.

**Avanzado:** el filtrado DNS o los cambios de red doméstica afectan a varios equipos y pueden romper la entrega de contenido. Evalúa una configuración comprobada en dispositivos propios antes de aplicarla a toda la casa. La privacidad DNS no hace privado todo el tráfico.

[Volver a la guía](../README.es.md) · [Fuentes y atribuciones](../SOURCES.es.md)
