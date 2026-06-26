# Zero Trust — Modelo de Seguridad de Confianza Cero

> "Nunca confiar, siempre verificar."

## ¿Qué es Zero Trust?

La **Confianza Cero** es una **estrategia de seguridad**, **no un producto o servicio**. Es un enfoque para diseñar e implementar la seguridad que se centra en **proteger los recursos**, no los segmentos de red (perímetros estáticos basados en la red).

Se aplica a **cualquier canal de comunicación** donde un sujeto o dispositivo intente enviar datos o acceder a un recurso.

### Objetivo
Prevenir el acceso no autorizado a los recursos, con un control de acceso lo más **granular** posible.

## Los 3 principios fundamentales

| Principio | Descripción |
|-----------|-------------|
| **Comprobación explícita** | Autenticar y autorizar **siempre** en función de **todos** los puntos de datos disponibles (identidad, ubicación, dispositivo, etc.). |
| **Privilegio mínimo (JIT/JEA)** | Limitar el acceso con modelos **Just-in-Time** y **Just Enough Administration**; directivas adaptadas al nivel de riesgo. |
| **Asumir la brecha** | Dar por hecho que habrá intrusiones: minimizar el **radio de explosión**, segmentar accesos, cifrado de extremo a extremo y análisis para visibilidad/detección. |

## Modelo tradicional vs. Zero Trust

| | Modelo tradicional (perímetro) | Zero Trust |
|---|-------------------------------|------------|
| Foco | Proteger el perímetro de red ("zona segura" tras el firewall) | Proteger **recursos** individuales |
| Confianza | Implícita dentro de la red interna | **Ninguna** confianza implícita; se verifica siempre |
| Problema | Una vez dentro, el atacante se mueve libremente (movimiento lateral) | Microsegmentación limita el movimiento |

## ¿Cómo trabaja una Arquitectura Zero Trust (AZT)?

Flujo de acceso dinámico:

1. **Sujeto (Subject):** cualquier usuario, dispositivo o aplicación que inicia una solicitud desde una **Zona no confiable** (Untrusted Zone).
2. **Punto de Decisión y Aplicación (PDP/PEP):** motor central de seguridad.
   - **PDP** (Policy Decision Point): evalúa en tiempo real la **identidad, el contexto y el nivel de riesgo**.
   - **PEP** (Policy Enforcement Point): habilita, restringe o bloquea la conexión (acción física).
3. **Recurso (Resource):** el activo protegido dentro de una **Zona de confianza implícita** estrictamente limitada al dato solicitado.

## Los 5 pilares de implementación y evaluación

| # | Pilar | Qué se audita |
|---|-------|---------------|
| 1 | **Superficie de protección** | Identificación de activos críticos y evaluación de su nivel de protección. |
| 2 | **Mapeo de flujo de datos** | Auditoría de las rutas de las transacciones entre usuarios y aplicaciones. |
| 3 | **Microsegmentación de la red** | Evaluación de perímetros granulares para evitar el movimiento lateral. |
| 4 | **Políticas de menor privilegio** | Revisión de las matrices de roles configuradas en el PDP. |
| 5 | **Monitoreo continuo** | Inspección de logs automatizados y sistemas de alerta ante anomalías en tiempo real. |

## Arquitectura de Confianza Cero (Microsoft)

Un enfoque de Confianza Cero se extiende por todo el patrimonio digital como una **filosofía de seguridad integrada**. La **aplicación de directivas de seguridad** está en el centro:

- **MFA con acceso condicional** que considera el riesgo de la cuenta, el estado del dispositivo y otros criterios.
- Identidades, dispositivos, datos, aplicaciones, red e infraestructura configurados con seguridad coordinada.
- **Protección contra amenazas e inteligencia** que supervisa, expone riesgos y toma medidas automatizadas de corrección.

## ¿Cuándo aplica especialmente Zero Trust?

- Empresas con instalaciones satélite.
- Entornos multinube o nube a nube.
- Empresas con servicios contratados o acceso de personal externo.
- Colaboración más allá de los límites de la empresa.
- Servicios orientados al público o al cliente.

## Casos de estudio (Chile)

### BancoEstado 2020 — Ransomware y dispositivos comprometidos
- **Contexto:** septiembre 2020, ataque de ransomware que afectó operaciones; interrupción de servicios, activación de contingencia y **cierre temporal de sucursales a nivel nacional**. Uno de los incidentes más importantes de Chile.
- **¿Qué falló?** Confianza implícita en dispositivos corporativos; ausencia de verificación continua; propagación dentro de la red.
- **Cadena del ataque:** correo malicioso → empleado abre archivo → equipo comprometido → propagación interna → interrupción de servicios.
- **¿Cómo lo habría mitigado Zero Trust?** Verificación continua del equipo → monitoreo y detección de anomalías → aislamiento automático → **propagación contenida**.

### BancoEstado — Fraude interno (2021-2023, impacto ~$6.100 millones)
- **Contexto:** ex funcionarios mantenían acceso a sistemas críticos y manipularon procesos internos para obtener beneficios indebidos. Detectado en 2023 por controles internos y auditorías.
- **¿Qué falló?** Confianza implícita en usuarios autorizados, falta de monitoreo continuo y **exceso de privilegios**.
- **Cadena:** ex funcionario con acceso privilegiado → acceso a sistemas críticos → manipulación de procesos → transferencias indebidas → actividad durante años.
- **¿Cómo lo habría mitigado Zero Trust?** Identidad verificada → privilegios mínimos → acceso *just in time* → monitoreo y detección de anomalías → **fraude detectado y contenido**.
