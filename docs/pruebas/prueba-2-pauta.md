# Pauta de respuestas — Prueba 2 (práctica)

> Pauta sugerida para autoevaluación. Total: **52 puntos** (nota 4.0 con 31 pts).

---

## I — Conceptos Fundamentales (8 pts · 1 c/u)

| # | Respuesta | Justificación |
|---|-----------|---------------|
| 1 | **(b)** | OSI es un **modelo de referencia** de 7 capas de la **ISO** para estandarizar la comunicación entre sistemas heterogéneos; no es un protocolo ni un dispositivo. |
| 2 | **(b)** | En **PaaS** el cliente administra solo **aplicaciones y datos**; el proveedor administra desde el runtime hacia abajo. El cliente siempre conserva sus datos e identidades. |
| 3 | **(b)** | CIS Controls v8.1: **18 Controles, 153 Safeguards, 3 Implementation Groups**. |
| 4 | **(b)** | **Shift Left** = mover la seguridad a etapas tempranas; **SAST** analiza el **código fuente estático** (sin ejecutarlo). DAST, en cambio, prueba la app en ejecución. |
| 5 | **(c)** | **Riesgo = Promedio de probabilidad de ocurrir × Impacto** (factores: explotabilidad, prevalencia, detectabilidad, impacto). |
| 6 | **(a)** | Niveles de madurez del SOC: **Reactivo (1) → Proactivo (2) → Optimizado (3)**. (c) corresponde al CAT FFIEC. |
| 7 | **(b)** | SIEM = **SIM** (información/histórico) + **SEM** (eventos/tiempo real). |
| 8 | **(b)** | Principios de Zero Trust: **comprobación explícita, privilegio mínimo (JIT/JEA) y asumir la brecha**. |

---

## II — Desarrollo de Contenidos (44 pts)

### Pregunta 1 — Cloud PaaS y Responsabilidad Compartida (6 pts)

**Responsabilidad Compartida en PaaS (3 pts):**
- El **proveedor** administra: redes, almacenamiento, servidores, virtualización, sistema operativo, middleware y **runtime** (seguridad *de* la nube).
- El **cliente** administra: las **aplicaciones** y los **datos** (seguridad *en* la nube), además de identidades, accesos y configuración.
- A más "as a Service" (IaaS → PaaS → SaaS), más asume el proveedor, pero el cliente **siempre** conserva sus datos e identidades.

**Dos marcos/controles (3 pts), por ejemplo:**
- **CIS Benchmarks** de la nube correspondiente (AWS/Azure/GCP) para endurecer la configuración.
- **Zero Trust** (verificación explícita, privilegio mínimo, monitoreo continuo) por tratarse de acceso a recursos en la nube.
- *(También válido: CIS Controls, ISO 27017/27001, controles de cifrado y gestión de accesos.)*

### Pregunta 2 — Incidente analizado con OSI (6 pts)

El *sniffing* y la suplantación MAC ocurren en la **Capa 2 (Enlace de datos)**, donde operan las direcciones MAC y las tramas. Controles por capa (al menos 3):

| Capa | Control | Mitiga |
|------|---------|--------|
| 1 — Física | Control de acceso físico, seguridad de puertos | Acceso no autorizado al medio |
| 2 — Enlace | **Port Security, 802.1X, segmentación con VLANs** | Sniffing y suplantación MAC, movimiento lateral |
| 3 — Red | ACLs y routing seguro | Acceso no autorizado entre redes |
| 6-7 — Pres./Aplic. | Cifrado (TLS/SSH) | Que el tráfico capturado sea legible |

*(2 pts por identificar correctamente la capa 2; hasta 4 pts por los controles por capa.)*

### Pregunta 3 — Los 5 pilares de Zero Trust (10 pts · 2 c/u)

1. **Superficie de protección:** identificación de los activos críticos y evaluación de su nivel de protección.
2. **Mapeo de flujo de datos:** auditoría de las rutas que siguen las transacciones entre usuarios y aplicaciones.
3. **Microsegmentación de la red:** perímetros granulares para evitar el movimiento lateral de las amenazas.
4. **Políticas de menor privilegio:** revisión de las matrices de roles configuradas en el Punto de Decisión (PDP).
5. **Monitoreo continuo:** inspección de logs automatizados y sistemas de alerta ante anomalías en tiempo real.

### Pregunta 4 — Implementation Groups de CIS (6 pts · 2 c/u)

- **IG1 — Higiene básica (56 safeguards):** PyMEs/oficinas con datos no sensibles y sin equipo de seguridad dedicado. Ej.: inventario de activos, MFA, parches, antivirus, respaldos verificados.
- **IG2 — Empresa madura (130 total):** organizaciones con varios departamentos y TI dedicada. Ej.: SIEM, gestión de vulnerabilidades continua, segmentación de red, control de proveedores.
- **IG3 — Alta seguridad (153 total):** datos altamente sensibles (salud, finanzas, infraestructura crítica), frente a APTs. Ej.: pen testing periódico, red team, monitoreo avanzado.

*(Recordar que son acumulativos: IG2 incluye IG1, IG3 incluye IG2.)*

### Pregunta 5 — Comparación de 2 temas de las presentaciones (10 pts · 5 c/u)

Respuesta abierta. Ejemplo válido (**SOC vs. SIEM**):
- **Objetivo:** el SOC es la **función/equipo** que monitorea, detecta y responde a incidentes 24/7 (personas + procesos + tecnología); el SIEM es la **herramienta** que recolecta y correlaciona logs.
- **Diferencia:** el SOC es organizacional; el SIEM es tecnológico. El SIEM es el "cerebro" *dentro* del SOC.
- **Relación:** el SOC usa el SIEM (junto con EDR/XDR y SOAR) como su núcleo de detección.

Otro ejemplo válido (**CIS Controls vs. OWASP Top 10**): CIS cubre seguridad de infraestructura/organización (QUÉ y CÓMO); OWASP se enfoca en riesgos de aplicaciones web. Se complementan: infraestructura + aplicación.

*(5 pts por cada tema bien comparado: objetivo + diferencia + relación.)*

### Pregunta 6 — Controles críticos del SOC (6 pts · 3 c/u)

Explicar al menos 2:
- **Gestión de falsos positivos:** evaluar si las alertas son reales. El exceso de falsos positivos genera **fatiga de alertas**, haciendo que los analistas pasen por alto un ataque real.
- **Métricas de tiempo de respuesta:** **MTTD** (Tiempo Medio de Detección) y **MTTR** (Tiempo Medio de Respuesta). Un buen SOC contiene un ataque en **minutos, no en días** (métricas SLA).
- **Visibilidad y cobertura:** comprobar que el SOC monitoree toda la red, sin **puntos ciegos** (dispositivos obsoletos o nubes no conectadas).

*(3 pts por cada control bien explicado.)*
