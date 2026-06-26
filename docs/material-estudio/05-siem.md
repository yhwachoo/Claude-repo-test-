# SIEM — Security Information and Event Management

> El cerebro de la defensa digital.

## ¿Qué es un SIEM?

Un **SIEM** es una solución de seguridad que proporciona una **visión holística** de la infraestructura de TI de una organización, **agregando y analizando datos de múltiples fuentes**.

Combina dos conceptos clave:
- **SIM** (Security Information Management): gestión de **información** → histórico y reportes.
- **SEM** (Security Event Management): gestión de **eventos** → monitoreo en tiempo real.

## Objetivos estratégicos

- **Visibilidad centralizada:** unificar logs de firewalls, servidores, aplicaciones y la nube en una sola consola.
- **Detección de amenazas:** identificar patrones de ataque complejos que las herramientas aisladas no ven.
- **Cumplimiento:** automatizar reportes para normativas como **GDPR, PCI-DSS o HIPAA**.
- **Análisis forense:** investigar incidentes pasados con datos históricos normalizados y correlacionados.

## Componentes clave

| Componente | Función |
|------------|---------|
| **Agregación** | Recolección masiva de logs y datos de eventos de toda la red. |
| **Correlación** | Motor inteligente que conecta eventos aislados para detectar ataques. |
| **Alertas** | Notificaciones inmediatas a los analistas sobre incidentes críticos. |
| **Reporting** | Dashboards ejecutivos y técnicos para la toma de decisiones. |

## Flujo de trabajo del SIEM

El SIEM actúa como el **núcleo de procesamiento** del ecosistema de ciberseguridad:

1. **Ingesta:** los agentes recolectan logs crudos.
2. **Normalización:** se convierten a un formato estándar.
3. **Análisis:** se comparan con reglas de correlación.
4. **Respuesta:** se genera un ticket o acción automatizada.

## Proceso de implementación

1. **Evaluación:** definición de requisitos y activos críticos.
2. **Diseño:** arquitectura de red y fuentes de datos.
3. **Despliegue:** instalación e integración de agentes.
4. **Optimización:** ajuste de reglas para reducir falsos positivos.

## Ejemplos de uso

| Caso | Detección |
|------|-----------|
| **Ataque de fuerza bruta** | 50 fallos de login en 1 minuto seguidos de un login exitoso desde una IP inusual. |
| **Amenaza interna** | Un empleado descargando volúmenes masivos de datos fuera de su horario laboral. |
| **Movimiento lateral** | Correlacionar accesos remotos con cambios inesperados en privilegios de administrador. |

## Beneficios operativos

- **Mejora de la postura de seguridad:** identifica proactivamente vulnerabilidades y patrones anómalos.
- **Optimización de recursos y reducción de costos:** automatiza respuestas repetitivas y prioriza alertas críticas.
- **Aceleración de la investigación:** facilita el análisis forense centralizando y normalizando datos.
- **Cumplimiento normativo simplificado:** genera informes listos para auditorías y mantiene una pista de auditoría **inalterable**.

## Relación con el SOC

> El SIEM **no** es una herramienta aislada, sino el **cerebro neurálgico del SOC**.

Su éxito depende de:
- Integración fluida con **SOAR** y **Threat Intelligence**.
- Un proceso constante de **calibración** (reducir falsos positivos) para garantizar resiliencia operativa y proteger la continuidad del negocio.

**Valor central:** transforma millones de eventos crudos en **alarmas de alta fidelidad**, permitiendo detectar ataques complejos (como movimiento lateral) de forma temprana, y optimizando las métricas **MTTD/MTTR**.
