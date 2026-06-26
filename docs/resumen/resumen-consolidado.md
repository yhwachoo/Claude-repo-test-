# Resumen consolidado

Visión integrada de los temas del curso **Auditoría de Sistemas y Seguridad Informática**. Cada sección resume lo esencial y enlaza al material de estudio detallado.

---

## 1. Modelo OSI

El **Modelo de Interconexión de Sistemas Abiertos (OSI)**, desarrollado por la **ISO**, es un marco conceptual de referencia (no un protocolo) que divide la comunicación en red en **7 capas** independientes para estandarizar e interoperar entre fabricantes.

| # | Capa | PDU | Ejemplos |
|---|------|-----|----------|
| 7 | Aplicación | Datos | HTTP/HTTPS, DNS, FTP, SMTP, SSH |
| 6 | Presentación | Datos | TLS, JPEG, ASCII/Unicode |
| 5 | Sesión | Datos | RPC, NetBIOS, SOCKS |
| 4 | Transporte | Segmentos | TCP, UDP |
| 3 | Red | Paquetes | IP, ICMP, OSPF, BGP |
| 2 | Enlace de datos | Tramas | Ethernet, PPP, 802.11, MAC |
| 1 | Física | Bits | IEEE 802.3, RS-232, fibra |

**Relevancia para auditoría/seguridad:** permite ubicar vulnerabilidades y controles por capa (defensa en profundidad) y preguntar ante un incidente *"¿en qué capa está el fallo o el control?"*.

→ [Detalle](../material-estudio/01-modelo-osi.md)

---

## 2. CIS Controls v8.1

Conjunto **prescriptivo, priorizado y simplificado** de mejores prácticas de ciberseguridad del **Center for Internet Security (CIS)**. Versión vigente **v8.1 (junio 2024)**.

- **18 Controles** · **153 Safeguards** · **3 Implementation Groups (IG1/IG2/IG3)**.
- **Controles** dicen *QUÉ* proteger; **CIS Benchmarks** (+100 guías) dicen *CÓMO* configurar técnicamente cada tecnología.
- **IGs acumulativos:** IG1 (56 safeguards, higiene básica) → IG2 (130 total, empresa madura) → IG3 (153 total, alta seguridad).
- Se mapea a NIST CSF 2.0, ISO 27001, PCI DSS, HIPAA, CMMC → reduce duplicación de compliance.
- v8.1 incorpora la función **Govern** y la clase de activo **Documentation**.

→ [Detalle](../material-estudio/02-cis-controls.md)

---

## 3. OWASP Top 10

**OWASP** (Open Web Application Security Project) es una fundación sin fines de lucro que mejora la seguridad del software. El **Top 10** es un ranking de los **10 riesgos más críticos en aplicaciones web**, basado en análisis estadístico de vulnerabilidades reales y actualizado cada 3-4 años.

Fórmula de riesgo: **Riesgo = Probabilidad promedio × Impacto** (factores: explotabilidad, prevalencia, detectabilidad, impacto).

Categorías (según el material del curso):
1. Control de Acceso Roto · 2. Configuración Incorrecta de Seguridad · 3. Fallos en la Cadena de Suministro · 4. Fallos Criptográficos · 5. Inyecciones · 6. Diseño Inseguro · 7. Fallas de Identificación/Autenticación · 8. Fallas de Integridad de Datos y Software · 9. Fallos de Registro y Alerta · 10. Mal Manejo de Condiciones Excepcionales.

→ [Detalle](../material-estudio/03-owasp-top-10.md)

---

## 4. SOC — Security Operations Center

Instalación **centralizada** con un equipo de seguridad de TI que **monitorea, detecta, analiza y responde** a incidentes en tiempo real (24/7/365).

- **Tres pilares:** Personas + Procesos + Tecnología.
- **Herramientas:** SIEM (cerebro), EDR/XDR (endpoints), SOAR (automatización).
- **Niveles de madurez (auditoría):** Nivel 1 Reactivo → Nivel 2 Proactivo (threat hunting) → Nivel 3 Optimizado (documentado, alineado a COBIT/CIS, métricas, IA).
- **Métricas clave:** MTTD (detección) y MTTR (respuesta), gestión de falsos positivos, cobertura/puntos ciegos, playbooks.

→ [Detalle](../material-estudio/04-soc.md)

---

## 5. SIEM — Security Information and Event Management

Solución que da una **visión holística** de la infraestructura agregando y analizando datos de múltiples fuentes. Combina **SIM** (gestión de información/histórico) + **SEM** (gestión de eventos/tiempo real). Es el **cerebro neurálgico del SOC**.

- **Componentes:** Agregación, Correlación, Alertas, Reporting.
- **Flujo:** Ingesta → Normalización → Análisis (reglas de correlación) → Respuesta.
- **Casos:** fuerza bruta, amenaza interna, movimiento lateral.
- **Cumplimiento:** GDPR, PCI-DSS, HIPAA.

→ [Detalle](../material-estudio/05-siem.md)

---

## 6. Zero Trust — Confianza Cero

Estrategia de seguridad ("**Nunca confiar, siempre verificar**"). No es un producto, sino un enfoque que protege **recursos**, no perímetros de red.

**Tres principios:**
1. **Comprobación explícita** (autenticar/autorizar con todos los datos disponibles).
2. **Privilegio mínimo** (JIT/JEA, acceso adaptado al riesgo).
3. **Asumir la brecha** (minimizar radio de explosión, cifrado extremo a extremo, análisis).

**Componentes:** PDP (Policy Decision Point) evalúa; PEP (Policy Enforcement Point) aplica. **5 pilares:** superficie de protección, mapeo de flujo de datos, microsegmentación, políticas de menor privilegio, monitoreo continuo. Casos chilenos: BancoEstado 2020 (ransomware) y fraude interno 2021-2023.

→ [Detalle](../material-estudio/06-zero-trust.md)

---

## 7. Cloud Computing (Módulo V)

Modelos de servicio según responsabilidad cliente/proveedor (analogía de la pizza):
- **On-Premise** (todo propio) · **IaaS** (infraestructura) · **PaaS** (plataforma) · **SaaS** (software).

**Modelos de despliegue:** nube **pública**, **privada** e **híbrida**. Eje central: **Modelo de Responsabilidad Compartida**.

→ [Detalle](../material-estudio/07-cloud-modulo-v.md)

---

## 8. DevSecOps

Integración **nativa y continua de la seguridad** en todo el ciclo de vida del software; evolución de DevOps basada en el principio **"Shift Left"** (mover la seguridad a etapas tempranas) y en la **responsabilidad compartida** (sin silos).

- **Seguridad por fase:** SAST (codificar), pruebas en cada commit (construir), DAST y pentesting (pruebas), IaC segura (desplegar), monitoreo continuo (monitorear).
- **Auditoría:** pipelines listos para auditoría (evidencia automática), **trazabilidad** (ticket→commit→build→deploy), **Policy-as-Code** (bloquea despliegues que incumplen reglas) y cumplimiento continuo en CI/CD (ISO 27001, PCI DSS).
- **Casos:** Netflix (Security Monkey), Capital One (MTTD −78%), Adobe (OPA, US$1.8M/año ahorrados).

→ [Detalle](../material-estudio/08-devsecops.md)

---

## Cómo se conectan los temas

- El **Modelo OSI** da el lenguaje para ubicar controles de red por capa.
- **CIS Controls** y **OWASP** son los *frameworks* que definen QUÉ y CÓMO proteger (infraestructura y aplicaciones web, respectivamente).
- El **SOC** es la función operativa que ejecuta la defensa; el **SIEM** es su herramienta central, y se apoya en EDR/XDR y SOAR.
- **Zero Trust** es la arquitectura/estrategia transversal moderna que reemplaza el perímetro tradicional.
- Todo se despliega cada vez más sobre **Cloud**, donde la seguridad se rige por el modelo de responsabilidad compartida.
- La **auditoría** atraviesa todo: mide madurez (niveles de SOC), evidencia de compliance (CIS → NIST/ISO/PCI), y verifica controles por capa (OSI) y por riesgo (OWASP).
