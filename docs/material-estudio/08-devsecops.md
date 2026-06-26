# DevSecOps (DevOps + Security)

> Integración nativa y continua de la seguridad en todo el ciclo de vida del software.

## Introducción

En un mundo digital cada vez más rápido y expuesto a ciberamenazas, la seguridad **ya no puede ser un proceso aislado al final del desarrollo**. **DevSecOps** surge como la evolución natural de **DevOps**, integrando la seguridad de forma **continua y automatizada** en todas las etapas del desarrollo.

| Dev | Sec | Ops |
|-----|-----|-----|
| Agilidad y entrega rápida | Seguridad integrada | Automatización y resiliencia |

## Definición

DevSecOps es la **integración nativa y continua de la seguridad** en todo el ciclo de vida de desarrollo de software.

- Se basa en el principio de **"Shift Left"**: mover la seguridad hacia las **etapas tempranas** del desarrollo.
- La **responsabilidad es compartida**: elimina los silos; la seguridad es tarea de desarrollo, operaciones y seguridad por igual.

## Objetivos

- **Detectar y corregir vulnerabilidades lo más temprano posible** (reducir costos y riesgos).
- **Mejorar el cumplimiento normativo** de forma continua.
- **Entregar software rápido y frecuente**, garantizando que el código sea seguro desde su origen, sin que las revisiones ralenticen los despliegues.

## Fases del ciclo de vida y seguridad integrada

| Fase | Actividad principal | Seguridad integrada (DevSecOps) |
|------|---------------------|----------------------------------|
| **Planificar** | Definir requisitos y riesgos | Análisis de riesgos |
| **Codificar** | Escribir código fuente | **SAST** (Static Application Security Testing), revisión de código inseguro, escaneo de dependencias |
| **Construir** | Compilar el código de todos los desarrolladores | Automatización de pruebas de seguridad en cada *commit* |
| **Pruebas** | Ejecutar pruebas automáticas | **DAST** (Dynamic Application Security Testing), pruebas de penetración automatizadas |
| **Liberar/Release** | Guardar artefactos listos para despliegue | Validaciones de seguridad antes del *release* |
| **Desplegar** | Implementar en producción | **Infraestructura como Código (IaC)** segura |
| **Operar** | Configurar ambientes y mantener servicio | Operaciones continuas con mínimos tiempos de inactividad |
| **Monitorear** | Vigilar métricas y salud de la app | Monitoreo continuo de amenazas, detección de anomalías en tiempo real, auditoría |

> **SAST vs. DAST:** SAST analiza el **código fuente** estático (sin ejecutarlo), temprano en el ciclo; DAST prueba la aplicación **en ejecución** (caja negra), simulando ataques reales.

## Auditoría y cumplimiento continuo

DevSecOps es especialmente relevante para la auditoría porque hace el cumplimiento **repetible y automatizado**:

- **Pipelines listos para auditoría:** el pipeline genera **evidencia automática** de cada cambio (registros de ejecución, resultados de escaneos, aprobaciones, artefactos y evidencias firmadas).
- **Trazabilidad y visibilidad:** permite responder **quién** hizo el cambio, **qué** se modificó, **cuándo** ocurrió y **por qué** se aprobó, conectando ticket → commit → build → artefacto → despliegue en una **cadena auditable**.
- **Cumplimiento continuo:** los controles técnicos y administrativos se validan de forma permanente dentro del flujo de **CI/CD**, en vez de revisarse solo manual o esporádicamente.
- **Policy-as-Code:** las políticas de seguridad/normativas se definen **como código**; el sistema evalúa automáticamente cada cambio y, si una regla no se cumple, **bloquea el despliegue antes de producción**.
- **Soporte normativo:** fortalece el cumplimiento de marcos como **ISO 27001, PCI DSS** y buenas prácticas de seguridad del software, convirtiendo los controles en **validaciones repetibles y auditables**.

## Casos prácticos

### Netflix — "Security Monkey" (DevSecOps en la nube)
- **Problema:** miles de *deploys* diarios en nube + microservicios; auditorías manuales imposibles y alto riesgo de *misconfigurations* por error humano.
- **Solución:** crearon **Security Monkey** (open source) para monitoreo continuo en tiempo real de AWS/GCP, validando contra reglas predefinidas + **auto-remediación** (revierte/bloquea cambios peligrosos sin intervención humana) + integración con IaC.
- **Resultado:** eliminación de cuellos de botella en auditorías, prevención automatizada de exposiciones y capacidad de miles de *deploys* diarios sin detener la innovación.

### Capital One — el banco que automatizó sus auditorías
- **Problema:** auditorías manuales y controles fragmentados al migrar a la nube → cuellos de botella para cumplir **PCI DSS y GDPR**.
- **Solución:** **IaC** + gobernanza "Clean Room", integrando **AWS Inspector, GuardDuty y Qualys** en CI/CD para validar vulnerabilidades antes del despliegue.
- **Resultado:** **MTTD reducido 78%** y preparación de auditorías **90% más rápida** gracias a evidencia automatizada.

### Adobe — ahorro mediante "Políticas como Código"
- **Problema:** flujos ágiles sin puertas de seguridad automatizadas; corregir vulnerabilidades en producción era **15 a 100 veces** más costoso que en desarrollo.
- **Solución:** reestructuraron **Jenkins** con **Policy-as-Code** usando **Open Policy Agent (OPA)** para bloquear automáticamente código/contenedores incumplidores + monitoreo con **Elastic Stack**.
- **Resultado:** **>40% menos vulnerabilidades** en fase de compilación y **US$1.8M/año** ahorrados en remediación.

## Conclusión

DevSecOps integra la seguridad **desde el inicio** del desarrollo, automatizando controles y validaciones en todo el ciclo de vida del software. Esto **reduce riesgos, costos y tiempos de corrección**, mejora el cumplimiento y permite entregar software más **rápido, seguro y confiable**.

## Conexión con el resto del curso

- Implementa el principio **"Shift Left"** que complementa a **OWASP Top 10** (A06 Diseño Inseguro, A03 Cadena de Suministro) y al **Control 16 de CIS** (App Software Security / SDLC seguro).
- El **monitoreo continuo** se apoya en herramientas tipo **SIEM/SOC**.
- La **IaC segura** y el Policy-as-Code conectan con **Cloud** (Módulo V) y con **Zero Trust** (verificación y políticas en cada cambio).
