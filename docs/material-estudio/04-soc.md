# SOC — Security Operations Center

> Centro de Operaciones de Seguridad.

## Definición

Un **Security Operations Center (SOC)** es una **instalación centralizada** que alberga un equipo de seguridad de TI responsable de **monitorear, detectar, analizar y responder** a los incidentes de ciberseguridad **en tiempo real**.

### Componentes clave — los tres pilares
1. **Personas:** analistas de seguridad.
2. **Procesos:** protocolos de respuesta.
3. **Tecnología:** herramientas de monitoreo.

## Objetivos principales

- **Vigilancia continua (24/7/365):** supervisar de forma ininterrumpida la infraestructura tecnológica.
- **Reducción del tiempo de respuesta:** detectar amenazas temprano para contener ataques antes de daños críticos o robo de información.
- **Centralización de eventos:** reunir los logs de toda la empresa en un solo punto (visibilidad completa).
- **Garantía de cumplimiento:** asegurar que la organización cumpla normativas legales y estándares de seguridad de datos.

## Herramientas tecnológicas del SOC

| Herramienta | Rol | Descripción |
|-------------|-----|-------------|
| **SIEM** (Security Information and Event Management) | El "cerebro" | Recolecta, almacena y correlaciona millones de registros en un solo lugar. |
| **EDR / XDR** (Endpoint Detection and Response) | Endpoints | Evolución del antivirus tradicional; monitorea el comportamiento en tiempo real en los equipos de los usuarios. |
| **SOAR** (Security Orchestration, Automation and Response) | Automatización | Ejecuta respuestas automáticas ante alertas conocidas para ahorrar tiempo humano. |

## Niveles de madurez de un SOC (evaluación del auditor)

| Nivel | Nombre | Características |
|-------|--------|----------------|
| **Nivel 1** | Reactivo | El SOC actúa solo cuando el ciberataque ya es evidente. Falta de manuales documentados. |
| **Nivel 2** | Proactivo | Monitoreo formalizado. Se buscan amenazas ocultas activamente (threat hunting) antes de que se activen las alarmas convencionales. |
| **Nivel 3** | Optimizado | Procesos completamente documentados, alineados a marcos como **COBIT** y **controles CIS**, medidos con métricas formales y automatizados con **IA**. |

## Puntos importantes para una auditoría

Al evaluar un SOC, el auditor debe verificar estos controles críticos:

1. **Gestión de falsos positivos:** evaluar si las alertas son reales. Un SOC saturado de alertas falsas genera **"fatiga de alertas"**, provocando que los analistas pasen por alto un ataque real.
2. **Tiempos de respuesta (métricas SLA):** medir el **MTTD** (Tiempo Medio de Detección) y el **MTTR** (Tiempo Medio de Respuesta). Un buen SOC debe contener un ataque en **minutos, no en días**.
3. **Visibilidad y cobertura:** comprobar si el SOC monitorea toda la red o si existen **"puntos ciegos"** (dispositivos obsoletos o nubes no conectadas).
4. **Plan de continuidad y playbooks:** verificar la existencia de manuales de acción paso a paso para incidentes comunes (ransomware, filtración de datos). ¿Sabe el equipo exactamente qué hacer?

## Casos prácticos

### Contención de ransomware
- **Escenario:** un empleado descarga un archivo malicioso en su laptop corporativa a las 2:00 AM.
- **Acción del SOC:** el monitoreo detecta actividad inusual de encriptación de archivos. El analista de turno valida la alerta y aísla la laptop de la red en **menos de 5 minutos**, evitando la propagación a los servidores centrales.

### Auditoría en el sector bancario
- **Escenario:** una institución financiera debe cumplir normativas de auditoría severas para operar transferencias electrónicas.
- **Uso del SOC:** almacena de forma segura y centralizada todos los logs de acceso de los administradores. Ante un fraude interno, el auditor revisa la **trazabilidad histórica** de quién, cuándo y desde dónde se autorizó una transacción irregular.

## Conclusiones y recomendaciones de auditoría

- **El SOC como control clave:** es la defensa más robusta de una empresa, transformando la seguridad de **reactiva a proactiva**.
- **La tecnología no basta:** un SOC fracasa si el equipo humano no está capacitado o si los procesos/playbooks no se actualizan.
- **Recomendación del auditor:** realizar **auditorías periódicas** al SOC para asegurar que las métricas de tiempo de respuesta (SLA) se cumplen de verdad ante incidentes reales.
