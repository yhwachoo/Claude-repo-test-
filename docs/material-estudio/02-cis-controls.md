# CIS Controls v8.1 y CIS Benchmarks

> Mejores prácticas en seguridad cibernética del Center for Internet Security.

## Definición y objetivos

Los **CIS Controls** son un conjunto **prescriptivo, priorizado y simplificado** de mejores prácticas de ciberseguridad, desarrollado por el **Center for Internet Security (CIS)** para defender a las organizaciones frente a los ataques más comunes y peligrosos.

- **Versión vigente:** v8.1 (junio 2024)
- **Estructura:** **18 Controles** · **153 Safeguards** · **3 Implementation Groups**

### ¿Para qué sirven?
1. **Priorizar acciones:** enfocar el esfuerzo en lo que más reduce el riesgo, no en "todo lo posible".
2. **Defender frente a ataques reales:** construido desde datos de incidentes y TTPs de atacantes (no teoría).
3. **Ser implementable:** lenguaje claro, accionable y medible para equipos de cualquier tamaño.
4. **Alinear con otros marcos:** mapea a NIST CSF 2.0, ISO 27001, HIPAA, PCI DSS, entre otros.

## Historia (CIS)

Organización sin fines de lucro fundada en **2000** en EE.UU. Opera **MS-ISAC** y desarrolla las **CIS Hardened Images**.

| Año | Hito |
|-----|------|
| 2008 | Origen como "SANS Top 20" / Critical Security Controls (SANS + comunidad). |
| 2015 | CIS asume el marco → **CIS Critical Security Controls**. |
| 2021 | **CIS Controls v8** (RSA Conference): 20 → 18 controles, se introducen los IG y el término "Safeguard". |
| 2024 | **v8.1** (junio): alineación con NIST CSF 2.0, función **Govern**, clase de activo **Documentation**. |
| 2025+ | Actualizaciones mensuales de Benchmarks (Windows Server 2025, Rocky/AlmaLinux 10, Docker v28, etc.). |

## Los 18 Controles

### Controles 1–9
| # | Control | Propósito | Activo |
|---|---------|-----------|--------|
| 1 | Enterprise Assets | Inventario y control de activos físicos y virtuales | Devices |
| 2 | Software Assets | Inventario y control del software autorizado | Software |
| 3 | Data Protection | Clasificar, manejar, retener y disponer datos de forma segura | Data |
| 4 | Secure Configuration | Configuración segura de activos y software | Devices/SW |
| 5 | Account Management | Ciclo de vida de cuentas (creación, uso, baja) | Users |
| 6 | Access Control Management | Asignar/revocar privilegios con MFA y mínimo privilegio | Users |
| 7 | Continuous Vuln. Mgmt. | Identificar, evaluar, priorizar y remediar vulnerabilidades | Devices |
| 8 | Audit Log Management | Recolectar, alertar, revisar y retener logs | Network |
| 9 | Email & Web Browser Prot. | Proteger correo y navegador (>90% de ataques) | Users |

### Controles 10–18
| # | Control | Propósito | Activo |
|---|---------|-----------|--------|
| 10 | Malware Defenses | Prevenir/controlar instalación y ejecución de malware | Devices |
| 11 | Data Recovery | Respaldo y recuperación verificados | Data |
| 12 | Network Infra. Mgmt. | Arquitectura y dispositivos de red seguros | Network |
| 13 | Network Monitoring & Def. | Detectar y responder a actividad maliciosa en red | Network |
| 14 | Security Awareness | Concientizar y entrenar al personal | Users |
| 15 | Service Provider Mgmt. | Gestionar riesgos de terceros y proveedores | Docs |
| 16 | App Software Security | Desarrollar/adquirir software seguro (SDLC) | Software |
| 17 | Incident Response Mgmt. | Preparar y ejecutar respuesta a incidentes | Docs |
| 18 | Penetration Testing | Probar la efectividad de los controles (pruebas ofensivas) | Network |

## Implementation Groups (IG1, IG2, IG3)

Niveles **acumulativos**: IG2 incluye todo IG1; IG3 incluye todo IG2.

| Grupo | Safeguards | Perfil | ¿Para quién? | Ejemplos |
|-------|-----------|--------|--------------|----------|
| **IG1** | 56 | Higiene básica | PyMEs/oficinas con datos no sensibles, sin equipo de seguridad | Inventario, MFA, parches, antivirus, respaldos |
| **IG2** | +74 (130) | Empresa madura | Organizaciones con varios departamentos y TI dedicada | SIEM, gestión de vulnerabilidades continua, segmentación, control de proveedores |
| **IG3** | +23 (153) | Alta seguridad | Datos altamente sensibles (salud, finanzas, infra. crítica) | Pen testing, red team, monitoreo avanzado, respuesta madura (frente a APTs) |

## Controles vs. Benchmarks

| | **CIS Controls** | **CIS Benchmarks** |
|---|------------------|--------------------|
| Responden | **QUÉ** proteger (política y procesos) | **CÓMO** configurar técnicamente |
| Alcance | 18 controles generales | +100 guías para tecnologías específicas |
| Ejemplo | "Configuración segura" (Control 4) | "CIS Microsoft Windows Server 2022 Benchmark" |

**Tecnologías cubiertas por Benchmarks (25+ familias):** SO (Windows, RHEL, Ubuntu, macOS), nubes (AWS, Azure, GCP, Oracle, IBM), contenedores (Docker, Kubernetes, EKS/AKS/GKE, OpenShift), bases de datos (Oracle, MySQL, PostgreSQL, MongoDB, MS SQL), red/firewalls (Cisco, Palo Alto, Fortinet), oficina (M365, Google Workspace, navegadores), móviles (iOS, Android), servidores web (Apache, Nginx, IIS, Tomcat).

### Niveles de Profile (dentro de cada Benchmark)
- **Level 1 (L1):** configuración básica, bajo impacto operacional, punto de partida para cualquier sistema.
- **Level 2 (L2):** defensa en profundidad/alta seguridad; mayor impacto, puede romper apps legadas; requiere pruebas exhaustivas.

## Anatomía de un Safeguard

Cada salvaguarda tiene metadatos uniformes (medible, auditable, mapeable). Ejemplo **Safeguard 6.5** — *"Require MFA for Administrative Access"*:

| ID | Asset Type | Security Function | IG | NIST CSF 2.0 | Medible |
|----|-----------|-------------------|-----|--------------|---------|
| 6.5 | Users | Protect | IG1·IG2·IG3 | PR.AA-03 | Sí/No por sistema |

Las **Security Functions** de NIST CSF 2.0 son: **Govern, Identify, Protect, Detect, Respond, Recover**.

## Ecosistema de herramientas

| Categoría | Herramienta | Uso |
|-----------|-------------|-----|
| Evaluación | **CIS-CAT Pro** | Compara el estado actual contra el Benchmark y genera reporte L1/L2 |
| Remediación | **CIS Build Kits** | Scripts/plantillas (GPO, Bash, PowerShell, Ansible) que aplican el endurecimiento |
| Provisioning | **CIS Hardened Images** | VMs pre-endurecidas en marketplaces de AWS/Azure/GCP/Oracle |
| Gobierno | **CIS CSAT** | Autoevaluar madurez de implementación y seguir progreso |
| Comunidad | **CIS WorkBench** | Plataforma de consenso para desarrollar Benchmarks |
| Compliance | **Mapeos/Crosswalks** | Mapea cada safeguard a NIST, ISO, PCI, HIPAA, CMMC |

## Alineación con otros marcos

| Marco | Tipo | Aporte de CIS |
|-------|------|---------------|
| NIST CSF 2.0 | Voluntario US | Alineado con las 6 funciones (Govern…Recover) |
| ISO/IEC 27001:2022 | Estándar internacional | Cada safeguard mapea al Anexo A; acelera el SGSI |
| PCI DSS 4.0 | Industria de pagos | Configuración segura, control de acceso, monitoreo |
| HIPAA Security Rule | Salud (EE.UU.) | Cubierto por Controles 3, 5, 6, 8, 11, 14 |
| CMMC 2.0 | Cadena de suministro DoD | Base para Level 1/2 |
| GDPR · Ley 21.719 (Chile) | Protección de datos | Evidencia de "medidas apropiadas de seguridad" |

## Beneficios y desafíos

**Beneficios:** gratuito y abierto · priorización data-driven (DBIR, MITRE ATT&CK) · escalable por madurez · medible y auditable · reduce duplicación de compliance · comunidad activa.

**Desafíos:** compromiso cultural · curva de aprendizaje técnica (L2 puede romper apps) · inversión en herramientas Pro (membresía SecureSuite) · no reemplaza un SGSI completo · actualización continua · riesgo de "checklist mentality".

## Guía práctica de implementación (7 pasos)

1. **Establecer el contexto** (alcance, riesgo, regulaciones, sponsor ejecutivo).
2. **Elegir el IG inicial** (normalmente IG1, 56 safeguards).
3. **Autoevaluar con CIS CSAT** (baseline y gaps).
4. **Priorizar y planificar** (roadmap 6-12 meses con quick wins: MFA, inventario, parches).
5. **Aplicar CIS Benchmarks técnicos** (evaluar con CIS-CAT, aplicar con Build Kits).
6. **Monitorear y reportar** (avance trimestral, en términos de riesgo).
7. **Escalar a IG2 e IG3** según madurez.

> **Regla práctica:** no se trata de marcar safeguards en una lista, sino de generar **capacidades sostenibles** que reduzcan riesgo real.

## Casos prácticos

- **Hardening Windows Server:** aplicar el CIS Windows Server 2022 Benchmark sobre controladores de dominio con CIS-CAT Pro + Build Kit → cubre Controles 4 y 8, reduce ~70% la superficie de ataque.
- **PyME (IG1):** inventario (Controles 1-2), MFA (6), respaldos verificados (11).
- **Banco (IG2):** SIEM con retención (Control 8), gestión de vulnerabilidades (7), revisión de proveedores (15) → evidencia para PCI DSS.
- **Infra. crítica (IG3):** pen testing (18), segmentación avanzada (13), respuesta con red team (17).
