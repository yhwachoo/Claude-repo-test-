# Modelo OSI

> Arquitectura de referencia para la comunicación en redes de computadores.

## ¿Qué es el Modelo OSI?

El **Modelo de Interconexión de Sistemas Abiertos (OSI)** es un marco conceptual desarrollado por la **Organización Internacional de Normalización (ISO)** para estandarizar las comunicaciones de red. Divide el proceso en **7 capas especializadas**, facilitando la interoperabilidad entre fabricantes y tecnologías distintas.

> **Idea clave:** OSI no es "un protocolo", sino un **modelo de referencia** para ordenar cómo viajan los datos.

| Aspecto | Descripción |
|---------|-------------|
| **Objetivo principal** | Establecer un estándar de referencia para comprender la comunicación entre sistemas heterogéneos, independiente del fabricante o tecnología. |
| **Función técnica** | Separar la comunicación en capas independientes para facilitar diseño, desarrollo, diagnóstico de fallas y auditoría de redes. |
| **Aplicación práctica** | Base conceptual para analizar protocolos, dispositivos de red y controles de seguridad en entornos corporativos y académicos. |

## Arquitectura general

Cada capa cumple una función específica y se comunica con las capas adyacentes:
- En el **emisor** se **encapsula** de capa 7 a 1.
- En el **receptor** se **desencapsula** de capa 1 a 7.

**PDU (Protocol Data Unit) por nivel:** Datos → Segmentos → Paquetes → Tramas → Bits.

## Las 7 capas en detalle

| # | Capa | PDU | Función | Protocolos | Dispositivos |
|---|------|-----|---------|------------|--------------|
| 7 | **Aplicación** | Datos | Servicios de red a las aplicaciones | HTTP, HTTPS, FTP, DNS, SMTP, SSH | Servidores, navegadores, clientes |
| 6 | **Presentación** | Datos | Formato, cifrado y compresión | TLS, JPEG, MPEG, ASCII, Unicode | Proxies, firewalls de aplicación |
| 5 | **Sesión** | Datos | Inicio, mantenimiento y cierre de sesiones | RPC, NetBIOS, SOCKS | Gateways de aplicación |
| 4 | **Transporte** | Segmentos | Entrega extremo a extremo, puertos, flujo y errores | TCP, UDP, SCTP | Firewalls stateful, gateways |
| 3 | **Red** | Paquetes | Direccionamiento y enrutamiento entre redes | IPv4, IPv6, ICMP, OSPF, BGP | Routers, switches L3 |
| 2 | **Enlace de datos** | Tramas | Agrupa bits en tramas, control de acceso al medio (MAC) | Ethernet, PPP, HDLC, 802.11 | Switches, bridges, NIC |
| 1 | **Física** | Bits | Transmisión de bits por el medio físico | IEEE 802.3, RS-232, USB, Bluetooth | Hubs, repetidores, cables |

> **Matiz importante:** la capa 7 **no** es "la aplicación completa", sino los servicios/protocolos de red que usa la aplicación.

### Agrupación
- **Capas superiores (aplicación):** 7, 6, 5 — se ocupan de los datos del usuario.
- **Capas inferiores (transporte de datos):** 4, 3, 2, 1 — mueven los datos por la red.

## Caso práctico: acceder a `www.google.com`

1. **Capa 7 — DNS:** resuelve el nombre de dominio a una dirección IP.
2. **Capa 6 — HTTPS/TLS:** cifra y autentica la comunicación con el servidor.
3. **Capa 4 — TCP:** establece una conexión fiable mediante el *handshake* de 3 vías.
4. **Capa 3 — IP:** enruta los paquetes por Internet hacia el destino.
5. **Capas 2–1 — Ethernet/Wi-Fi y física:** usa tramas/MAC y transmite señales por el medio físico.

## Modelo OSI y seguridad informática (defensa en profundidad)

El modelo ayuda a ubicar **vulnerabilidades y controles por capa**:

| Capa(s) | Controles de seguridad | Mitiga |
|---------|------------------------|--------|
| 6–7 | TLS, HTTPS, SSH, SFTP (cifrado y autenticación) | Pérdida de confidencialidad/integridad |
| 4 | Firewall stateful (filtra TCP/UDP por estado, puertos, reglas) | Escaneo de puertos, ciertos DoS |
| 2–3 | VLANs (segmentación L2), ACLs y routing (L3) | Movimiento lateral |
| 1–2 | Port Security, 802.1X, control físico | Acceso no autorizado, sniffing, suplantación MAC |

> **Para auditoría:** ante un incidente, OSI ayuda a preguntar *"¿en qué capa está el fallo o el control?"*.

## Conclusiones clave

- El Modelo OSI es un **estándar de referencia** para analizar redes.
- Las 7 capas facilitan **diseño, diagnóstico y seguridad**.
- Cada capa tiene **funciones, protocolos y PDU específicas**.
- En ciberseguridad permite aplicar **controles por nivel** (defensa en profundidad).
- Sigue siendo clave para **formación, auditoría y troubleshooting**, y como base para entender protocolos modernos y certificaciones de redes.
